# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
<img width="682" height="537" alt="image" src="https://github.com/user-attachments/assets/d7888871-c83e-4067-a201-e8f9d4da1e49" />
<img width="663" height="425" alt="image" src="https://github.com/user-attachments/assets/5c6757bf-94a2-4323-a7dc-7ccbcb88f023" />

## Output
<img width="676" height="223" alt="image" src="https://github.com/user-attachments/assets/e6d746e1-0739-4f72-a774-f350dd11544e" />


## Result
Thus, the abstract class Shape with the abstract method calculate_area() was successfully created and implemented in the Rectangle and Circle subclasses to compute their respective areas.
