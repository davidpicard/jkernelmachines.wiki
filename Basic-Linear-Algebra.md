The package `fr.lip6.jkernelmachines.util.algebra` contains some classes to perform basic operations on vectors and matrices. To avoid defining new datatypes, all operations are performed on arrays of double:

    double[] vector;
    double[][] matrix;

The matrix format follows the classical algebra notation (first index are the lines, and second are the columns), and not the column vector format encountered in hardware optimized libraries.

The package provides both in place and allocating operations. For example, a multiplication between 2 matrices can be performed by allocating the destination matrix:

    double[][] in1, in2;
    ...
    double[][] out = MatrixOperations.mul(in1, in2);

Or in place as in

    double[][] out, int1, in2;
    ...
    MatrixOperations.mul(out, in1, in2);

In that case `out` has to be allocated by the user before the call to `mul`

A eigen decomposition can be performed like this

    double[][] X;
    double[][][] ei = MatrixOperations.eig(X);
    // reconstructing the original matrix
    // from the eignvectors ei[0] and the eigenvalues ei[1]
    double[][] Xrec = MatrixOperations.mul(ei[0], MatrixOperations.mul(ei[1], MatrixOperations.trans(ei[0])));

