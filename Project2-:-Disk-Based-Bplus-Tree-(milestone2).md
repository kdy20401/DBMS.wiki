**Disk Based B+ Tree**
=======================
디스크 상의 page에 빠른 접근을 위한 b+ tree index 구조를 구현하는 것이 milestone2 입니다.

# **Feature**
* Amittai Aviram의 in memory based b+ tree 코드를 바탕으로 하였습니다. (중복 키를 허용하지 않습니다.)
* layered architecture : disk level의 연산들은 file manager API를 통해 이루어집니다.
* record에 대한 탐색, 삽입, 삭제 연산들을 API로 제공합니다.
* record의 삽입, 삭제 연산으로 인한 page의 변경은 disk에 즉시 반영됩니다.
* 삭제 연산시 disk I/O를 줄이기 위하여 delayed merge를 구현합니다.
* project source files -> [project2 files](https://hconnect.hanyang.ac.kr/2020_ite2038_11800/2020_ite2038_2016025078/-/tree/master/Project2)

# **Data File**
data file은 disk 상에 연속적인 page들로 이루어져있으며 database의 하나의 table에 해당됩니다.  
open, write와 같은 system call을 통해 data file을 생성 및 수정합니다. page의 종류는 총 네 가지 입니다.

* header page
* internal page
* leaf page
* free page

# **Page**
page는 data file을 구성하는 단위이며, 크기는 4096MB로 고정되어있습니다. 모든 page의 크기가 동일하기 때문에, data file의 특정한 page에 접근할때 필요한 offset을 지정하기 용이합니다.

#### 1. header page
header page는 data file의 meta data를 담고 있는 page입니다. (root page의 번호, free page의 번호 등등)
항상 data file의 처음 위치(0 ~ 4095)에 존재하며 header page number는 항상 0으로 고정됩니다.

#### 2. internal page
internal page는 disk based b+ tree index를 탐색하기 위한 용도의 page입니다. 특정 key값을 가지는 record에 접근하기 위해 b+ tree를 탐색할때 거쳐야 하는 internal page 혹은 leaf page에 대한 이정표 역할을 합니다. 248개의 key, page number 쌍과 더불어 1개의 page number를 더 가지고 있습니다. key는 routing key의 역할을, page number는 자식 page의 번호로써 자식 page를 가리키는 역할을 합니다. internal page의 fan-out은 249입니다.

#### 3. leaf page
leaf page는 record가 저장되어 있는 page입니다. fixed-size record이며 하나의 leaf page에 최대 31개의 record가 저장됩니다.

#### 4. free page
free page는 말 그대로 사용되고 있지 않은 page입니다. 만약 internal page나 leaf page가 필요하면 header page에 저장되어 있는 meta data를 통해 free page를 가져와 internal page나 leaf page로 사용하게 됩니다. 반대로 해당 page들이 필요없게 되면, free page로 저장하여 유지합니다. free page들은 linked list 형태로 data file에서 유지됩니다.

# **Disk Space Management**
dbms의 layered architecture에서 disk space management layer은 disk에 대한 요청을 처리해주는 layer입니다. disk에 대한 주요한 요청은 네 가지가 있습니다.

* allocate page
* deallocate page
* read page
* write page

disk space management layer보다 상위에 있는 layer로 부터의 이 네 가지 요청은 file manager가 제공하는 API를 통해 이루어집니다.
즉 file manager가 disk space management layer의 역할을 수행하고 있는 것입니다. disk에 대한 요청은 항상 file manager API를 통해 이루어지며, API는 다음과 같습니다.

* `pagenum_t file_alloc_page()`
* `void file_free_page(pagenum_t pagenum)`
* `void file_read_page(pagenum_t pagenum, page_t * dest)`
* `void file_write_page(pagenum_t, const page_t * src)`

# **File Manager API**
file manager API는 file.h에 선언되어 있습니다. 

#### 1. `pagenum_t file_alloc_page()`
이 함수는 새로운 page를 만들어야 할때 호출되는 함수로써, free page list에 있는 free page의 번호를 반환해줌으로써 page를 할당합니다. 
만약 free page list에 free page가 하나도 없으면 새로운 free page를 10개 만듦으로써 data file을 확장시킨 후 free page number를 반환합니다. 

#### 2. `void file_free_page(pagenum_t pagenum)`
이 함수는 필요없는 internal page 혹은 leaf page를 free page로 만든 후 free page list에 추가해주는 함수입니다.

#### 3. `void file_read_page(pagenum_t pagenum, page_t * dest)`
이 함수는 disk에서 page number에 해당하는 page를 in-memory 형식의 page(dest)로 읽어오는 함수입니다. 


#### 4. `void file_write_page(pagenum_t, const page_t * src)`
이 함수는 in-memory 형식의 page(src)를 disk의 page number에 해당하는 page에 써주는 함수입니다. fsync()를 통해 수정된 page 정보를 즉시 disk에 반영합니다.

data file의 page를 읽거나 쓰기 위해 pread() 혹은 pwrite()에 인자로 넣을 offset이 필요한데, 이를 page 크기인 4096의 배수로 지정하여 특정 page에 접근을 용이하게 합니다. 예를 들어, 2번 page에 접근할 때 offset은 4096 * 2입니다. 

# **DB Operation API**
table을 열고 record를 탐색, 삽입, 삭제하는 작업들은 다음과 같은 DB operation API를 통해 이루어집니다. DB operation API는 bpt.h에 선언되어 있습니다.

* `int open_table(char *pathname)`
* `int db_find(int64_t key, char *ret_val)`
* `int db_insert(int64_t key, char *value)`
* `int db_delete(int64_t key)`

--------------------------------------------------------------------
#### `1. int open_table(char *pathname)`
data file의 경로를 인자로 받아 data file을 열고 고유한 table id(file descriptor)를 반환합니다.
(하나의 table은 하나의 data file에 해당됩니다.) 만약 data file이 존재하지 않으면 해당 경로에 data file을 생성 해주고, 초기화 작업을 진행 후 고유한 table id를 반환합니다.

###### 초기화 작업

* ##### `void init_table(int fd)`
1. data file의 첫번째 위치[0 ~ 4095]에 header page를 써줍니다.
2. free page list를 생성합니다. 이때 생성되는 free page는 총 10개입니다.
---------------------------------------------------------------------
#### 2. `int db_find(int64_t key, char *ret_val)`
key에 해당하는 record를 찾은 후 해당 record의 값을 value 변수에 넘겨줍니다. 성공하면 0을,
record가 존재하지 않으면 -1을 반환합니다.

##### 흐름
1. key를 가지는 record가 있을 만한 leaf page를 찾습니다.
2. leaf page의 record 배열을 탐색하며 해당 key를 가지는 record를 찾습니다.
 
##### 상세
먼저 `find_leaf_page()` 함수를 통해 key가 있을만한 leaf page를 찾은 후 해당 leaf page의 페이지 번호를 반환 받습니다.
그리고 `file_read_page()` 함수를 이용해 leaf page를 읽은 후 record가 들어있는 배열을 탐색하는 과정을 진행합니다.

b+ tree index가 아직 형성되지 않은 경우, 즉 찾을 leaf page가 없는 경우 `find_leaf_page()` 함수는 -1을 반환하게 되고 따라서
`db_find()` 함수도 -1을 반환하게 됩니다. 


internal page와 leaf page의 배열을 탐색시 linear search를 사용했는데 추후에 binary search를 사용하는 것이 바람직해 보입니다.
(project6에서 구현하였습니다.)

--------------------------------------------------------------------
#### 3. `int db_insert(int64_t key, char * value)`
key와 value로 이루어진 record를 넣을 만한 leaf page를 찾고 적절한 위치에 삽입합니다.
성공하면 0을, 트리에 이미 해당 key를 가지는 record가 존재하면 -1을 반환합니다.

##### 흐름
1. 중복 key를 허용하지 않으므로 트리에 이미 해당 key를 가지는 record가 있는지 찾습니다.

    1-1. 해당 key가 존재하면 `db_insert()` 함수는 종료됩니다.

    1-2. 해당 key가 존재하지 않으면 2로 넘어갑니다.
2. 트리가 존재하는지 확인합니다.

    2-1. 트리가 존재하면 3으로 넘어갑니다.

    2-2. 트리가 존재하지 않으면 새로운 root page를 만든 후 record를 삽입하고 종료됩니다.
3. record를 넣을 leaf page를 찾습니다.

    3-1. leaf page에 record를 넣을 자리가 있으면 삽입 후 종료됩니다.

    3-2. leaf page에 record를 넣을 자리가 없으면 4로 넘어갑니다.
4. leaf page를 split 후 key의 중간값(k')을 부모 internal page에 삽입을 시도합니다.

    4-1. 부모 internal page에 k'을 넣을 자리가 있으면 삽입 후 종료됩니다.

    4-2. 부모 internal page에 k'을 넣을 자리가 없으면 5로 넘어갑니다.
5. internal page를 split 후 중간값(k'')을 부모 internal page에 삽입을 시도합니다.

    5-1. 부모 internal page에 k''을 넣을 자리가 있으면 삽입 후 종료됩니다.

    5-2. 부모 internal page에 k''을 넣을 자리가 없으면 5로 돌아갑니다.

    5-3. split된 internal page가 root page이면 새로운 root page가 만들어지며 종료됩니다.

##### 상세
우선, 위에 구현된 `db_find()` 함수를 사용하여 이미 해당 key를 가지는 record가 있는지 확인합니다.
중복 key가 존재하지 않는 경우, 우선 tree가 empty tree인지 확인하기 위해 header page를 읽습니다.

* #### `void start_new_tree(int64_t key, char * value)`
root page number가 0인 경우 이는 root page가 존재하지 않는다는 뜻이며 이 경우 `start_new_tree()` 함수를 호출하여
root page를 만들고 record를 삽입 후 해당 page를 disk에 써주는 작업을 수행하게 됩니다.

tree가 empty tree가 아니라면 `find_leaf_page()` 함수를 통해 record를 넣을 만한 leaf page를 찾습니다.
leaf_page에 자리가 있다면 `insert_into_leaf()` 함수를, 자리가 없다면 해당 leaf page를 split해야하기 때문에
`insert_into_leaf_after_splitting()` 함수를 호출하게 됩니다.

* #### `void insert_into_leaf(pagenum_t leaf_page_num, int64_t key, char * value)`
`insert_into_leaf()` 함수는 record를 넣을 index(insertion_point)를 먼저 구하고 record를 넣을 수 있게
기존의 record들을 shifting 해준 후 삽입을 진행합니다. 삽입이 끝나면 `file_write_page()` 함수를 통해 변경사항을 disk에 반영하고
`db_insert()` 함수가 종료됩니다.

* #### `void insert_into_leaf_after_splitting(leaf_page_t * leaf, pagenum_t leaf_page_num, int64_t key, char * value)`
이 함수는 leaf page에 record를 넣을 자리가 없을 때 실행되는 함수로써, 
새로운 record를 포함할 수 있게 leaf page가 가질 수 있는 최대 record 개수 + 1의 크기만큼의 임시 배열을 만들어 줍니다. 그 이후에
절반을 split하여 기존 leaf page와 새로운 leaf page를 만듭니다. 이때 새로운 leaf page의 할당은 `file_alloc_page()` 함수를 통해 이루어 집니다.

이후에 routing을 위한 정보인 두 leaf page의 중간 key값(k')과 새롭게 생성된 leaf page의 번호를 parent page(internal)에 삽입해야 합니다. 따라서 `insert_into_parent()` 함수가 실행됩니다.

* #### `void insert_into_parent(internal_page_t * left, pagenum_t left_page_num, int key, internal_page_t * right, pagenum_t right_page_num)`
이 함수는 자식 page의 정보를 부모 page entry배열에 삽입할 때 사용되는 함수로서, 자식이 leaf page이면 부모는 internal page이고, 자식이 internal page이어도 부모는 internal page가 됩니다. 따라서, 두 경우 모두 부모는 internal page이므로 internal page 타입으로 page를 읽어오면 됩니다.

부모 page에 자리가 있다면 `insert_into_internal()` 함수를, 자리가 없다면 이번엔 internal page를 split 해야하므로 `insert_into_internal_after_splitting()` 함수가 실행되게 됩니다. 특수한 케이스가 있는데, 만약 자식 페이지가 root page라면 `insert_into_new_root()` 함수를 실행하여 새로운 root page를 만들어 주어야합니다. 

* #### `void insert_into_internal(internal_page_t * left, pagenum_t left_index, int key, internal_page_t * right, pagenum_t right_page_num)`
`insert_into_leaf()` 함수와 사뭇 비슷합니다. internal page에 자리가 있는 경우에 실행되는 함수로써,
entry를 넣을 index(insertion_point)를 먼저 구하고 기존의 entry들을 shifting해준 후 삽입을 진행합니다. 삽입이 끝나면 `file_write_page()` 함수를 통해 변경사항을 disk에 반영하고 `db_insert()` 함수가 종료됩니다.

* #### `void insert_into_internal_after_splitting(internal_page_t * old, pagenum_t old_page_num, int left_index, int key, pagenum_t right_page_num)`
`insert_into_leaf_after_splitting()` 함수와 사뭇 비슷합니다. 이 함수는 internal page에 entry를 넣을 자리가 없을 때 실행되는 함수로써, 새로운 entry를 포함할 수 있게 internal page가 가질 수 있는 최대 entry 개수 + 1의 크기의 임시배열을 만들어 줍니다. 그 이후에 절반을 split하여 기존 internal page(old page)와 새로운 internal page(new page)에 나눠줍니다. 이때도 new page는 `file_alloc_page()` 함수를 통해 할당됩니다.이후에 routing을 하기위한 정보인 두 internal page의 중간 key값(k'')과 new page의 페이지 번호를 parent page(internal)에 삽입해야 합니다. 따라서 또 다시 `insert_into_parent()` 함수가 실행됩니다.

`insert_into_leaf_after_splitting()` 함수와는 다르게, 몇가지 필요한 조치사항들이 있습니다. 먼저, 중간값(k'')을 new page에 남겨놓지 않습니다. internal page의 경우 entry는 routing 역할만 하면 되므로 모든 record를 남겨놓아야 하는 leaf page의 경우와는 다릅니다. 그리고 internal page는 가장 왼쪽 자식 page를 가리키는 독립적인 필드(leftmostdown_page_num)가 있습니다. old page가 split 되었으므로 old page의 split 인덱스에 있는 자식 페이지를 new page의 가장 왼쪽 자식이 되게 하기 위한 작업이 필요합니다. 아래는 이러한 작업을 해주는 코드 부분입니다.

```c
new.parent_page_num = old->parent_page_num;
new.leftmostdown_page_num = tmp[split].pagenum;
```

`db_insert()` 함수가 성공적으로 종료되는 시점은 다음과 같습니다.
  1. empty tree일때 `start_new_tree()` 호출
  2. leaf page에 자리가 있을 때 `insert_into_leaf()` 호출
  3. internal page에 자리가 있을 때 `insert_into_internal()` 호출
  4. root page에 자리가 없을 때 `insert_into_new_root()` 호출

3, 4의 경우는 page split이 부모 page로 계속 propagation되는 경우입니다.

--------------------------------------------------------------------


#### 4. `int db_delete(int64_t key)`
key를 가지는 record를 삭제합니다. 해당 record가 있으면 삭제를 진행 후 0을 반환하고, record가 없다면 -1을 반환합니다.

##### 흐름
1.  트리에 key를 가지는 record가 존재하는지 확인합니다.

    1-1. record가 존재하면 2로 넘어갑니다.

    1-2. record가 존재하지 않으면 종료됩니다.
2.  page에서 key를 삭제하고 page의 tidiness를 맞춰줍니다.

    2-1. root page에서 삭제가 일어났으면 3으로 넘어갑니다.

    2-2. root page에서 삭제가 일어나지 않았으면 5로 넘어갑니다.
3.  root page의 key를 확인합니다.

    3-1.  root page의 key가 다 없어졌으면 4로 넘어갑니다.

    3-2.  root page의 key가 존재하면 종료됩니다.
4.  root page의 left most down page의 존재 유무를 확인합니다.

    4-1. 존재하면 해당 page가 새로운 root page가 됩니다.

    4-2. 존재하지 않으면 root page는 텅비게 되고 종료됩니다.
5.  page의 key들을 확인합니다.

    5-1. key가 존재하면 종료됩니다.

    5-2. key가 존재하지 않으면 6으로 넘어갑니다. **<- delayed merge**
6.  page의 타입을 확인합니다.

    6-1. page가 leaf page이면 7로 넘어갑니다.

    6-2. page가 internal page이면 8로 넘어갑니다.
7. leaf page와 부모 page와의 관계를 확인합니다.

    7-1. leaf page가 부모 page의 left most down 자식이면 8로 넘어갑니다.

    7-2. 그렇지 않으면 부모 page에서 routing key를 삭제하고 tidiness를 맞추기 위해 2번으로 넘어갑니다.

8.  page가 부모 page의 마지막 자식인지 확인합니다.

    8-1. page가 부모 page의 마지막 자식이면 부모의 left most down page를 삭제합니다. 

    8-2. 그렇지 않으면 부모의 page의 첫번째 entry의 페이지 번호를 left most down page number로 지정합니다.(왼쪽에서 두번째 자식을 왼쪽에서 첫번째 자식으로 만든다.)

    그리고 부모 page의 routing key를 삭제하기 위해 2번으로 되돌아 갑니다.

##### 상세
우선, 위에서 구현된 `db_find()` 함수를 사용하여 삭제하려는 record가 있는지 확인합니다. 해당 record가 존재하면 `delete_entry()` 함수를 호출함으로써 삭제를 진행합니다.

* #### `void delete_entry(pagenum_t n, int64_t key)`
internal 혹은 leaf page에서 key에 해당하는 entry나 record를 삭제 후 b+ tree sturcture를 유지시켜주는 함수입니다. 이 함수는 우선 key를 삭제하기 위해 `remove_entry_from_page()` 함수를 호출합니다.

* #### `pagenum_t remove_entry_from_page(pagenum_t n, int64_t key)`
internal 혹은 leaf page에서 각각의 경우에 entry나 record를 삭제하고 tidiness를 위해 element들을 shifting 해준 후 삭제가 진행된 page의 번호를 반환합니다. internal page와 leaf page의 layout이 다르기 때문에 n에 해당하는 page의 타입을 확인 후 각 타입에 맞게 삭제와 정돈을 진행해 주어야 합니다.

`remove_entry_from_page()`로 삭제가 진행된 page의 번호를 반환받은 후, 해당 번호의 page가 root page이면 `adjust_root_page()` 함수를 호출하고, 그렇지 않고 해당 번호의 page의 key의 개수가 0이면 `delayed_merge()` 함수를 호출하게 됩니다.

* #### `void adjust_root_page(header_page_t * header, pagenum_t root_page_num)`
root page에서 삭제가 이루어졌을 때 호출되는 함수입니다. 또한 root page는 internal page 일 수도, leaf page 일 수도 있다는 점을 유의해야합니다. 삭제 후, root page의 key의 개수가 0이 아니면 root page는 여전히 유효하며 추가적으로 할 작업이 없습니다. 따라서 그대로 종료되어 `db_delete()` 함수도 종료되게 됩니다. 반면 root page의 key의 개수가 0일 경우, root page는 empty page이므로 root page를 `file_free_page()`를 통해 free page로 반환하고 header page의 정보도 수정해 주어야 합니다.

여기서 특별한 경우가 있는데, root page의 key의 개수가 0이더라도 root page가 internal page이고 left most down page가 남아있으면 해당 page가 새로운 root page가 됩니다. 이렇게 `adjust_root_page()` 함수가 진행되고 종료가 됩니다.

### Implementing delayed merge
기존의 in-memory based b+ tree의 `delete()` 함수는 key를 삭제 후 key의 개수가 capacity보다 작아지면
이웃 노드와 합치거나 이웃 노드에서 빌려오는 방식을 취하고 있습니다. 하지만 disk based b+ tree의 `db_delete()` 함수를 동일한 방식으로
구현할 시 빈번한 structure modification으로 인한 disk I/O가 증가하므로, disk I/O를 최대한 줄이기 위해 page의 key들이 다 사라졌을 때 
이웃 page와 합치는 delayed merge를 구현합니다. 좀 더 정확히 말하자면, leaf page의 경우에는 record들이 다 사라졌을 때, internal page의 경우에는 entry(key, pagenum 쌍)와 left most down page가 다 사라졌을 때 이웃 page와 병합하게 됩니다.

* #### `void delayed_merge(pagenum_t parent, pagenum_t neighbor, pagenum_t n, int neighbor_index, int64_t k_prime)`

들어가기 전, 설명을 용이하게 하기 위해서 삭제가 일어난 페이지를 page라고 하고, page 함께 merge가 수행될 왼쪽의 이웃 페이지를 neighbor page라고 하겠습니다. 그리고 함수 parameter 중 k_prime은 page가 합쳐진 후 부모 page에서 삭제 해야하는 routing key입니다. 병합 과정은 삭제가 일어난 page가 leaf인지 internal인지에 따라 다릅니다. 

1.  leaf page인 경우

    이 경우, 크게 두가지로 나뉘게 됩니다.

    1-1.  page가 부모의 left most child page가 아닐 때

    이때는 negibor page의 right sibling leaf page number를 page의 right sibling leaf page number로 바꿔줍니다. in memory b+ tree의 leaf page들은 포인터를 통해 linked list 형식으로 연결되어 있지만, disk based b+ tree에선 page 번호가 포인터 역할을 수행하기 때문입니다. 이후에 k_prime을 부모 페이지에서 삭제하기 위해 `delete_entry()` 함수를 호출하게 됩니다.

    1-2.  page가 부모의 left most child page일 때

    이 경우는 또 다시 두가지 경우로 나뉘게 됩니다.

        1-2-1. page가 부모의 마지막 남은 자식일 때

        page가 부모의 마지막 자식이므로 이제 부모는 empty page가 됩니다.
        그리고 부모의 left most down page number 값을 0으로 만들어 줍니다.

        1-2-2. page가 부모의 마지막 남은 자식이 아닐 때

        page가 부모의 left most child page이지만 sibling page들이 존재합니다.
        여기서 첫번 째 sibling page를 부모의 left most child page로 설정해 주어 `delete_entry()`가 실행되기 전 기초 작업을 해줍니다.

    page가 부모의 left most child page이기 때문에, 해당 page의 왼쪽에 leaf page가 존재하면(왼쪽 서브트리의 right most leaf page)
    그 leaf page의 right sibling page number가 page의 right sibling page를 가리키도록 만들어 주어야 하고 이때 
    `get_left_sibling_leaf_page_num()` 함수가 호출됩니다. 마지막으로 routing key인 k_prime을 부모 page에서 제거 해주는 과정을 위해 
    `delete_entry()` 함수가 호출됩니다.

2.  internal page인 경우

    leaf page 경우에는 delayed merge를 수행할지 결정하기 위해 key의 개수가 0인지 확인해야합니다. 따라서 num_key 필드만 확인해주면 되지만 internal page는 key 말고도 가장 왼쪽 자식 페이지를 가리키는 leftmostdown_page_num 필드가 하나 더 존재합니다. 해당 필드가 0이 아니면 page의 가장 왼쪽 자식 page가 존재한다는 의미입니다. 다시 말해, num_key 값이 0임과 동시에 해당 필드도 0이어야 page의 key 개수가 0이라고 간주하고 `delayed_merge()`를 수행합니다. 따라서 internal page의 경우 delayed merge를 진행할 지 여부를 해당 필드의 값이 0인지 아닌지로 판단하게 됩니다. 이는 1-2-1의 과정이 있기에 가능한 것입니다.   
이후엔 크게 두가지 경우로 나뉩니다.

    2-1.  page가 비어있지 않은 경우, 종료되고 `db_delete()` 함수가 종료됩니다.

    2-2.  page가 비어있는 경우에는 병합이 실행되어야 하며, 이때는 leaf page인 1의 경우와 동일한 흐름으로 진행되다가
`delete_entry()` 함수를 호출해 routing key인 k_prime을 부모 page에서 제거 해주는 과정을 수행하게 됩니다. internal page는 leaf page와
달리 linked-list 형태로 이어져 있지 않기 때문에 해당 사항만 다른 점입니다.
------------------------------------------------------------------------












