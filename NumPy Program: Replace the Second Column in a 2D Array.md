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

rows = int(input())
cols = int(input())

arr = []
for i in range(rows):
    arr.append(list(map(int, input().split())))

a = np.array(arr)

new_col = list(map(int, input().split()))

a = np.delete(a, 1, axis=1)
a = np.insert(a, 1, new_col, axis=1)

print("Updated Array:")
print(a)
```
## Output
Input:
```python
3
3
1 2 3
4 5 6
7 8 9
10 20 30
```

Output:
```python
Updated Array:
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
```
## Result
Thus, the NumPy program to delete the second column and insert a new column at the same position using np.delete() and np.insert() was executed successfully.
