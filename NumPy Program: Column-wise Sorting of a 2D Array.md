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
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array(eval(input()))
print("Given array")
print('',a)
print()
print(np.sort(a,axis=0))
```
## Output
```
[[9, 3, 7],[4, 8, 2],[6, 1, 5]]
Given array
 [[9 3 7]
 [4 8 2]
 [6 1 5]]

[[4 1 2]
 [6 3 5]
 [9 8 7]]

```
## Result
Thus, the NumPy program successfully sorts the elements of each column of the given 2D array in ascending order using the np.sort() function with axis=0.
