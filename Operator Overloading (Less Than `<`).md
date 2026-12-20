# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
<img width="688" height="530" alt="image" src="https://github.com/user-attachments/assets/484f894c-d367-492d-a46a-f8a2336a5650" />

## Output
<img width="685" height="287" alt="image" src="https://github.com/user-attachments/assets/703b6b01-f4af-48f3-84f2-bf28d430e142" />

## Result
Thus, operator overloading in Python was successfully demonstrated by overloading the less than (<) operator using the __lt__() special method in class A.
