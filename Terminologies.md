##### Capacity of an Array
The maximum number of items the array can hold. Capacity of an array can be accessed by using Length property of an array.
##### Length of an Array
The number of items currently in the array. You need to keep track of the length of the array as there is no in-built property for tracking this.
##### Cross-Platform
Cross-platform software can run on most or all systems with little or no modification. Enables programmers to develop software for different platforms (OS/Hardware) by writing a program only once. Dot Net Core project compiled in Linux can be run on windows and vice-versa.
##### Open-Source
Refers to something that people can access, modify, and share because its design is publicly accessible, .NET libraries are open source, meaning, its source code can be accessed by public.
##### Runtime
A runtime is an environment in which programs are executed. In .NET, CLR is an environment in which we can run our .NET applications that have been compiled to IL.
##### Machine-Code
Machine code, also called Machine language is a collection of binary digits or bits that the computer reads and interprets. Machine language is the only language a computer is capable of understanding, and it is the language into which all programs must be converted before they can be run.
##### Assembly Language (ASM)
Machine language is not easy for humans to read or write. Using ASM, programmers can write human-readable programs that correspond almost exactly to machine language. ASM is a low-level language.
##### Assembler
An assembler is a program that converts assembly language into machine code. It takes the basic commands and operations from assembly code and converts them into binary code that can be recognized by a specific type of processor.
##### Source-Code
Source code is the set of instructions and statements written by a programmer using a programming language. This code is later translated into machine language by a compiler. The translated code is referred to as object code.
##### Managed Code
Managed code is just that: Code whose execution is managed by a runtime. In case of .NET, CLR is a runtime. CLR oversees compilation of IL into machine code and then executing it. On top of that, runtime provides several important services such as automatic memory management, security boundaries, type safety etc. 
##### Unmanaged Code
Programmer is in-charge of pretty much everything. The actual program is, essentially, a binary that the operating system loads into memory and starts. Everything else, from memory management to security considerations are a burden of the programmer. Ex: C/C++
##### Compiler
A compiler is a program that can read a program in one language - the source language - and translate it into an equivalent program in another language - the target language.  An important role of the compiler is to report any errors in the source program that it detects during the translation process.  The name compiler is primarily used for programs that translate source code from a high-level programming language to a lower level language (e.g., assembly language, machine code) to create an executable program.
##### Cross-compiler
If the compiled program can run on a computer whose CPU or operating system is different from the one on which the compiler runs, the compiler is a cross-compiler. 
##### Bootstrap-compiler
A bootstrap compiler is written in the language that it intends to compile. Let us say we want to write a compiler for C# using the same C# language. We first write a basic compiler for C# using some other language, let us say C. Now the output of this C code can compile a basic C# code. Now we write a second version of C# compiler in C# code and compile it using the output of C code which was written earlier. Now the output will be a C# compiler written in C# code. 
##### Decompiler
A program that translates from a low-level language to a higher level one is a decompiler. 
##### Interpreter
An interpreter is another common kind of language processor. Instead of producing a target program as a translation, an interpreter appears to directly execute the operations specified in the source program on inputs supplied by the user. The machine-language target program produced by a compiler is usually much faster than an interpreter at mapping inputs to outputs. An interpreter, however, can usually give better error diagnostics than a compiler, because it executes the source program statement by statement. Interpreter goes through the same phases as Compiler, but instead of generating a machine-code output, Interpreter directly executes the statement.
##### Hybrid-Compilers
Hybrid compilers is a combination of compiler and interpreter. Java compilers, for example, combine compilation and interpretation. A Java source program may first be compiled into an intermediate form called bytecodes. The bytecodes are then interpreted by a Java Virtual Machine. A benefit of this arrangement is that bytecodes compiled on one machine can be interpreted on another machine.
#### Metadata
Metadata is binary information describing your program that is stored either in a CLR portable executable (PE) file or in memory. When you compile your code, metadata is inserted into one portion of the output file, and your code is converted to Microsoft intermediate language (MSIL) and inserted into another portion of the file. Every type and member that is defined and referenced in a module or assembly is described within metadata. When code is executed, the runtime loads metadata into memory and references it to discover information about your code's classes, members, inheritance, and so on. If you are familiar with .NET Reflection you can think of metadata as "the data that Reflection accesses". Each .NET assembly stores information about the types and methods it contains, the attributes on those methods, etc. This information is not only needed to run the code, but it needs it for other purposes, like enforcing security and enabling Reflection. So, metadata is "something physical", but most of it is automatically generated from the code you write. Adding attributes to your classes or methods is probably the only way you can directly change metadata.
##### JIT Compilers
Hybrid compilers, just like Interpreter, is slow when compared to compilers. In order to achieve faster processing of inputs to outputs, some Java compilers, called just-in-time compilers, translate the bytecodes into machine language immediately before they run the program to process the input. Hybrid compilers goes through each statement and interprets it every time that statement is encountered. JIT compilers on the other hand converts the entire method into machine code just before the method is invoked and caches it, subsequent calls to the same method will use the cached machine code and thereby improving the runtime performance.
#### NuGet
An essential tool for development platform is a mechanism through which developers can create, share, and consume useful code. Such code is bundled into “packages” that contain compiled code (DLLs) along with other content needed in the projects that consume these packages. Microsoft supported mechanism for sharing code is NuGet, which defines how packages for .NET are created, hosted, and consumed and provides necessary tools for those roles.
##### Assemblies
An assembly is a file that is generated by the compiler upon successful compilation of every .NET application. It can be either a Dynamic Link Library or an executable file. It is generated only once for an application and upon each subsequent compilation the assembly gets updated.
##### DLL
A DLL is a library that contains code and data, in its compiled form, that can be used by more than one program at the same time. DLL’s can be shared.
##### Intermediate Language (IL)
IL is a CPU independent set of instructions that can be efficiently converted to native code. When C# code is compiled, compiler generates IL code instead of machine code. CLR then uses IL code to compile and generate machine code that can be executed. IL is also referred as CIL (Common IL) or MSIL (Microsoft IL). Output is .dll or .exe.
##### Early Binding
The compiler performs a process called binding when an object is assigned to an object variable. Early Binding recognizes and checks the methods, or properties during compile time. In this binding, the compiler already knows about what kind of object it is and what are the methods or properties it holds, here the objects are static objects. The performance of early binding is fast, and it is easy to code. It decreases the number of run-time errors.
##### Late Binding
In late binding, the compiler does not know about what kind of object it is and what are the methods or properties it holds, here the objects are dynamic objects. The type of the object is decided on the bases of the data it holds on the right-hand side during run-time. The performance of late binding is slower than early binding because it requires lookups at run-time.
##### Shallow Copy
Creating a new object and then copying the value type fields of the current object to the new object. But when the data is reference type, then only reference is copied but not the referred object itself. Therefore, the original and clone refer to the same object.
##### Deep Copy
It is a process of creating a new object and then copying the fields of the current object to the newly created object to make a complete copy of the internal reference types. If the specified field is a value type, then a bit-by-bit copy of the field will be performed. If the specified field is a reference type, then a new copy of the referred object is performed.
##### HybridDictionary
Implements IDictionary by using a System.Collections.Specialized.ListDictionary  while the collection is small, and then switching to a System.Collections.Hashtable when the collection gets large. ListDictionary is implemented using singly linked list and is recommended for collections that include fewer than 10 items.
##### Type-Safe
Type-Safe" in general means, it's the characteristic of the code that allows the developer to be certain that a value or object will be of a certain type, so that he can use it in a specific way without fear of unexpected or undefined behaviour. For instance, in C#, you could say the ArrayList class is not type-safe because it can store any object.