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
```
num = int(input("Enter a number: "))
temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10

if rev == num:
    print(f"{num} is a palindrome.")
else:
    print(f"{num} is not a palindrome.")
```    
## Output
<img width="920" height="448" alt="Screenshot 2026-12-20 200331" src="https://github.com/user-attachments/assets/cc29d26c-45a4-486e-9bc9-22788d284a87" />
<img width="410" height="200" alt="Screenshot 2026-12-20 200336" src="https://github.com/user-attachments/assets/7a808102-bf07-421a-9cdc-c49cd053b257" />

## Result
Thus, the Python program to check whether a given number is a **palindrome** using a `while` loop was executed successfully, confirming that **`121`** is a palindrome while **`123`** is not.
