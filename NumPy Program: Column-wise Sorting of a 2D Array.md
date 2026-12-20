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
```python
import numpy as np
rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print("Enter the elements row by row (space-separated):")
elements = []
for i in range(rows):
    row = list(map(int, input(f"Row {i + 1}: ").split()))
    elements.append(row)

arr = np.array(elements)

sorted_arr = np.sort(arr, axis=0)

print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted Array:")
print(sorted_arr)
```

## Output

```text
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row by row (space-separated):
Row 1: 12 45 7
Row 2: 5 23 19
Row 3: 30 10 3

Original 2D Array:
[[12 45  7]
 [ 5 23 19]
 [30 10  3]]

Column-wise Sorted Array:
[[ 5 10  3]
 [12 23  7]
 [30 45 19]]
```

## Result
Thus, the NumPy program to sort the elements in each column of a given 2D array in ascending order was executed successfully, and the output was verified.
