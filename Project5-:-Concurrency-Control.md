**Concurrency Control**
=================
지금까지의 DBMS는 transaction 기능을 제공하지 않고 있습니다.   
project5에서는 concurrency control를 구현하여
transaction의 ACID 중 Isolation과 Consistency를 제공하는 것이 목적입니다.

이를 위해, project4의 lock table을 바탕으로 향상된 record-level locking을 구현합니다.

**Lock Manager**
==============
transaction들의 conflict-serializable schedule을 제공하기 위해 Lock Manager는 다음 기능들을 구현합니다.
1. strict 2 phase locking
2. deadlock detection
3. record-level locking with shared(S) and exclusive(X) lock

**Transaction**
===============

project5에서는 기존의 DB Record Operations 중, 다음 두 함수에 대해 transaction 기능을 지원합니다.
1. ##### `int db_find(int table_id, int64_t key, char * ret_val, int trx_id)`
2. ##### `int db_update(int table_id, int64_t key, char * values, int trx_id)`

`db_update()` 함수는 project5를 위해 새롭게 만들어진 함수로써, key에 해당하는 record의 값을 `values`로 바꿉니다.   
기존의 `db_insert()`와 `db_delete()` 함수에 대해선 transaction 기능을 제공하지 않습니다.   

transaction을 시작하고, 끝내는 함수는 다음과 같습니다.
1. ##### `int trx_begin()`

`trx_begin()` 함수는 transaction에 필요한 data들을 생성 및 초기화합니다. (e.g., transaction id, transaction node)

2. ##### `int trx_commit(int trx_id)`

`trx_commit()` 함수는 transaction이 종료되기 전 실행되는 함수로써, 관련된 data들을 lock table과 transaction table에서 삭제합니다.(shrinking phase of strict 2PL)

transaction과 관련된 정보(e.g., lobal transaction id, transaction table 등)에 여러 transaction이 동시에 접근할 경우에 순차적인 접근을 보장하기 위해
mutex인 trx_manager_latch을 사용하였습니다. 


하나의 transaction은 여러 `db_find()`와 `db_update()` 함수를 `trx_begin()`과 `trx_commit()`으로
감싸는 방식으로 구성됩니다. 즉, 아래와 같습니다.


```
<Transaction>
trx_begin();

db_find();
db_find();
...
db_update();

trx_commit();
```

여러 transaction이 동시에 DB에 접근해도 순차적인 접근을 보장하도록
`db_find()`와 `db_update()` 함수는 record-level locking을 통해 구현합니다.



**Buffer Manager with Transaction**
==================

transaction 기능을 지원하는 DB Record operation 함수들을 구현하는 과정에서,
여러 transaction들이 동시에 buffer layer에 접근하는 상황이 일어납니다.   
따라서 이러한 상황에서 일어날 수 있는 문제들을 방지하고자 다음을 제공합니다.

1. page latch(mutex)
2. buffer manager latch(mutex)

page latch는 여러 transaction들이 동시에 buffer의 동일한 page에 접근하는 것을
막기 위한 mutex로써, page에 접근하여 읽거나 쓰기 전 반드시 해당 page의 latch를 잡아야 합니다.

하지만 page latch 만으로 buffer의 page들을 여러 transaction으로부터 안전하게 보호하기 어렵습니다.
왜냐하면 다음과 같은 상황들이 존재하기 때문입니다.

1. 여러 transaction들이 동시에 buffer의 LRU list를 수정하는 경우
2. 한 transaction이 frame에 접근하려고 기다리고 있는데 해당 frame의 page가 다른 transaction 때문에 eviction 되는 경우 

그래서 buffer 전체를 보호 해주는 buffer manager latch가 필요합니다.
안전하게 page를 읽거나 쓰기 위해 buffer manager latch, page latch 순서로 latch를 잡아야 하며,   
LRU list를 수정하거나 page를 eviction하는 과정들은 buffer manager latch를 해제하기 전에 이루어져야 합니다.

