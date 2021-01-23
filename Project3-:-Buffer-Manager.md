**Buffer Management**
=========================
buffer layer는 DBMS의 layer 중 index layer와 disk layer 사이에 위치한 layer입니다.

두 layer만 존재하는 상황에선 page에 대한 연산들은 disk layer가 제공하는 API를 통해 이루어집니다.
이는 매 연산마다 disk I/O를 유발시켜 DBMS의 성능을 저하시키는 원인이 됩니다.
따라서 성능을 증가시키기 위해 memory buffer를 두 layer 사이에 둔 다음, page를 buffer에 올려두고 연산을 수행하게 됩니다.
이 것이 가능한 이유는 disk의 접근 속도는 수백 us ~ 수 ms 정도인 반면, memory(RAM)의 접근 속도는 수십 ns 정도기 때문입니다. 
 
**Before Moving On**
====================
들어가기 전, project2와 비교해 달라지는 점들이 있습니다.

#### 1. table의 개수

하나의 table, 즉 하나의 data file만을 사용했던 project2와는 달리, project3에선 최대 10개의 table을 사용하게 됩니다. 그리고 각
table은 고유한 id값을 유지해야합니다. 이를 위해 table id를 index로 하는 전역 배열 `table_info tables[MAX_TABLE + 1]`를 사용하며, table_info 타입은 table.h 헤더파일에 정의하였습니다.

그리고, 특정 table에 대한 연산을 가능하게 하기 위해, project2의 `int open_table(char * pathname)` 함수는 pathname에 해당하는 테이블을 열었을 때 그 테이블을 다른 테이블과 구별시켜주는 table_id 값을 반환하게 됩니다. 그리고 DB opertion API인 `db_find()`, `db_insert()`, `db_delete()` 함수의 parameter에도 `int table_id`가 추가됩니다. 즉, 특정 table에 대한 API일 경우 parameter에 `int table_id`가 추가됩니다.

#### 2. ptype.h 헤더파일

기존의 file.h 헤더파일에 있던 4가지 page 타입, record 그리고 entry에 대한 구조체 정의들을
새로운 헤더파일인 ptype.h에 옮김으로써 다른 헤더파일들이 file.h를 불필요하게 많이 include하지 않도록 하였습니다.


**Goals of Buffer Mangaer**
==========================
#### 1. write buffering

page를 disk에 바로 쓸 필요 없이 buffer에 써줍니다.

#### 2. cash for reading

page를 disk에서 읽어 올 필요 없이 buffer에서 읽어옵니다.

요청된 page가 buffer에 있는 경우를 hit이라고 합니다. 반면 buffer에 없으면 miss라고 합니다.
따라서 buffer manager의 목적은 page를 읽거나 쓰는 요청이 들어왔을 때 miss를 줄이고 hit을 높이는 것입니다.


**Sturcture of Buffer**
===============
buffer는 여러개의 frame으로 이루어져있고, page는 각 frame에 저장되는 방식입니다.
하나의 frame은 하나의 page 정보와 해당 page의 meta-data들을 가지고 있습니다.

frame은 다음과 같은 구조체로 정의됩니다.

```c
typedef struct frame
{
    page_t * page;
    int table_id;
    pagenum_t page_num;
    bool is_dirty;
    bool is_pinned;
    struct frame * next;
    struct frame * prev;
}frame;
```
*  page : 4가지 page 타입을 가리킬 수 있는 포인터
*  table_id : table의 고유한 id값
*  page_num : page 번호
*  is_dirty : buffer에 있는 page의 정보가 disk에 있는 page의 정보와 달라졌음을 나타내는 값. 이 값을 통해 buffer에 있는 페이지를
disk에 쓸지 말지 결정하게 됩니다.
*  is_pinned : page가 현재 사용되고 있는지 아닌지 나타내는 값
*  next, prev : 다른 frame을 가리키는 포인터. LRU list를 유지하는데 사용됩니다.

buffer는 frame pointer 배열을 `malloc()`으로 동적할당하여 만들어집니다.

