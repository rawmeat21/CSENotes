**Name mangling**, also known as "**decorating**" or "**undecorating**" in some contexts, is a process used by compilers to encode the names of functions and variables in object code.

In C++, function overloading allows multiple functions to have the same name but with different parameter types or numbers. However, when these functions are compiled, the compiler needs a way to differentiate between them at the machine code level.

Remember that how names are mangled are dependent on the compiler.

-> When the compiler encounters a function or variable declaration, it generates a unique mangled name for it based on various factors such as the function's name, its parameters, and its enclosing namespace or class. This mangled name serves as an identifier that distinguishes the function or variable from others with the same name.

-> The mangled name often contains additional information, such as the types of parameters and return values for functions, or **the class to which a member function belongs**. This additional information helps the compiler resolve function calls and variable references correctly, even in the presence of function overloading or member functions with the same name but different classes.

-> When you compile your C++ code into object files and link them together to create an executable, the linker uses the mangled names to resolve symbols. This ensures that each function call or variable reference is directed to the correct location in memory.

Name mangling can complicate debugging, as the mangled names in the object code may not be easily recognizable to the programmer. However, tools like debuggers and symbol tables help map mangled names back to their original human-readable form for easier debugging.


```cpp
// Function 1: Add two integers  
int add(int a, int b) {  
    return a + b;  
}  
  
// Function 2: Add two floating-point numbers  
float add(float a, float b) {  
    return a + b;  
}
```

Let's manually "mangle" these function names according to a simplified set of rules:

- Start with the function name.
- Append the number of parameters.
- For each parameter, append a code representing its type.
- If necessary, include additional information such as return type or class scope.


Based on these rules, the mangled names for our example functions might look like this:

**add_2_int_int** for the function add that takes two integers.

**add_3_float_float** for the function add that takes two floating-point numbers.


Now, let's assume we have a class with member functions:

```cpp
class MyClass {  
public:  
    // Member function: Get the square of an integer  
    int square(int x) {  
        return x * x;  
    }  
};
```
The mangled name for the **square** member function of MyClass might be:

**MyClass::square_1_int**

This mangled name indicates that it's a member function **(MyClass::)** named **square** that takes one integer parameter (**int**).


Modern C++ compilers generate much more complex mangled names, including additional information such as namespaces, template parameters, and more.


## Demonstration

```cpp
#include <iostream>  
  
// Function 1: Add two integers  
int add(int a, int b) {  
    return a + b;  
}  
  
// Function 2: Add two floating-point numbers  
float add(float a, float b) {  
    return a + b;  
}  
  
int main() {  
    int result1 = add(5, 3);  
    float result2 = add(2.5f, 3.7f);  
  
    std::cout << "Result 1: " << result1 << std::endl;  
    std::cout << "Result 2: " << result2 << std::endl;  
  
    return 0;  
}
```

Compile:
```bash
g++ -o name_mangling name_mangling.cpp
```

Then use the **nm** command to inspect the symbols in the compiled binary and observe the mangled names:

```sh
nm name_mangling
```

You’ll see the mangled names listed next to their respective functions:

```
0000000000001159 T _Z3addii  
0000000000001199 T _Z3addff  
                 U __cxa_atexit  
                 U __dso_handle  
00000000000012a8 T __libc_csu_fini  
0000000000001230 T __libc_csu_init  
                 U __stack_chk_fail  
00000000000011e0 t __static_initialization_and_destruction_0(int, int)  
0000000000001260 T _fini  
0000000000001290 R _IO_stdin_used  
                 U _start  
0000000000001229 T main  
0000000000001250 T _start  
00000000000011b8 T __x86.get_pc_thunk.bx
```

1. The first column shows the memory address where the symbol is located. This is the address in the virtual memory space where the function or variable resides.
2. The second column indicates the type of symbol. Common types include:

- **T**: The symbol is in the text (code) section and is globally accessible (e.g., functions).
- **U**: The symbol is undefined, meaning it is referenced but not defined in the current module (e.g., external functions or variables).
- **t**: The symbol is in the text (code) section but has local scope (e.g., static functions).
- **R**: The symbol is in the read-only data section (e.g., constant variables).

3. The third column displays the mangled name of the symbol. This is the encoded name generated by the compiler, which includes information about the function name, parameter types, namespaces, and classes.


Let's interpret some of the entries in the output you provided:

- `_Z3addii`: This is a mangled name representing a function named `add` that takes two integer parameters (**ii** stands for two integers).
- `_Z3addff`: Similarly, this is a mangled name representing a function named add that takes two float parameters (**ff** stands for two floats).
- `__cxa_atexit` and `__dso_handle`: These are external symbols that are referenced but not defined in the current module. They are likely provided by the C++ runtime or standard library.
- `main`: This is the main function of the program, which serves as the entry point for execution.
- `_start`: This is likely the startup code that initializes the program before calling the main function.


## Why name mangling

- **Function Overloading:** In C++, you can define multiple functions with the same name but different parameter lists. Name mangling allows the compiler to differentiate between these overloaded functions by encoding information about their parameter types into their mangled names. This enables the linker to correctly resolve function calls based on the types of arguments passed.

- **Namespace and Class Scope:** Name mangling also helps in distinguishing functions and variables within different namespaces or classes. By encoding namespace or class information into mangled names, the compiler ensures that symbols from different scopes do not collide when linked together.

- **Template Specialization:** C++ templates allow for generic programming, where functions and classes can operate on multiple data types. Name mangling facilitates the identification of template instantiations and specialized template functions by encoding information about template arguments into mangled names.

- **Dynamic Linking and Symbol Resolution:** During the linking phase of program compilation, name mangling aids in resolving symbols by generating unique identifiers for each function or variable. This ensures that calls to external functions or variables from different translation units are correctly linked to their definitions.

- **ABI Compatibility:** Name mangling ensures compatibility across different compilers and platforms by following a standardized encoding scheme. This allows libraries and object files compiled with one compiler to be used seamlessly with programs compiled with another compiler, as long as they adhere to the same name mangling convention.


### How to handle C symbols when linking from C++

In C, names are not mangled as it doesn't support function overloading.

If C++ code calls a C library function, the C++ compiler looks for a mangled symbol name in the compiled C object file (which always contains the original function name), fails to find it, and throws an "undefined reference" linker error.

Note that your code compiles just fine!

A way to fix this is to use `extern "C"`.


```c
extern "C" void callable_from_c(int a) {
    // You can use C++ features inside the body,
    // though the signature must use C-compatible types.
}
```


If you have shared header files used by both C and C++ code, then do this:

```cpp
#ifdef __cplusplus
extern "C" {
#endif

void my_c_function(int x);
int another_c_function(double y);

#ifdef __cplusplus
}
#endif
```

Actually, you might notice that you can do `#include<stdio.h>` inside a C++ file and use it just fine. This is because `stdio.h` (and other header files) contains this same pattern!

But why do we care about header files which are processed and copy pasted into our file before compilation happens? I mean, if the function is already there then there should be no problem with name mangling.

Actually, **header files only contain function _declarations_, while the actual compiled machine code (_definitions_) lives inside pre-compiled `.a` or `.lib` archive files.** 

Whether its a static or dynamic library, the linker tried to find the name from *your object code*, so if it's mangled then linker would ask for a function that doesn't exist.



Source: https://medium.com/@abhishek.ec/c-name-mangling-ce3d0fedf88d