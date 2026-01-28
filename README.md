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
