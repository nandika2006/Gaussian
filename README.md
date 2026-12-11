# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Import the NumPy library using import numpy as np.

2. Get the coefficient matrix and constant values from the user and store them in a NumPy array.

3. Apply Gaussian Elimination to convert the augmented matrix into an upper triangular matrix using elementary row operations.

4. Use back substitution to find and display the solution of the given system of linear equations.

## Program:
```
/*
Program to find the solution of a matrix using Gaussian Elimination.
Developed by: Nandika S
RegisterNumber: 212224230175
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
import sys
n=int(input())
a=np.zeros((n,n+1))
x=np.zeros(n)
for i in range(n):
    for j in range(n+1):
        a[i][j]=float(input())
for i in range(n):
    if a[i][i]==0.0:
        sys.exit('Divide by zero detected!')
    for j in range(i+1,n):
        ratio=a[j][i]/a[i][i]
        for k in range(n+1):
            a[j][k]=a[j][k]-ratio*a[i][k]
x[n-1]=a[n-1][n]/a[n-1][n-1]
for i in range(n-2,-1,-1):
    x[i]=a[i][n]
    for j in range(i+1,n):
        x[i]=x[i]-a[i][j]*x[j]
    x[i]=x[i]/a[i][i]
for i in range(n):
    print('X%d = %0.2f' %(i,x[i]), end = ' ')

*/
```

## Output:
<img width="1214" height="605" alt="Screenshot 2026-12-11 140801" src="https://github.com/user-attachments/assets/5ab735d1-ddc5-4f4b-8fb1-82c0b1f027f0" />





## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