**DB Operation API**
=====================
project3의 변경된 명세에 따라 기존의 DB Operation API들을 수정하였습니다.
    
1.  #### `int open_table(char * pathname)`

    pathname에 해당하는 table(data file)을 연 후 unique table id를 반환합니다. 한 번에 최대 10개의 table을 열 수 있고 따라서
    id는 1부터 10까지의 값을 가집니다. 만약 pathname의 길이가 20을 초과하거나 한 번에 10개보다 많은 table을 열게 되면 
   -1을 반환합니다. table이 새로 생성된 경우에는 `void init_table(int table_id)` 함수를 이용하여 초기화 작업을 진행하고, 이미 존재하는 
    table을 여는 경우에는 적절한 unique id를 반환합니다.


2.  #### `int close_table(int table_id)`
  
     buffer안에 있는 table_id에 해당하는 frame에 대해 is_dirty 값이 true이면 file manager API를 이용해 disk에 써준 후 table을 닫습니다. 그리고 해당 frame의 정보들을 hash table에서 제거하지 않고 그대로 놔두었습니다. 왜냐하면 해당 table을 다시 여는 경우에 hit ratio가 급격히 떨어지는 상황을 고려했기 때문입니다.

    

**Buffer Manager API**
========================
page에 대한 연산은 속도 향상을 위해 disk layer가 아닌 buffer layer를 통해 이루어집니다. 이를 위해 buffer manager는 다음과 같은 주요 API들을 제공합니다.


1.  #### `void buf_read_page(int table_id, pagenum_t page_num, page_t * dest)`

    page를 읽어올 때 사용되는 함수입니다.

    page가 buffer에 존재하면 해당 page를 buffer로부터 가져오면 됩니다.
   
    만약 page가 buffer에 존재하지 않으면 **적절한 frame을 선택한 후**, disk에서 page를 읽어 해당 frame에 저장한 후 page를 가져옵니다. 이때 선택된 frame의 page 정보가 disk의 page 정보와 다르다면(is_dirty 값을 통해 확인), file manager API를 통해 해당 page를 disk에 써주는 작업이 선행되어야 합니다.

2.  #### `void buf_write_page(int table_id, pagenum_t page_num, page_t * src)`

    page를 쓸 때 사용되는 함수입니다.
    
    page가 buffer에 존재하면 해당 page를 buffer에 써줍니다.   
    
    만약 page가 buffer에 존재하지 않으면 **적절한 frame을 선택한 후**, 해당 frame에 page 정보를 써줍니다.
    이때 선택된 frame의 page 정보가 disk의 page 정보와 다르다면(is_dirty 값을 통해 확인), file manager API를 통해 해당 page를
    disk에 써주는 작업이 선행되어야 합니다.

3.  #### `void buf_unpin_page(int table_id, pagenum_t page_num)`

    page에 대한 사용이 끝났을 때 해당 page의 pin을 풀어주는 함수입니다.


다음은 추가적인 API와 함수입니다.


```c
int init_db(int buf_num)
int shutdown_db(void)
```

이 함수들은 buffer의 초기화와 삭제에 관한 함수입니다.

`int init_db(int buf_num)` 함수는 buffer, LRU list, hash table을 생성 및 초기화 합니다. 그리고 `int shutdown_db(void)`는 buffer안의 dirty한 page들을 disk에 써준 이후에 buffer와 hash table을 제거하게 됩니다.

```c
pagenum_t buf_alloc_page(int table_id);
void buf_free_page(int table_id, pagenum_t pagenum);
```

이 API들은 특정 table에 대해 수행된다는 것만 제외하면 project2의 file manager API인 `pagenum_t file_alloc_page()`와 `void file_free_page(pagenum_t pagenum)` 
 함수와 동일한 작업을 수행합니다.

그럼에도 buffer layer에 추가한 이유는 index layer에서 직접적으로 disk layer의 API들을 호출하는 것을 막음으로써 layered architecture를 유지하기 위함입니다. 단지 이전에는 disk layer를 통해 page를 free나 allocate해 주던 것을 이젠 buffer layer를 거쳐서 해주는 것의 차이입니다.

