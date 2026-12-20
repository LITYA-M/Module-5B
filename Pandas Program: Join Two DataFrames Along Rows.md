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
```
import pandas as pd

student_data1 = {
    'Name': ['Anu', 'Ravi'],
    'Age': [20, 21]
}

student_data2 = {
    'Name': ['Priya', 'John'],
    'Age': [19, 22]
}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0)

print("Combined DataFrame:")
print(df3)
```

## Output
<img width="1052" height="666" alt="image" src="https://github.com/user-attachments/assets/96609c12-4454-4f09-994f-e9c74df28155" />

## Result
The given python program has been executed successfully.
