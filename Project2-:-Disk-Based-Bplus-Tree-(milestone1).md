**B+ Tree Operation Analysis**
===================================
disk based b+ tree를 구현하기 전, b+ tree의 기본 연산들을 분석하는 것이 milestone1 입니다.

# **Features of B+ Tree**
* dbms의 index 구조로 사용할 b+ tree는 Amittai Aviram의 bpt.c를 바탕으로 하였습니다.
* routing key만을 담고 있는 internal node와 key와 record정보를 가지는 leaf node로 이루어져 있습니다.
* key의 중복을 허용하지 않으며, 모든 leaf node들은 single linked-list 구조로 연결되어 있습니다.



**Main Operation**
===================

# **1. Find**

**개요** : 찾으려는 key를 가지는 leaf node를 찾고 해당 key를 가지는 record를 찾아 반환합니다.

**흐름** : 우선, `find_leaf()` 함수를 통해 찾으려는 key를 가질만한(possible) leaf node를 찾습니다. 그리고 해당 leaf node의 keys 배열을 순회하며 찾으려는 key값이 있는지 확인합니다. 있다면 해당 레코드의 주소값을 반환합니다.

만약, leaf node의 keys 배열의 i번째 인덱스에 찾으려는 key 값이 존재한다면, record가 존재한다는 것이며 record를 가리키는 주소값은
pointers 배열의 i번째 인덱스에 저장되어있습니다.


# **2. Insert**


**개요** : 추가하려는 key값을 가지는 record를 만들고 적절한 위치의 leaf node를 찾습니다. leaf node에 자리가 있으면 적절한 자리에 삽입 후 종료됩니다. 그러나 자리가 없으면 leaf node를 split 합니다. split 후 중간 key를 부모노드에 추가합니다. 이때도 부모노드에 자리가 없으면 자리가 생길 때 까지 재귀적으로 split합니다.

**특징** : b+ tree의 구조 상, leaf node의 pointer배열의 마지막 값은 바로 오른쪽 leaf node를 가리킵니다. 이는 internal node와 다른 점이며, 따라서 leaf node와 internal node에 삽입할 때 사용되는 함수가 다릅니다.

그리고, 추가하려는 key값을 가지는 record를 담을 leaf node를 찾기 전 예외적인 상황입니다.

1. 추가하려는 record의 key값이 이미 트리에 존재 할 경우

* 중복 key를 허용하지 않기 때문에 그대로 종료됩니다.

2. 아직 트리가 형성되지 않은 경우

* 그리고 아직 트리가 형성되지 않았을 땐 `start_new_tree()` 함수를 호출합니다.


**흐름** : insert 연산의 흐름은 크게 두가지 갈래로 나뉘어집니다.

`find_leaf()` 함수를 통해 record를 추가할 leaf node를 찾았다면 해당 leaf node에 추가할 자리가 있을 때와 없을 때로 나뉘어집니다.

첫째. 해당 leaf node에 추가할 자리가 있을 때

이 경우엔 `insert_into_leaf()` 함수를 호출합니다.
함수 이름 그대로, leaf node의 적절한 자리를 찾아 record를 추가 후 insert 연산이 종료됩니다.

둘째. 해당 leaf node에 추가할 자리가 없을 때

이 경우엔 `insert_into_leaf_after_splitting()` 함수를 호출합니다.

이 함수는 해당 leaf node를 leaf node와 new_leaf node로 나눕니다.
(new_leaf node의 key값들이 leaf node의 key값들보다 큽니다.) 그리고 new_leaf node의 keys배열의 첫번째 값을 부모노드에 routing key로 추가 해 주어야하기 때문에 `insert_into_parent()`를 호출하게 됩니다.

`insert_into_parent()`함수도 노드에 key값을 추가하는 과정을 수반하기 때문에,
부모노드에 자리가 있는 경우와 그렇지 않은 경우로 나뉘게 되게 됩니다.

