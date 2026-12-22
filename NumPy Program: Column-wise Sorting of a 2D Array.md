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

rows = int(input())
cols = int(input())

arr = []
for i in range(rows):
    arr.append(list(map(int, input().split())))

a = np.array(arr)

print("Original Array:")
print(a)

sorted_array = np.sort(a, axis=0)

print("Column-wise Sorted Array:")
print(sorted_array)
```
## Output
```python
Input:
3
3
9 3 7
4 8 2
6 1 5
```

Output:
```python
Original Array:
[[9 3 7]
 [4 8 2]
 [6 1 5]]

Column-wise Sorted Array:
[[4 1 2]
 [6 3 5]
```
## Result
Thus, the NumPy program to sort the elements of each column of a 2D array in ascending order using np.sort() with axis=0 was executed successfully.
