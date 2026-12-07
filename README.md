# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
Step 1:
Import the NumPy and SciPy libraries.

Step 2:
Get the coefficient matrix (A) and constant matrix (b) as input.

Step 3: 
Use lu() to obtain the L and U matrices and lu_factor() and lu_solve() to solve the system of equations.

Step 4: 
Print the L, U and solution (X) matrices.

## Program:
(i) To find the L and U matrix
```
/*
Program to find the L and U matrix.
Developed by: L Jessica effrosini
RegisterNumber: 212224110026
*/
'''Program to find L and U matrix using LU decomposition.
Developed by: L Jessica Effrosini
RegisterNumber: 212224110026
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A=np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
/*
Program to find the LU Decomposition of a matrix.
Developed by: L Jessica effrosini
RegisterNumber: 212224110026
*/
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor,lu_solve
A=np.array(eval(input()))
b=np.array(eval(input()))
lu,piv=lu_factor(A)
X=lu_solve((lu,piv),b)
print(X)
```

## Output:

<img width="1917" height="986" alt="image" src="https://github.com/user-attachments/assets/3a8df190-312a-488f-a1c6-f5770f74a9a7" />
<img width="1917" height="986" alt="image" src="https://github.com/user-attachments/assets/74fbf0b1-3708-4c57-8fd1-3ec7dfec756e" />


## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.

