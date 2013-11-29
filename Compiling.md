### Compiling JKernelMachines
to compile the library, just use the default ant task. Type ant in a terminal:

$ ant

This should produce the jkernelmachines.jar archive.

### Documentation
To compile documentation, use the doc task:

$ ant doc

Documentation should be in the doc/ directory.
You can generate a jar with documentation files with the docjar target:

$ ant docjar

You can also generate a jar with source files using the sourcejar task:

$ ant sourcejar

### JUnit testing
Junit testing procedure is available with the junit target:

$ ant junit

It should not output any warning. If it does and you didn't touch the code at all,
please report it. You need to specify the location of your junit libraries in the configuration file.

### Complete build
To generate all jars and testing, the full task is available:

$ ant full

It should issue all previous tasks.

### EJML (optional)
[EJML](http://code.google.com/p/efficient-java-matrix-library/) can be used a the BLAS engine for some matrix operations. This feature is totally optional and invisible to the user.

To enable EJML at compile time, just copy the 'ejml.jar' file to the JKernelMachines folder before calling ant. The script checks for the availability of the library and compile the wrapper classes.
