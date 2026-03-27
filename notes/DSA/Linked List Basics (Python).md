# 🔗 Linked List Basics (Python) – README

> **Goal:** Understand how to use Linked Lists in Python for DSA & interviews  
> **Level:** Beginner → Interview-ready foundation

---

## 📌 What is a Linked List?

A **Linked List** is a linear data structure where elements (nodes) are **not stored contiguously**.  
Each node contains:

- **value (data)**
    
- **next (pointer/reference to next node)**
    

```
[value | next] → [value | next] → None
```

---

## Basic Node Structure (VERY IMPORTANT)

```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next
```

📌 LeetCode already provides this class — you just **use it**.

---

##  Creating a Linked List (Manually)

Example: `1 → 2 → 3`

```python
n1 = ListNode(1)
n2 = ListNode(2)
n3 = ListNode(3)

n1.next = n2
n2.next = n3

head = n1
```

`head` is the **entry point** of the list.

---

##  Traversing a Linked List

```python
curr = head
while curr:
    print(curr.val)
    curr = curr.next
```

⏱️ Time Complexity: **O(n)**

---

## ➕ Creating a Linked List from an Array

```python
def createLinkedList(arr):
    dummy = ListNode(0)
    curr = dummy

    for val in arr:
        curr.next = ListNode(val)
        curr = curr.next

    return dummy.next
```

Example:

```python
head = createLinkedList([1,2,3,4])
```

---

## ➕ Adding a Node at the End

```python
def addAtEnd(head, val):
    new_node = ListNode(val)
    if not head:
        return new_node

    curr = head
    while curr.next:
        curr = curr.next
    curr.next = new_node
    return head
```

---

## ➕ Adding a Node at the Beginning

```python
def addAtBeginning(head, val):
    new_node = ListNode(val)
    new_node.next = head
    return new_node
```

---

## ❌ Common Mistakes (IMPORTANT)

- Confusing `node.val` with `node`
    
- Assigning `next` to a value instead of a node
    
- Losing the `head` reference
    
- Returning wrong node (`dummy` instead of `dummy.next`)
    

---

## 🧠 Key Rules to Remember

```md
- Linked list is accessed only through head
- One node = gateway to rest of the list
- next always points to a ListNode or None
- Traversal is always O(n)
```

---

## 🧪 PRACTICE PROBLEMS (DO THESE FIRST)

### 🟢 Easy – Traversal & Creation

1. Print all elements of a linked list
    
2. Count number of nodes
    
3. Search for a value in a linked list
    

### 🟢 Easy – Insertion

4. Insert a node at beginning
    
5. Insert a node at end
    
6. Create linked list from array
    

### 🟡 Slightly Advanced

7. Delete a node by value
    
8. Find length of linked list
    

---

## 🎯 What We Will Solve Next (Together)

- Reverse Linked List
    
- Merge Two Sorted Lists
    
- Remove Nth Node From End
    

---

🔥 _If you understand this README, Linked Lists won’t scare you anymore._