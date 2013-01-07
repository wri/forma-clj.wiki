We use [JBLAS](http://jblas.org), a fast linear algebra library for Java, for performing [blazing](https://github.com/sritchie/blazer) fast matrix calculations in Clojure. 

Download [jblas-static-Linux-amd64-1.0.3.jar](https://github.com/downloads/sritchie/forma-clj/jblas-static-Linux-amd64-1.0.3.jar) which contains the JBLAS JAR file with ATLAS statically compiled for Ubuntu amd64.

It's also up on [Clojars here](https://clojars.org/forma/jblas).

On Ubuntu, you'll need to also install FORTRAN stuff:

```bash
$ sudo apt-get install libgfortran3
```

Here are the contents of that JAR:

```bash
$ jar -tf jblas-static-Linux-amd64-1.0.3.jar 
META-INF/
META-INF/MANIFEST.MF
org/
org/jblas/
org/jblas/benchmark/
org/jblas/exceptions/
org/jblas/ranges/
org/jblas/util/
lib/
lib/static/
lib/static/Linux/
lib/static/Linux/amd64/
lib/static/Linux/amd64/libjblas_arch_flavor.so
lib/static/Linux/amd64/sse2/
lib/static/Linux/amd64/sse2/libjblas.so
lib/static/Linux/amd64/sse3/
lib/static/Linux/amd64/sse3/libjblas.so
org/jblas/BenchmarkAccess.class
org/jblas/BenchmarkComplex.class
org/jblas/BenchmarkElementwise.class
org/jblas/BenchmarkMatrix.class
org/jblas/ComplexDouble.class
org/jblas/ComplexDoubleMatrix.class
org/jblas/ComplexDoubleMatrixTest.class
org/jblas/ComplexFloat.class
org/jblas/ComplexFloatMatrix.class
org/jblas/ConvertsToDoubleMatrix.class
org/jblas/ConvertsToFloatMatrix.class
org/jblas/Decompose$LUDecomposition.class
org/jblas/Decompose.class
org/jblas/DemoImages.class
org/jblas/DoubleFunction.class
org/jblas/DoubleMatrix$1.class
org/jblas/DoubleMatrix$ColumnsAsListView.class
org/jblas/DoubleMatrix$ElementsAsListView.class
org/jblas/DoubleMatrix$RowsAsListView.class
org/jblas/DoubleMatrix.class
org/jblas/Dynamic.class
org/jblas/Eigen.class
org/jblas/FloatFunction.class
org/jblas/FloatMatrix$1.class
org/jblas/FloatMatrix$ColumnsAsListView.class
org/jblas/FloatMatrix$ElementsAsListView.class
org/jblas/FloatMatrix$RowsAsListView.class
org/jblas/FloatMatrix.class
org/jblas/Geometry.class
org/jblas/JavaBlas.class
org/jblas/MatrixFunctions.class
org/jblas/NativeBlas.class
org/jblas/SimpleBlas.class
org/jblas/SimpleBlasTest.class
org/jblas/Singular.class
org/jblas/Solve.class
org/jblas/TestBlasDouble.class
org/jblas/TestBlasDoubleComplex.class
org/jblas/TestBlasFloat.class
org/jblas/TestComplexFloat.class
org/jblas/TestDoubleMatrix.class
org/jblas/TestEigen.class
org/jblas/TestFloatMatrix.class
org/jblas/TestGeometry.class
org/jblas/TestMatrixFunctions.class
org/jblas/TestSolve.class
org/jblas/TicToc.class
org/jblas/Trigonometry.class
org/jblas/benchmark/ATLASDoubleMultiplicationBenchmark.class
org/jblas/benchmark/ATLASFloatMultiplicationBenchmark.class
org/jblas/benchmark/Benchmark.class
org/jblas/benchmark/BenchmarkResult.class
org/jblas/benchmark/JavaDoubleMultiplicationBenchmark.class
org/jblas/benchmark/JavaFloatMultiplicationBenchmark.class
org/jblas/benchmark/Main.class
org/jblas/benchmark/Timer.class
org/jblas/exceptions/LapackArgumentException.class
org/jblas/exceptions/LapackConvergenceException.class
org/jblas/exceptions/LapackException.class
org/jblas/exceptions/LapackPositivityException.class
org/jblas/exceptions/LapackSingularityException.class
org/jblas/exceptions/SizeException.class
org/jblas/ranges/AllRange.class
org/jblas/ranges/IndicesRange.class
org/jblas/ranges/IntervalRange.class
org/jblas/ranges/IntervalRangeTest.class
org/jblas/ranges/PointRange.class
org/jblas/ranges/Range.class
org/jblas/ranges/RangeUtils.class
org/jblas/util/ArchFlavor.class
org/jblas/util/Functions.class
org/jblas/util/LibraryLoader.class
org/jblas/util/Logger.class
org/jblas/util/Permutations.class
org/jblas/util/SanityChecks.class
```