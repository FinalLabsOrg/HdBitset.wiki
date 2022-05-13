# Parallel considerations
Each hdbitset is designed to run on a single thread, regardless of whether OpenMP or MPI, or both, are used. No native C++ threading codes are used.

## MPI and OpenMP
The system is designed so that each thread can create its own random generator (see the randengine class), seed it, and use it for each hdbitset on that thread.

# Examples
1. An OpenMP implementation of a "lottery" system trying to guess a random hdbitset in parallel.
2. An OpenMP + Open MPI implementation of the lottery. See the main file for the mpirun command line.

# Plans for further development
* Single Instance Storage for a larger number of hdbitsets
* MPI buffer preparator which converts a shared pointer of a hdbitset into an MPI buffer and back

# Hyperdimensional overview
For a detailed explanation of the hyperdimensional operations, please see this paper:
[Lulu Ge, Keshab K. Parhi: Classification using Hyperdimensional Computing: A Review](https://arxiv.org/abs/2004.11204)

See also https://github.com/HyperdimensionalComputing/collection