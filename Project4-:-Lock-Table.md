**Lock Table**
==================
lock table은 다수의 thread가 동일한 record에 접근할 때 필요한 lock object를 관리하는 모듈입니다.

project4는 실제 record 단위 lock table이 아닌 계좌 단위의 lock table을 구현하여 계좌를 사용하는 다수의 thread가 한 번에 하나의 계좌에만 접근할 수 있게 만듦으로써 다수의 concurrent한 연산 후 계좌의 consistency를 유지하도록 하는 것이 목표입니다.

또한, 추후의 project에서 transaction의 concurrency control의 기초가 됩니다.

**Quick Lookup**
===========
 
*  lock table이 구현되어있는 lock_table.c를 바탕으로 multi-thread 기반의 계좌 전송과 계좌 스캔을 하는 unittest_lock_table.c를 실행합니다
*  lock table을 구현하기 위해 hash table 자료구조를 사용합니다.
*  deadlock이 발생하는 상황은 고려하지 않습니다.
*  이번 프로젝트는 record 단위가 아닌 계좌 단위의 lock을 구현하는 것이지만, 설명의 용이성을 위해 계좌가 아닌 record라는 단어를 사용하겠습니다.

**Architecture of Lock Table**
==============================
lock table(hash table)의 각 row에는 record에 해당하는 unique한 bucket들이 linked list 방식으로 chaining되어 있습니다.

각 bucket은 해당 record에 대한 thread들의 lock 정보를 저장하기 위해 record lock list를 유지합니다.
record lock list는 lock object들을 linked list 방식으로 이은 것이며, thread들은 자신의 lock object를 record lock list에 매달아 둡니다.

즉, 하나의 record에 대한 여러 스레드들의 wait-list를 유지하기 위해 bucket마다 record lock list를 가지고 있는 것입니다.


**Bucket & Lock Table**
==========
bucket은 lock table의 entry의 단위이며, 하나의 record와 매치됩니다.

```C
typedef struct bucket bucket;
struct bucket
{
    int table_id;
    int64_t key;
    lock_t * head;
    lock_t * tail;
    struct bucket * next;
};
```
* head, tail : record lock list의 처음과 끝을 가리키는데 사용됩니다.
* next : bucket들을 linked list 방식으로 이어주는데 사용됩니다.
```C
typedef struct lock_table_t
{
    bucket ** directory;
    int table_size;
}lock_table_t;
```
lock table은 chaining 기반으로 연결된 bucket list가 여러 row에 걸쳐 존재하는 구조입니다.


**Lock Object**
===============
lock table은 lock object로 이루어진 record lock list를 관리함으로써 thread들의 record에 대한 순차적이고 독점적인 접근을 보장합니다.
lock object는 다음과 같이 정의되어 있습니다.

```C
typedef struct lock_t lock_t;

struct lock_t
{
    bucket * sentinel;
    pthread_cond_t cond; 
    lock_t * prev;
    lock_t * next;
};
```
* sentinel : 해당 record lock list를 가지고 있는 bucket.  
* cond : thread를 잠들거나 깨울 때 사용되는 condition variable.
* prev, next : lock object들을 doubly linked list 방식으로 이어주는 pointer.

**Lock Table API**
===================

#### 1. `int init_lock_table()`

lock table을 구현하는데에 필요한 자료구조들을 초기화하는 함수입니다.

chaining 기반의 hash table과 lock table latch를 초기화합니다.
lock table latch는 여러 thread가 동시에 lock table에 접근하는 것을 막아주는 mutex입니다.
 

#### 2. `lock_t* lock_acquire(int table_id, int64_t key)`

record에 접근하기전 lock을 얻기위한 함수입니다.

우선 lock object를 생성합니다. 그리고 lock을 잡으려는 record에 해당하는 bucket을 lock table에서 찾은 후, record lock list의
마지막에 생성한 lock object를 매달아 줍니다. 해당 lock object 앞에 다른 lock object가 존재하면 다른 thread가 이미 해당 record에 lock을 얻고 사용하고 있다는 의미이므로 thread는 잠들게 됩니다. 이때, 자신의 condition variable을 기준으로 잠들게 됩니다. 반대로 해당 lock object 앞에 lock object가 존재하지 않으면 즉시 lock을 획득하게 되고, 그 의미로써 lock 객체를 반환하게 됩니다.

#### 3. `int lock_release(lock_t* lock_obj)`

record에 대한 접근을 끝낸 후 lock을 해제하기위한 함수입니다.

우선 record lock list에서 해당 lock object를 없애줍니다. 그리고 만약 해당 lock object 뒤에 lock object가 존재하면 다른 thread가 record에 대한 lock을 얻기위해 기다리고 있다는 의미이므로 그 thread를 깨워줍니다. 이때, 기다리고 있는 lock object의 condition variable을 사용하여 깨우게 됩니다.

`lock_acquire()`함수와 `lock_release()` 함수의 body의 시작과 끝을 lock table latch mutex로 감싸줌으로써 오직 하나의 thread만이 lock table에 접근할 수 있도록 구현하였습니다.

