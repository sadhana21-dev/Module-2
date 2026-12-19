## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

<img width="666" height="465" alt="image" src="https://github.com/user-attachments/assets/8d0888da-8f44-40b4-ab79-c883a8a54d5f" />

## Output

<img width="332" height="196" alt="image" src="https://github.com/user-attachments/assets/fa1f67a5-7bf3-4478-a916-fd3aae3e66cb" />

## Result
The program reverses the digits of the input integer using a while loop (rev = (10 * rev) + temp % 10 and temp = temp // 10) and compares rev with the original num to determine whether it is a palindrome.
