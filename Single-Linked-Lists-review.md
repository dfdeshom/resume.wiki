# Single linked lists

Usual set-ups:

Simple:
```python
class ListNode:
   def __init__(self,data):
      self.data =data
      self.next = None
```

Example:
```python
w = ListNode("a")
w.next = ListNode("b")

```

More detailed setup, allows for more control and is easier to use in certain cases: eg you want to keep track of the head and tail: 

```python
class Node:
   def __init__(self,data):
      self.data = data
      self.next = None

class ListNode:
   def __init__(self):
      self.head = None
```

Example:
```python
w = ListNode()
w.next = Node("a")
```

### Common basic operations
It should be easy to write out:
- traversal
- Insertion at position, 
- appending, 
- delete at position/ delete node

### Patterns for traversal:
Some I've noticed

- start at the head and end until `None`
```python
curr = head
while curr:
   curr = curr.next
```

- 2-pointer method of traversal. This is much more useful and builds on the previous one: have a prev and curr pointer and advance until the end of the list
```python
prev = None
curr = head
while curr:
   # do stuff
   prev = curr
   curr = curr.next
```

Often we'll want to find the node that comes before the current node and this helps. A classic example is node deletion: to remove the current node N, we must point its predecessor S to N.next 

### Special cases when working linked lists problems
They are:
- the list is empty
- the list only has 1 value
- the value we want to operate on is at the head
- the value we want to operate on is at the tail

Usually these require special handling.

## More advanced ops

### swap nodes A and B
This is another case where having the prev pointer helps. This is essentially 4 operations: change next on 2 predecessor nodes on A and B, change next on A and B.
```
# swap preds
prevA.next = B
prevB.next = A

# swap nodes
tmp1 = A.next
A.next = B.next
B.next = tmp1
```

### reverse list
Make every next pointer point to its predecessor. We need the prev pointer for this one. Example

```python
prev = None
curr = head
while curr:
   # do stuff: reverse link 
   curr.next = prev

   # keep walking the list
   prev = curr
   curr = curr.next
return prev
```
Also useful for problems involving deleting kth last of every k element. Use first pointer to point to head at the beginning, second one to point to kth element. Loop and move both pointers until second one reaches the end. The prev pointer will thus be (k+1) away from the end of the list

### find a cycle in a linked list
Some solutions:
- walk and hash every node's address. If a node address is in the dict, there is a cycle

- mark each node as visited. This requires  a change in the Node class

- use Floyd's cycle algorithm: Traverse linked list using two pointers. 
   - Move one pointer(slow_p) by one and another pointer(fast_p) by two. 

    - If these pointers meet at the same node then there is a loop. If pointers do not meet then linked list doesn’t have a loop 

Similar problems: find if 2 lists overlap


### iterating on 2 lists at once
Common for problems like merging sorted lists


## Practice
https://leetcode.com/tag/linked-list/