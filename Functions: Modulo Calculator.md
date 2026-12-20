# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```
def result(a, b):
    modulo = a % b
    print(modulo)

a = int(input("Enter first integer: "))
b = int(input("Enter second integer: "))

result(a, b)
```

## Output
<img width="920" height="300" alt="Screenshot 2026-12-20 195511" src="https://github.com/user-attachments/assets/6cb125dc-8835-4e96-9449-8ac6d3d0eee2" />
<img width="355" height="232" alt="Screenshot 2026-12-20 195517" src="https://github.com/user-attachments/assets/999d01ca-7080-4e7e-bf51-a1fd98fcc69b" />

## Result
Thus, the Python program defining the `result(a, b)` function to calculate the modulo using the `%` operator was executed successfully, and for sample inputs **`17`** and **`5`**, the output **`2`** was obtained.