이에 따라 변경된 buffer manager API는 다음과 같습니다.
1. ##### `frame * buf_read_page_trx(int table_id, pagenum_t page_num, page_t * dest)`
2. ##### `void buf_write_page_trx(int table_id, pagenum_t page_num, page_t * src)`

`buf_read_page_trx()` 함수는 시작과 동시에 buffer manager latch를 잡으며, 타깃 page를 찾으면 page latch를 잡습니다.   
page latch를 얻은 후 page를 buffer의 frame으로 올리거나 LRU list를 수정하는 등의 일을 수행합니다. 그리고 함수가 끝나기 전에 buffer manager latch를 해제합니다.   
함수가 끝난 뒤, 더 이상 page에 대해 접근할 필요가 없으면 바로 page latch를 해제합니다.

page를 수정한 후 buffer에 page를 쓰는 작업은 buffer로 부터 page를 읽어오는 과정이 선행됩니다.
(`db_find()`와 `db_update()` 함수만 transaction 기능을 제공하기 때문에)   
즉, `buf_read_page_trx()` 함수를 실행 후 `buf_write_page_trx()` 함수를 호출하기 때문에
page latch를 다시 잡을 필요 없이 page에 쓰고, 쓰는 작업이 종료되면 그제서야 page latch를 해제합니다.

그리고 `buf_write_page_trx()` 함수 내부에서는 LRU list를 수정하지 않습니다.
왜냐하면, 이미 해당 함수를 호출 전 `buf_read_page_trx()` 함수 내에서 이미 LRU list를 수정했기 때문입니다.

 
**DB Record Operation with Transaction**
=================================
변경된 buffer manager API와 더불어 transaction 기능이 추가된 DB Record operation의 흐름은 다음과 같습니다.

1. `int db_find(int table_id, int64_t key, char * ret_val, int trx_id)`

    1. key를 가지는 record를 포함한 leaf page를 찾습니다.
    2. leaf page를 읽어서 해당 record가 있는지 확인합니다.
    3. 해당 record가 존재하면 record lock을 요청합니다.
    4. record lock을 획득했다면 leaf page에 다시 접근해 값을 읽어옵니다.

2. `int db_update(int table_id, int64_t key, char * values, int trx_id)`

    1. key를 가지는 record를 포함한 leaf page를 찾습니다.
    2. leaf page를 읽어서 해당 record가 있는지 확인합니다.
    3. 해당 record가 존재하면 record lock을 요청합니다.
    4. record lock을 획득했다면 leaf page에 다시 접근해 값을 읽어옵니다.
    5. 값을 변경 후 page를 buffer에 씁니다.


**Record Lock**
===============
record에 접근하여 값을 읽고 쓰기 위해 record 단위의 lock list를 유지합니다.
transaction들은 record를 읽거(read)나 변경(update)하기 위해 record lock list에 lock을 매달게 됩니다.
이때 매다는 lock의 종류는 다음과 같습니다.
 
1. S lock (Shared)
2. X lock (Exclusive)

S lock은 레코드를 읽으려는, 즉 `db_find()`를 수행하는 transaction이 매달고  
X lock은 레코드를 변경하려는, 즉 `db_update()`를 수행하는 transaction이 매답니다.   
유일하게 S lock과 S lock은 서로 conflict하지 않으며, 나머지 쌍의 경우는 conflict합니다. 

transaction이 record lock list에 lock을 매단 후 record에 접근해도 되는 상황이라면 lock을 획득하게 되고 record를 읽거나 변경할 수 있습니다.
반면 접근하면 안되는 상황이라면 lock을 획득하지 못하고 잠들게 됩니다. 이와 같은 과정은

* ##### `lock_t* lock_acquire(int table_id, int64_t key, int trx_id, int lock_mode)`

함수에 의해 이루어집니다. `lock_acquire()` 함수를 호출하여 record lock list에 lock을 매달 때 lock을 획득 할지 말지에 대한 규칙이 필요합니다.
이 규칙에 의해 record lock list가 유지되며, transaction들의 record에 대한 순차적인 접근이 보장됩니다.

