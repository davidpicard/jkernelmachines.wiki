### What is JKernelMachines?

JKernelMachines is a java library for learning with kernels. It is primary designed to deal with custom kernels that are not easily found in standard libraries, such as kernels on structured data.
Check the [wiki](https://github.com/davidpicard/jkernelmachines/wiki) for more information.

### What is the targeted audience?

It is primarily designed for researchers looking for Kernel Machines with exotic kernels. If you are looking for an ultra-fast classifier to put into production, you would better look at other popular software. JKernelMachines is meant as a library providing learning algorithms compatible with any kernels, which means you with have to code your final program.

You provide the kernel, with care for the learning, handling data, cross-validation, etc.

### Why should I use it?

It's free (as in free speech), very easy to use, reasonably fast, with a lot of features.

### What do I need in order to use JKernelMachines?

A working jdk, and that's all! JKernelMachines is a completely standalone Java library, meaning that no additional jar files are needed.

### Can I contribute?

Of course! Contributions are encouraged. If you feel a fundamental kernel is missing, you can reach the author (picard -at- ensea -dot- fr) for inclusion in future releases.

### Why don't you use JUnit for unit testing?

Clearly, unit testing is very very rough at the time. The JUnit option was discarded because it would have add a dependency to the library which is completely not the philosophy of JKernelMachines. JKernelMachines is meant to be dead simple. You download the jar, you write you small code using the tutorials, and that's all.

Probably, future versions will include a full unit testing procedure as another project. JUnit will then be surely used to do things well. But until this parallel project sees the light, unit testing in the core library will stay very rough.