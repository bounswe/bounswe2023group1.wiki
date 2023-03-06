# Research
## [NumPy](https://github.com/numpy/numpy) 
_prepared by Alperen Dağı_

### Introduction 

The Python package NumPy is used for numerical computation, data analysis, and scientific computing. It offers functions for working with arrays and matrices as well as a robust N-dimensional array object.

### Pros

- NumPy offers a wide variety of mathematical functions. 
- NumPy arrays are particularly efficient.
- NumPy works nicely with Python libraries for scientific computing.

### Cons

- NumPy has a steep learning curve for beginners.
- NumPy's documentation might be challenging .
- For particularly big datasets, NumPy arrays can be memory-intensive.

### Example
``` python
import numpy as np

# Create a 2x3 array with random values
arr = np.random.rand(2, 3)

# Calculate the mean of the array
mean = np.mean(arr)

# Print the mean
print(mean)
```

***

## [mpi4py](https://github.com/mpi4py/mpi4py) 
_prepared by Volkan Öztürk_

### Introduction 

Mpi4py is a Python package for developing MPI programs with Python. (MIMD type parallel algorithms according to Flynn's Taxonomy.) It enables to exploit multiple processors to design and run programs with Python scripts.

### Pros

- It is easy to use. Mpi4py provides simple Python interface for MPI. So, for a developer, it is easy to design parallel algorithms with Python.
- New communicators can be easily created with ```COMM_WORLD```.
- Blocking/Nonblocking and One/Two Sided communications are all supported by the package.

### Cons

- It requires a background on parallel algorithms topic to use mpi4py package comfortably.
- Communications types are not very well explained in the documentation, could have been enhanced with some examples.
- There is not any trivial debugging tool provided by the package.

### Example
``` python

# Basic code with mpi4py. Every processor prints their own rank respectively.

from mpi4py import MPI

comm = MPI.COMM_WORLD # Communicator instance
world_size = comm.Get_size() # Number of processors
rank = comm.Get_rank() # Rank of the processor

print("Hello from rank:", rank)

```
