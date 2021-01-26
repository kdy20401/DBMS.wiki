**General lock-latch protocol**
============================
project5의 concurrency control에서 사용한 locking protocol을 조금 더 general한 디자인으로 바꾸었습니다.  
project5에서의 record lock을 매다는 과정은 다음과 같습니다.

  1. target record를 가지고 있는 leaf page를 찾는다.
  2. record가 존재함을 확인했으면 page latch를 해제한 후 `lock_acquire()`을 호출해 lock을 record lock list에 매단다.
  3. lock을 획득했으면 2에서 해제했던 page latch를 다시 획득한 후 record를 읽거나 변경한다.

record를 읽거나 변경하는 operation에 대해서만 transaction 기능을 제공하여 record가 이동하거나 삭제되는 상황이 일어나지 않는 project5와 달리,   
record의 삭제나 삽입 operation이 가능한 일반적인 상황에서는 이 과정은 문제를 유발합니다.

record lock을 획득하기 전에 page latch를 해제하기 때문에 이후에 다른 transaction이 야기한 structure modification으로 인해
record가 다른 page로 이동했을 수도 있습니다. 또한, 이미 해당 record에 대한 lock을 획득한 transaction의 삭제 연산으로 인해 record가 삭제되었을 수도 있습니다.
따라서 이러한 상황을 고려하지 않고 `lock_acquire()` 호출 전 확인했던 page에 record가 그대로 존재할 것이라고 가정하고 다시 그 page latch를 잡는 과정은 바람직하지 않습니다.

그리하여, 조금 더 일반적인 디자인은 다음과 같습니다.
  1. lock을 매달러 가기 전(`lock_acquire()` 호출 전)에 page latch를 해제하지 않는다.
  2. lock을 획득했으면 record를 가질만한 page를 찾기 위해 index를 재탐색한다. 

structure modification이 일어나는 상황은 없기 때문에 project6에서 적용한 사항은 1번이며, record lock을 매다는 과정은
  1. target record를 가지고 있는 leaf page를 찾는다.
  2. record가 존재함을 확인했으면 **page latch를 해제하지 않고 `lock_acquire()`을 호출해 lock을 record lock list에 매단다**.
  3. lock을 획득했으면 record를 읽거나 변경한다.

이렇게 바뀌였습니다. `lock_acquire()` 호출 후 즉시 lock을 획득하였으면, page latch는 이미 잡혀있으므로,
lock table latch를 해제한 후 연산을 수행하면 됩니다. 반면 lock을 획득하지 못하고 기다려야 하는 상황이라면
page latch를 해제하는 과정을 거친 후 잠이 들어야 합니다.

(B+ tree index 탐색 속도를 늘리기 위해 internal page와 leaf page의 key 배열 탐색 알고리즘을 linear search에서 binary search로 수정하였습니다.)