**Hash Table For Quick Search**
==============
```c
typedef struct bucket
{
    frame * fptr;
    struct bucket * next;
}bucket;
```
```c
typedef struct hashtable
{
    int table_size;
    bucket ** directory;
}hashtable;
```

buffer manager API를 통해 page를 읽거나 쓰기위해 가장 먼저 수행되어야 하는 과정은
요청된 page가 buffer에 존재하는지 탐색하는 것입니다. 따라서 빠른 탐색을 위해 chaining 방식의 hash table을 사용하게 됩니다.
이때 사용되는 hash 함수의 key는 page 번호가 되고, bucket은 frame pointer를 정보로 가집니다.

```c
frame * hash_find(int table_id, pagenum_t key, hashtable * table);
void hash_insert(frame * fptr, hashtable * table);
void hash_delete(frame * fptr, hashtable * table);
```

위와 같이, hash table의 기본 연산인 탐색, 삽입 그리고 삭제를 구현하였습니다.
`hash_find()`는 요청된 page를 담고있는 frame을 찾는데 사용됩니다.
그리고 page에 대한 연산이 진행되면서 frame에 새로운 page가 저장되면
기존의 frame 정보는 `hash_delete()`를 통해 hash table에서 삭제를 해 주고, 새로운 frame 정보는
`hash_insert()`를 통해 hash table에 추가하게 됩니다.



**Replacement Policy**
========================
buffer manager API를 통해 page를 읽거나 쓸 때, 해당 page가 buffer에 존재하지 않으면
**적절한 frame을 찾는** 과정이 필요합니다. 적절한 frame을 결정하는 기준은 replacement policy에 따라 정해집니다.
replacement policy는 LRU(least recently used) policy에 따라 사용된 적이 가장 오래된 page부터 victim을 선택하는 방식을 채택하였고,
이를 위해 linked list 기반의 LRU list를 유지합니다.

```c
void init_lru_list(int buf_num)
frame * get_frame_from_lru_list()
void update_lru_list(frame * fptr)
```

LRU list는 구현의 용이성을 위해 frame들이 생성되는 시점에서 초기화 하였습니다.   
LRU list는 frame들을 doubly linked list 형태로 이은 것이며, head는 가장 최근에 사용된 page의 frame을, tail은 가장 오래 전에 사용된
frame을 가리킵니다. LRU list를 유지하기 위해 page를 읽거나 쓴 이후에 `update_lru_list(frame * fptr)` 함수를 호출합니다.


**Performance**
===============
5000개 레코드 삽입시간 비교 => 약 7배 차이

##### without buffer(proejct2 기준) : 2.82 second

![buffer0](uploads/bf9b9e5e78a7564fda0ca2b482df09ab/buffer0.png)

##### with buffer consisting of 20 frames: 0.41 second

![buffer20](uploads/711e20ae558d1a138353771c983fc76d/buffer20.png)



**Notes**
==========
#### 1. page overwriting problem

page에 대한 read 후 정보를 update 하고 write를 수행하는 sequence가 있을 때
sequence들을 각각 차례대로 수행하는 것은 문제가 되지 않지만 하나의 sequence가 끝나기 전에
동일 page에 대한 또 다른 sequence를 실행 시 변경된 정보가 다시 덮여써지게 되는 문제가 생길 수 있다.

ex)
```c
read_page(1);
A(); // 1번 page를 읽고 변경 후 쓰는 작업을 하는 함수
write_page(1);
```

A 함수 내에서 변경되어 저장된 1번 page 정보가 write_page(1) 때문에 덮여써진다.

#### 2. pinning problem

project가 진행됨에 따라 고려해야 할 것

`close_table(char *pathname)`, `shutdown_db()` 호출 시 아직 사용 중인 (isPinned == true) frame이 있는 경우

`get_frame_from_lru_list()` 호출 시 frame들이 전부 사용 중이라 victim frame을 선택하지 못할 경우

