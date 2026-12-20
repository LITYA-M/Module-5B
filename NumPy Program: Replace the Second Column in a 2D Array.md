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
```
import numpy as np

r = int(input("Enter number of rows: "))
c = int(input("Enter number of columns: "))

print("Enter array elements:")

a = []

for i in range(r):
    row = list(map(int, input().split()))
    a.append(row)

arr = np.array(a)

print("Enter new column elements:")
new_col = np.array(list(map(int, input().split())))

# Delete second column
arr = np.delete(arr, 1, axis=1)

# Insert new column at index 1
arr = np.insert(arr, 1, new_col, axis=1)

print("Updated Array:")
print(arr)
```


## Output
<img width="1072" height="676" alt="image" src="https://github.com/user-attachments/assets/ba12821a-1a73-40e3-bed0-45c0a52a23f4" />


## Result
The given python program has been executed successfully.
