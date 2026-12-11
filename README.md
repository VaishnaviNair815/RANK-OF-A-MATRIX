# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
### Step 1: import os and numpy library 
### Step 2: create a variable to store the array matrix
### Step 3: Using the np.linalg.matrix_rank(), we can find the rank of the given matrix.
### Step 4: print the solution
## Program:
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array( [[3,2,5],[1,1,2],[3,3,6]])
solution=np.linalg.matrix_rank(a)
print(solution)
```
## Output:
<img width="1896" height="981" alt="image" src="https://github.com/user-attachments/assets/9664acb9-2cae-4c78-8619-51cacd4d6133" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