record lock list를 유지하는 규칙은 `lock_acquire()` 함수 내부에   
`void insert_into_record_lock_list(lt_bucket * sentinel, lock_t * lock_obj)` 함수로 구현하였습니다.   
간단히 설명하자면,

1. 내가 매단 lock 앞의 lock의 주인 transaction이 잠들어 있으면 나도 잠듦
2. 내가 매단 lock 앞에 lock이 없으면 즉시 lock을 획득
3. 내가 매단 lock 앞의 lock들과 conflict 하지 않으면 획득, conflict 하면 잚듬

3의 경우의 예를 들면, 내가 매단 lock이 X lock이고 앞에 존재하는 lock의 타입에 상관없이 서로 conflict하므로 잠들어야 합니다.   
반대로, 내가 매단 lock이 S lock이고 앞에 존재하는 모든 lock의 타입이 S lock 이라면 서로 conflict하지 않으므로 획득합니다.   
또한, 한 transaction에서 동일한 record에 두 번 이상 접근하는 경우에, 이미 해당 record에 대해 lock을 획득했다면 기다리지 않고 lock을 획득합니다.

lock을 획득하지 못하면 해당 transaction은 잠이 들게 됩니다. 해당 transaction이 잠에서 깨어나 lock을 획득해서
record에 접근 할 수 있으려면 앞에 매달려 있는 lock의 주인 transaction이 깨워 주어야 합니다. strict 2 phase locking 에
의해(혹은 abort), 앞의 transaction이 commit 해야만 lock을 해제하고 뒤에 잠들어 있는 transaction을 깨우게 됩니다. 연산이 끝난 transaction이
record lock list에 존재하는 자신의 lock들을 지우고, 뒤에 잠들어 있는 transaction을 깨워 lock을 획득하게 해주는 것은

* ##### `int lock_release(lock_t * lock_obj)`

함수에 의해 이루어집니다.`lock_acquire()` 함수에서 record에 대한 lock을 획득하는 규칙이 존재하듯이, `lock_release()` 함수에서도
뒤에 잠들어 있는 transaction들을 깨워 lock을 획득하게 만들어 주는 규칙이 존재합니다.

lock을 깨우는 규칙은 lock을 획득하는 규칙에 비해 복잡합니다.
설명을 쉽게 하기 위해서, 뒤에 있는 lock을 깨우지 말아야 하는 경우를 살펴보면

1. 나의 lock 뒤에 lock이 존재하지 않을 때
2. 나의 lock 뒤에 lock이 존재하고 나의 lock 앞에 lock이 존재하는 경우

2의 경우에 뒤에 있는 lock을 깨우지 않는 이유는 내가 아닌 앞에 있는 lock이 내 뒤에 있는 lock을
깨워주어야 하기 때문입니다. 내 앞에 있는 lock이 lock을 획득 하지 못했는데 내가 내 뒤에 있는 lock을 깨워버리면
record에 대한 순차적인 접근이 보장되지 않습니다. 또한, 내 뒤에 있는 lock과 내 앞에 있는 lock이 conflict 관계인데, 뒤에 있는 lock을 깨워선 안될 것입니다.  하지만 예외 상황도 존재합니다.

```
  T1        T2        T1
S lock -- S lock -- X lock 
acquired  acquired  waiting
```

이 상황에서 commit 혹은 abort로 인해 T2(transaction 2)의 S lock에 대해 `lock_release()` 함수를 실행할 때,
내 뒤와 앞에 모두 lock이 존재하지만 2 phase locking에 의해 내 앞에 있는 lock이 내 뒤에 있는 lock을 깨우지 못하므로
내가 깨워야합니다.

이런 예외 상황과 더불어, 내 뒤에 있는 lock 하나가 아닌 뒤에 있는 lock들 까지도 깨워야 하는 등
여러가지 상황들이 존재합니다. 이를 고려하여 구현하였습니다.