만약 자리가 있다면 `insert_into_node()`를 호출하게 되고, 적절한 위치에 key를 삽입 후 insert 연산이 종료됩니다.

(parent노드는 leaf node가 아니기 때문에. `insert_into_leaf()`와 다른 함수를 사용합니다.)

만약 자리가 없다면 이 경우에도 해당 노드는 split되어야 하고, leaf node가 아니기 때문에
`insert_into_node_after_splitting()`함수를 호출합니다.
이 함수는 부모노드에 key값을 넣을 자리가 생길때까지 split을 진행하다가
자리가 생기면 `insert_into_node()`를 호출함으로써 internal node에 key를 삽입하게되고 비로소 종료됩니다. 

즉, insert 연산의 핵심은 노드에 key를 추가할 자리가 없는 경우에 `insert_into_leaf_after_splitting()`(leaf 노드에 자리가 없을 때) 혹은 `insert_into_node_after_splitting()`(internal 노드에 자리가 없을 때) 함수를 호출해 split을 계속 진행하다가, key값을 넣을 자리가 생기면 `insert_into_leaf()` 혹은 `insert_into_node()`가 호출되면서 insert 연산이 종료된다는 것입니다.



# **3. Delete**

**개요** : 삭제하려는 key값을 가지는 record를 포함하는 leaf node에서 해당 key와 레코드를 삭제합니다.


**흐름** : delete 연산은 삭제하려는 key값을 가지는 record가 존재하면 `delete_entry()`함수를 호출하여 삭제를 진행합니다.

`delete_entry()`함수는 우선 `remove_entry_from_node()`함수를 호출하여 노드에서 삭제하려는 key와 record를 삭제 후 노드의 tidiness를 위한 추가적인 작업을 수행합니다. 만약 삭제 후 노드에 남아있는 key의 개수가 기준 개수이상이면 그대로 종료되지만, 그렇지 않은 경우엔 이웃 노드와 합침으로써 혹은 노드들을 재배치 함으로써 노드의 key의 개수를 기준 이상으로 유지시킵니다. `remove_entry_from_node()`함수는 internal node와 leaf node에 따라 조금 다르게 동작합니다.

삭제 후 노드에 남아있는 key의 개수가 기준 개수에 미치지 못하는 경우, 다음과 같이 두 가지 경우로 나뉘게 됩니다.

1. key와 record를 삭제했던 노드와 이 노드의 이웃노드를 서로 합치는 경우

이 경우는 두 노드를 합쳐도 key의 개수가 capacity보다 작을 때이며,
`coalesce_nodes()`함수가 호출됩니다. (이때 capacity는 이 두 노드가 leaf node이냐 internal node냐에 따라 달라집니다.) 이 함수는 우선 삭제를 진행한 노드의 key들을 이웃노드로 옮겨줍니다. 그리고 삭제를 진행한 노드의 가장 작은 값이자, 부모노드의 routing key인 k_prime을 지우기 위해 다시 `delete_entry()`함수를 호출하게 됩니다. 따라서 `delete_entry()`함수가 재귀적으로 호출되는 과정에서 노드의 key값을 제거했을때 해당 노드의 key의 개수가 기준 이상으로 유지되는 순간 종료됩니다. 그렇지 않으면 root노드까지 도달하고 `adjust_root()`함수를 호출하고 종료됩니다.



2. 노드들을 재배치 하는 경우

이 경우는 두 노드를 합쳐도 key의 개수가 capacity보다 작지 않을 때이며,
`redistribute_nodes()`함수가 호출됩니다. (이때 capacity는 이 두 노드가 leaf node이냐 internal node냐에 따라 달라집니다.) 이 함수는 삭제를 진행한 노드의 이웃노드의 가장 큰 key와 해당 레코드 한 쌍을 삭제를 진행한 노드의 첫번째 자리로 옮기는 과정을 수행합니다. 즉, 노드의 capacity를 맞추기 위해 이웃노드에서 빌려오는 것입니다. 또한, `coalesce_nodes()`함수가 호출되는 경우와는 달리 한 번의 호출로 delete 연산은 종료됩니다. 두 노드가 leaf node냐 internal node에 따라 실행되는 과정이 조금 다릅니다.



