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

import numpy as np

rows = int(input())
cols = int(input()) 
elements = [int(input()) for _ in range(rows * cols)]
arr = np.array(elements).reshape(rows, cols)

new_col_elements = [int(input()) for _ in range(rows)]
new_col = np.array(new_col_elements)

temp_arr = np.delete(arr, 1, axis=1) 
updated_arr = np.insert(temp_arr, 1, new_col, axis=1)

print(updated_arr)

## Output
<img width="766" height="727" alt="image" src="https://github.com/user-attachments/assets/4938a325-0ed3-43eb-9949-fb621889fe63" />
## Result
The second column was replaced with the new column successfully.