`lock_acquire()`와 `lock_release()`는 lock table에 접근하며, record lock list의 수정을 가하는 작업을 포함하므로,
여러 transaction이 동시에 실행하면 문제가 생기기 때문에, lock table 자체에도 순차적인 접근을 보장하기 위해 mutex인 lock_table_latch을 사용하였습니다.

**Deadlock detection**
======================
deadlock detection은 pessimistic concurrency control 기반의 detection 방법으로써,
transaction이 record lock list에 lock을 매달았을 때 잠드는 경우 즉, 한 transaction이
다른 transaction을 기다리는 경우가 생길 때마다 실행됩니다.

deadlock을 탐지하는 방법을 설명하기 전, transaction table에 대한 설명이 필요합니다.  
`trx_begin()`을 통해 transaction이 생성되면, 해당 transaction은 고유한 transaction id를 할당받게 됩니다.
그리고 자신의 transaction node를 만들어서 transaction table에 추가하게 됩니다.
transaction table은 linked-list 방식으로 연결된 table이며 각 노드에는 해당 transaction의 정보들이 들어있습니다.
예를 들면, 자신의 transaction id, 자기가 매달아 놓은 lock들을 순회할 수 있도록 가리키는 head pointer 등이 있습니다.   
또한, lock object는 자신을 매단 transaction의 id 값을 가지고 있어 자신의 주인 transaction이 누구인지 알 수 있습니다. 


```
      transacton table --> |T1| --> |T2| -->
                             |        |
                             |        |
                            T1       T2        T1
         (table id 1) --- S lock -- S lock -- X lock          => record lock list of key 1 in table 1
         (   key 1  )     acquired  acquired  waiting
                             |        |         |
                             |        |         |
                             |        |         |
                            T1       T2         |
         (table id 1) --- X lock -- S lock      |             => record lock list of key 2 in table 2 
         (   key 2  )    acquired   waiting     |
                             |                  |
                             |                  |
                             ㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡㅡ 
```

위 그림과 같이 transaction table의 node는 자신이 매달아 놓은 lock들을 순회할 수 있도록 연결시켜 놓았습니다.


deadlock detection 알고리즘은 `bool is_deadlock(lock_t * suspect_lock)`에 구현되어 있습니다.
한 transaction(T2이라 하겠습니다)이 매단 lock이 기다리는 경우, 이 T2가 기다리는 transaction들을 탐색하고,
다시 이들 transaction들이 기다리는 transaction들을 탐색하는 즉, 너비 우선 탐색과 유사하게 순회를 진행하다가
맨 처음 transaction인 T2을 탐색하게 되면 deadlock이라고 판단하게 됩니다. T2을 시작으로 한 탐색에서 다시 T2을 탐색했다는 것은
이 T2이 lock을 매닮으로써 transaction간의 cycle이 형성되었다는 것이며, 이는 deadlock을 의미합니다.
만약 현재 실행되고 있는 모든 transaction들을 모두 탐색했는데도 T2을 다시 탐색하지 못한다면 이는 cycle이 없다는 의미이고, deadlock이
탐지되지 않았다는 것을 의미합니다.

위의 그림에서, 1번 table의 key가 2인 record에 lock을 매단 T2가 T1을 기다리고 있습니다. deadlock의 존재유무를 확인하기 위해, T1이 어떤
transaction들을 기다리고 있는지 확인해야합니다. 이때 transaction table에 저장된 T1의 정보를 통해서 T1이 매단 lock을 하나씩 탐색하며 확인하게 됩니다.
T1이 1번 table의 key가 1인 record에 X lock을 달았으며, 해당 lock이 기다리는 lock의 주인 transaction이 T2입니다. 따라서 사이클이 존재함(T1 <-> T2)으로 deadlock입니다.

구현은 queue 자료구조를 사용하여 시작 transaction(위의 그림으로 치면 T2)이 기다리는 모든 transaction들을
탐색하여 queue에 넣습니다. 그리고 하나씩 queue에서 빼면서 해당 transaction이 기다리는 모든 transaction들을 탐색하며 queue에 넣습니다. 이렇게 하면 이 queue에는 시작 transaction이 기다리는 transaction들이 존재하게 됩니다. 따라서 queue에 시작 transaction(위의 그림으로 치면 T2)이 들어오는 경우 deadlock을 탐지하게 됩니다.

