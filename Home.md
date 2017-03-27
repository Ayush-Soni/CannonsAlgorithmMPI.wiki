# Cannon's Algorithm using MPI

## Input/Output
    
    - Input: 
        The program by default takes no input, and uses default values for matrices A and B. The dimensions of the matrices is equal to the square root of the number of processing elements being used. So an execution with "mpiexec -n numPEs CannonsAlgo.exe" uses sqrt(numPEs) as dimensions. The program can be easily altered by for custom input.

    - Output: 
        The program displays all the intermediate results, along with the final result of the matrix multiplication


## MPI Usage
    
The program mostly uses MPI's interface functions MPI_Ibsend() and MPI_Ibrecv, which are used to provide enough buffer space for all the PEs to communicate simultaneously. MPI_Barrier() function is used to synchronize the various PEs and get the desired result.


## Algorithm
    row i of matrix a is circularly shifted by i elements to the left.
    col j of matrix b is circularly shifted by j elements up.
    Repeat n times:
        p[i][j] multiplies its two entries and adds to running total.
        circular shift each row of a 1 element left
        circular shift each col of b 1 element up