# **Naive designs or required changes for building disk based B+ Tree**


## **1. 노드 타입의 변경**

 기존 in-memory b+ tree의 노드의 단위는 node였다면 on-disk b+ tree에선 노드의
단위가 page로 바뀌게 됩니다. 새로운 노드는 file.h에 page_t 구조체로 정의됩니다. 우선 internal page는 routing key와 자식 page들의 번호를 쌍으로 가집니다. internal page의 fan-out은 249로써 최대 248개의 key-page_number 쌍이 element에 포함이 되어야 합니다. 반면 leaf page는 key값과 그 key값을 가지는 record를 쌍으로 가져야하고, 최대 31개의 레코드를 가질 수 있어야 합니다.



## **2. Mapping Table의 필요성**

 기존의 in-memory b+ tree에서 하위 노드로 내려갈땐 pointer배열을 사용하여 어떤 노드로 내려갈지 결정했다면, on-disk b+ tree에선 페이지 번호를 이용하여 트리를 따라 내려가기 때문에 페이지 번호를 파일상의 페이지의 위치로 변환해주는 mapping table이 필요할 것 같습니다. (이후에 page 번호를 disk 상의 page 위치로 변환해 주고 page를 memory로 올려주는 작업은 file manager API를 통해 이루어집니다.)


## **3. Find**

 in-memory b+ tree의 find 함수와 유사하게, 우선 찾으려는 key를 가질만한 leaf page를 찾습니다. leaf page의 레코드는 key값을 기준으로 정렬되어 있기 때문에 순차적으로 순회하거나 이분탐색을 이용하여 해당 레코드를 찾으면 됩니다.


## **4. Insert**

 in-memory b+ Tree의 insert 함수와 거의 동일한 과정을 따를 것 같습니다. 레코드를 추가할 leaf page를 find 함수를 통해 찾은 후 자리가 있으면 추가 후 종료가 되고, 자리가 없으면 split을 진행합니다. split이 많이 일어나 꽤 높은 높이의 페이지까지 연산이 진행되면 그 만큼 디스크 접근이 많이 일어나므로 시간이 꽤 소모됩니다. 하지만 internal page의 f(fan-out)가 크고 트리의 높이가 O(logf(#page))인걸 감안하면 크지 않은 시간이 소요될 것 같습니다. 또한 page split이 일어나더라도 b+ Tree의 구조는 유지되기 때문에 ISAM의 overflow page를 생성함으로써 발생되는 문제가 발생하지 않습니다.

 

## **5. Delete**

 in-memory b+ tree의 delete 함수는 노드에서 key값과 레코드를 삭제 했을 때
해당 노드의 key의 개수가 기준 개수이상이면 그대로 종료되고, 그렇지 않으면 이웃노드와 합칠지(`coalesce_nodes()` 함수) 혹은 이웃노드에서 key와 레코드를 한쌍 빌려올지(`redistribute_nodes()` 함수) 결정합니다. 이 두 함수는 삭제를 진행한 노드의 key의 개수를 일정이상으로 유지시키기 위해 이웃노드 혹은 부모노드에 접근하게 됩니다. 노드에 접근하는 것은 on-disk b+ tree 에선 디스크 접근을 뜻하며 따라서 이는 수행시간을 크게 낮출 우려가 있습니다. 따라서 delete 연산은 디스크 접근횟수를 줄이기 위해 leaf page의 레코드 개수가 0이 되었을 때 이웃 페이지와 합치는 방향으로 수행됩니다. 다시 말해, 삭제를 진행한 후 레코드 개수가 기준 개수보다 작더라도 이웃 페이지와 합치거나 이웃 페이지에서 레코드를 빌려오는 것을 바로하지 않고 해당 페이지의 레코드의 개수가 더 적어질 때 까지 최대한 기다리는 delayed merge를 수행합니다.