```
bool is_deadlock(lock_t * suspect_lock)
{
    int start_trx_id; // 시작 transaction
    int trx_id, checked_trx_num, total_trx_num;
    trx_node * node;
    lock_t *lock, *prev_lock;

    checked_trx_num = 0;
    total_trx_num = trx_table.trx_num;
    start_trx_id = suspect_lock->trx_id;

    init_wait_queue();
    prev_lock = suspect_lock->prev;
	
    // insert transactions to queue which a transaction causing a deadlock waits for
    while(prev_lock != NULL)
    {	
        if(prev_lock->trx_id != start_trx_id)
	{
	    w_enqueue(prev_lock->trx_id);
	}
        prev_lock = prev_lock->prev;
    }

    while((trx_id = w_dequeue()) != -1)
    {
        // if checked all transactions : no deadlock exists
	if(checked_trx_num == total_trx_num - 1)
	{
	    break;
	}

	node = find_trx_node(trx_id);
                
        // do not need to check transaction twice which was inserted to queue before 
	if(node->checked == true)
	{
	    continue;
	}

	checked_trx_num++;
	node->checked = true;
	lock = node->head;

	while(lock != NULL)
	{
	    if(lock->status == WAITING)
	    {
		prev_lock = lock->prev;

		while(prev_lock != NULL)
		{
                    // if transaction which is about to be inserted to queue is same as the start transaction
                    //  : deadlock exists. and initialize the array which is similar to visited array in BFS
	            if(prev_lock->trx_id == start_trx_id)
		    {
		        uncheck_trx_nodes();
			destroy_wait_queue();
			return true;
		    }
		    else if(prev_lock->trx_id != lock->trx_id)
		    {
		        w_enqueue(prev_lock->trx_id);
		    }
		    prev_lock = prev_lock->prev;
		}
	    }
	    lock = lock->trx_next;
	}
    }
    
    // initialize the array which is similar to visited array in BFS
    uncheck_trx_nodes();

    return false;
}
```
 
**Abort**
=========
`db_find()`, `db_update()` 실행 중에 deadlock이 발생하면 더 이상 transaction들이 실행 될 수 없으므로
deadlock을 발생시킨 transaction을 abort하게 됩니다. 이는 `void trx_abort(int trx_id)` 에 구현되어 있으며, 다음의 작업을 포함합니다.

1. 해당 transaction이 변경한 record의 값 되돌리기
2. 해당 transaction이 매단 모든 lock들을 제거
3. 해당 transaction의 정보를 transaction table에서 제거

transaction table에 속한 transaction node들은 이후에 혹시 해당 transaction이 abort되면 
자신이 변경한 값을 되돌리기 위해서 rollback list를 가지고 있습니다. 이 rollback list에는 자신이 변경한 record의 원래 값들을 마치 스택과 같이 역순으로 저장하고 있습니다.   
rollback list에 원래의 값을 저장하는 시점은 transaction이 `db_update()` 내에서 `lock_acquire()`을 호출하여 lock을 획득한 후 record에 값을 쓴 이후입니다. 다시 말해, rollback list에 값이 존재한다면 이미 해당 record에 변경이 가해졌었음을 의미합니다. 따라서 나중에 transaction이 abort가 되면 자신의 transaction node의
rollback list에 있는 모든 값들을 순서대로 record의 값을 `db_update()`를 통해 되돌려 주면 됩니다.   
값을 되돌리는 와중에 다른 transaction이 해당 record에 접근해 바꾸기 전 값이 아닌 abort된 transaction이 바꿔버린 dirty한 값을 읽는 상황은 생기지 않습니다.
왜냐하면 record에 대한 순차적인 접근이 record lock list에 의해 보장되기 때문입니다. 다시 말해, 앞에 있는 lock이 X lock이기 때문에 다른 transaction은 lock을 획득하지 못하고 기다릴 수 밖에 없습니다.





