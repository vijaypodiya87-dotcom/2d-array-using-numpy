import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])

print("Two Dimensional Array:") 
print(a)

print("Element at Row 1, Column 2:", a[1, 2])

print("First Row:", a[0])

print("Second Column:", a[:, 1])

print("Array Shape:", a.shape)

print("Addition:")
print(a + 10)
