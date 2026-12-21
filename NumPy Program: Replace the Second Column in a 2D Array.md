# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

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

print("Enter the new column elements (space separated):")
new_col = np.array(list(map(int, input().split())))

print("\nOriginal array:")
print(arr)

deleted = np.delete(arr, 1, axis=1)
print("\nArray after deleting the second column:")
print(deleted)

result = np.insert(deleted, 1, new_col, axis=1)
print("\nArray after inserting the new column at the same position:")
print(result)
```

## Output
```
Enter number of rows: 3
Enter number of columns: 3
Enter the elements row by row (space separated):
1 2 3
4 5 6
7 8 9
Enter the new column elements (space separated):
10 11 12

Original array:
[[1 2 3]
[4 5 6]
[7 8 9]]

Array after deleting the second column:
[[1 3]
[4 6]
[7 9]]

Array after inserting the new column at the same position:
[[ 1 10  3]
[ 4 11  6]
[ 7 12  9]]
```

## Result
The NumPy program to delete the second column of a 2D array and insert a new column at the same position was written and executed successfully, and the output was verified.