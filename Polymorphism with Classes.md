# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
<img width="667" height="482" alt="image" src="https://github.com/user-attachments/assets/95120652-c225-463b-929b-8b20333b9be3" />
<img width="658" height="400" alt="image" src="https://github.com/user-attachments/assets/4daa50ba-d4a5-4ae4-9b04-9e3e84557a35" />

## Output
<img width="692" height="446" alt="image" src="https://github.com/user-attachments/assets/f565790d-6c4a-49d1-a16a-24c5fc50d273" />

## Result
Thus, polymorphism in Python using classes was successfully demonstrated by defining Beans and Mango with identical type() and color() method interfaces and passing their instances to the generic function func(obj).
