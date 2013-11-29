Welcome to the jkernelmachines wiki!

## About

JKernelMachines is a java library for learning with kernels. It is primary designed to deal with custom kernels that are not easily found in standard libraries, such as kernels on structured data. These type of kernels are often used in computer vision or bioinformatic applications. We provide several kernels leading to state of the art classification performances in in computer vision, as well as various kernels on sets. Interestingly, the library is meant to be extended with new kernels easily. Standard SVM optimization algorithms are implemented, but also more sophisticated learning-based kernel combination methods such as Multiple Kernel Learning (MKL), and a recently published algorithm to learn powered products of similarities (Product Kernel Learning). 

## Features

* Several learning algorithms (LaSVM, LaSVM-I, SMO, SimpleMKL, GradMKL, QNPKL, SGDQN, Pegasos, ...)
* Multiclass classification through generic classifiers.
* Datatype agnosticism through Java Generics
* Easy coding of new kernels
* Several standard and exotic kernels (kernel on bags, combination kernels, ...)
* Input system (can read libsvm, csv and fvec files)
* Toys generator for artificial data
* Basic linear algebra package (optionally based on [EJML](http://code.google.com/p/efficient-java-matrix-library/))
* Evaluation and Cross Validation packages
* Stand alone (requires only a working jdk and ant for easy compiling)

## HowTo

* [Compiling](https://github.com/davidpicard/jkernelmachines/wiki/Compiling)
* [Basic Example](https://github.com/davidpicard/jkernelmachines/wiki/Basic-Example)
* [Kernels](https://github.com/davidpicard/jkernelmachines/wiki/Kernel-HowTo)
* [Classifier Training](https://github.com/davidpicard/jkernelmachines/wiki/Classifier-Training)
* [Transductive classifiers](https://github.com/davidpicard/jkernelmachines/wiki/Transductive-Classifiers)
* [Multiclass Training](https://github.com/davidpicard/jkernelmachines/wiki/Multiclass)
* [Reading data](https://github.com/davidpicard/jkernelmachines/wiki/Reading-Data)
* [Data generators](https://github.com/davidpicard/jkernelmachines/wiki/Data-Generators)
* [Basic Linear Algebra](https://github.com/davidpicard/jkernelmachines/wiki/Basic-Linear-Algebra)
* [Evaluation](https://github.com/davidpicard/jkernelmachines/wiki/Evaluation)
* [CrossValidation](https://github.com/davidpicard/jkernelmachines/wiki/CrossValidation)
* [Standalone programs](https://github.com/davidpicard/jkernelmachines/wiki/Standalone-programs)

## Javadoc
Available with the `ant doc` command, or [here](http://davidpicard.github.io/jkernelmachines/doc/)

## FAQ
frequently asked questions are answered [here](https://github.com/davidpicard/jkernelmachines/wiki/FAQ)



##