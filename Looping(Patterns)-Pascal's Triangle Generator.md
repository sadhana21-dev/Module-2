# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program

<img width="647" height="518" alt="image" src="https://github.com/user-attachments/assets/a5751b6a-d054-4443-af93-d7bfb588446d" />

## Sample Output

<img width="432" height="337" alt="image" src="https://github.com/user-attachments/assets/54d54a39-25b4-4fd3-8ed9-7f04b5467186" />

## Result
The program takes the number of rows from the user and prints Pascal's Triangle by formatting leading spaces for each row and computing each binomial coefficient using $C(n, k) = \frac{n!}{k!(n-k)!}$ via math.factorial().
