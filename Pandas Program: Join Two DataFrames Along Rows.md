# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```python
import pandas as pd

student_data1 = {
    'student_id': ['S1', 'S2', 'S3', 'S4'],
    'name': ['Dhanush', 'Praveen', 'Kavin', 'Arun'],
    'marks': [200, 210, 190, 180]
}

student_data2 = {
    'student_id': ['S5', 'S6', 'S7', 'S8'],
    'name': ['Ravi', 'Kumar', 'Ajay', 'Vijay'],
    'marks': [220, 230, 195, 185]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

result = pd.concat([df1, df2], axis=0)

print(result)
```
## Output
```python
  student_id     name  marks
0         S1  Dhanush    200
1         S2  Praveen    210
2         S3    Kavin    190
3         S4     Arun    180
0         S5     Ravi    220
1         S6    Kumar    230
2         S7     Ajay    195
3         S8    Vijay    185
```
## Result
Thus, the Pandas program to join two DataFrames along rows using pd.concat() with axis=0 was executed successfully.
