# Technical-Writing-Portfolio

This repository contains a sample of my technical writing, created to demonstrate clarity, structure, and beginner-friendly explanations.

Included Documents:

1. Pointers in C: A Beginner-Friendly Guide



Pointers are one of the most powerful — and confusing — features in C. A pointer is simply a variable that stores the memory address of another variable. This guide introduces pointers step by step.

Declaring a Pointer:

int x = 42;       // a normal integer variable
int *ptr = &x;    // a pointer to x

&x means “address of x”

int *ptr declares ptr as a pointer to an integer


Accessing the Value with *:

printf("x = %d\n", x);       // prints 42
printf("*ptr = %d\n", *ptr); // also prints 42

*ptr means “the value stored at the address inside ptr”


Changing Values Through Pointers:

*ptr = 99;   // modifies x indirectly
printf("x = %d\n", x); // prints 99

Pointers let you modify variables without accessing them directly.

Why Pointers Matter:

Efficiency: Functions can modify large data without copying it

Flexibility: Enable dynamic memory with malloc

Control: Used in arrays, strings, and system-level programming


Summary: Pointers give direct access to memory. Mastering them unlocks powerful programming techniques in C, but requires careful handling to avoid bugs like segmentation faults.


2. How to Compile a C Program with Multiple Files Using GCC



When working on larger C projects, your program may be split into multiple source files. This guide shows how to compile and run a simple multi-file program using GCC.

Example:

Create two files:

file1.c:

#include <stdio.h>
void greet();

int main() {
greet();
return 0;
}

file2.c:

#include <stdio.h>
void greet() {
printf("Hello from file2!\n");
}

Compiling Both Files Together:

gcc file1.c file2.c -o myprogram

This creates an executable called myprogram.

All source files must be included in the command unless you compile separately.


Running the Program:

./myprogram

Output:

Hello from file2!

Compiling Separately and Linking:

gcc -c file1.c
gcc -c file2.c
gcc file1.o file2.o -o myprogram

The -c flag compiles source files into object files (.o).

Linking combines object files into the executable.


Why This Matters:

Separating code into multiple files improves organization and maintainability.

Object files allow you to recompile only what changed, saving time on larger projects.


Summary: Using GCC for multi-file C programs allows you to build modular code efficiently and maintain control over complex projects.


Why This Project?

As someone starting a career in technical writing, I created these guides to showcase how I can take complex programming concepts and explain them in an easy-to-understand format with clear examples and structured steps.
