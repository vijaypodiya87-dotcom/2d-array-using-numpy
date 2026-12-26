```python
import numpy as np

A = np.array([[2, 4, 6], [5, 3, 2]])

print("Number of dimensions:", A.ndim)
print("Size of array:", A.size)
print("Shape of array:", A.shape)

B = np.array([[1, 2, 3], [4, 5, 6]])

print("Addition:")
print(A + B)

print("Subtraction:")
print(A - B)

print("Element-wise multiplication:")
print(A * B)

print("Transpose:")
print(A.T)

