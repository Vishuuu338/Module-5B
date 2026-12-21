# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```py
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

print("Enter the elements row by row (space separated):")
data = []
for i in range(rows):
    row = list(map(int, input().split()))
    data.append(row)

arr = np.array(data)

sorted_arr = np.sort(arr, axis=0)

print("\nOriginal array:")
print(arr)

print("\nArray after sorting each column in ascending order:")
print(sorted_arr)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row by row (space separated):
7 2 9
4 8 1
5 3 6

Original array:
[[7 2 9]
 [4 8 1]
 [5 3 6]]

Array after sorting each column in ascending order:
[[4 2 1]
 [5 3 6]
 [7 8 9]]
```

## Result
The NumPy program to sort the elements in each column of a 2D array in ascending order was written and executed successfully, and the output was verified.