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
```python
import numpy as np

arr = np.array([[10, 20, 30], 
                [40, 50, 60], 
                [70, 80, 90]])

new_col = np.array([99, 88, 77])

arr_deleted = np.delete(arr, 1, axis=1)

updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

print("Original Array:\n", arr)
print("\nUpdated Array:\n", updated_arr)

```

## Output

```text
Original Array:
[ [10 20 30]
 [40 50 60]
 [70 80 90]]
Updated Array:
[ [10 99 30]
 [40 88 60]
 [70 77 90]]
```

## Result
Thus, the NumPy program to delete the second column from a given 2D array and insert a new column at the same position was executed successfully, and the output was verified.
