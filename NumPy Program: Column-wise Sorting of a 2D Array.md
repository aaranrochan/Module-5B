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
import numpy as np

rows = int(input()) 
cols = int(input())
elements = [int(input()) for _ in range(rows * cols)] 
arr = np.array(elements).reshape(rows, cols)

sorted_arr = np.sort(arr, axis=0)

print(arr)
print(sorted_arr)

## Output
<img width="1308" height="676" alt="image" src="https://github.com/user-attachments/assets/f471a012-eaa5-490e-82b0-5c75169c4af1" />

## Result
The 2D array was sorted column-wise in ascending order successfully.
