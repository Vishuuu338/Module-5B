# NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
```py
import numpy as np

x = np.array([1, 5, 3, 8, 6, 2, 9])
y = np.array([2, 5, 1, 9, 4, 2, 7])

print("Array x:", x)
print("Array y:", y)

greater = x > y
equal = x == y

print("\nx > y :", greater)
print("x == y:", equal)

condition = greater | equal
print("x >= y:", condition)

indices = np.where(x >= y)

print("\nIndices where x >= y:", indices[0])
print("Elements of x at these indices:", x[indices])
print("Elements of y at these indices:", y[indices])
```

## Output
```
Array x: [1 5 3 8 6 2 9]
Array y: [2 5 1 9 4 2 7]

x > y : [False False  True False  True False  True]
x == y: [False  True False False False  True False]
x >= y: [False  True  True False  True  True  True]

Indices where x >= y: [1 2 4 5 6]
Elements of x at these indices: [5 3 6 2 9]
Elements of y at these indices: [5 1 4 2 7]
```

## Result
The NumPy program to find the indices where elements of x are greater than or equal to the corresponding elements of y was written and executed successfully. The indices are 1, 2, 4, 5 and 6.