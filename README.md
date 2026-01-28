# 🔗 LINKED LIST — BOSHLANG‘ICH → TUSHUNISH

## 1️⃣ Linked List nima?

**Linked List** — bu ketma-ket bog‘langan elementlar to‘plami.

### 📌 Farqi list (array) dan:
- **Array** → elementlar yonma-yon joylashadi
- **Linked List** → har bir element keyingisini ko‘rsatadi

Har bir element **node** deyiladi.

---

## 2️⃣ Node tuzilishi

Har bir **node** 2 qismdan iborat:

1. `data` → qiymat  
2. `next` → keyingi node manzili  

### 🧠 Python misol:

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# 3️⃣ Eng oddiy Linked List yaratish

```python
# node yaratish
a = Node(10)
b = Node(20)
c = Node(30)

# bog‘lash
a.next = b
b.next = c
```

📌 **Natija:**

```text
10 -> 20 -> 30 -> None
```

---

# 4️⃣ Head tushunchasi

- **head** → birinchi node  
- Agar **head** yo‘q bo‘lsa → list bo‘sh

```python
head = a
```

---

# 5️⃣ Linked Listni aylanib chiqish (Traversal)

```python
def print_list(head):
    current = head
    while current:
        print(current.data, end=" -> ")
        current = current.next
    print("None")
```

---

# 6️⃣ Oxiriga element qo‘shish (Append)

```python
def append(head, data):
    new_node = Node(data)

    if head is None:
        return new_node

    current = head
    while current.next:
        current = current.next

    current.next = new_node
    return head
```

⏱ **Time Complexity:** `O(n)`

---

# 7️⃣ Boshiga qo‘shish (Prepend)

```python
def prepend(head, data):
    new_node = Node(data)
    new_node.next = head
    return new_node
```

⏱ **Time Complexity:** `O(1)`

---

# 8️⃣ MUHIM solishtirish (Array vs Linked List)

| Amal          | Array | Linked List |
|--------------|-------|-------------|
| Access       | O(1)  | O(n)        |
| Insert head  | O(n)  | O(1)        |
| Insert middle| O(n)  | O(n)        |
| Delete       | O(n)  | O(n)        |
