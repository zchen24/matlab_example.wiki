## About
Documents how to compile MEX file. 

## Basic Concepts
* What is MEX file 
* Setup compiler for mex 

## Compile MEX file with CMake 
See mex_cmake folder, the file is originally from MATLAB file exchange.   

**Advantage:**  
* It works, generated mex file can be used in MATLAB
* You can use QtCreator as IDE 

**Disadvantage:**   
MATLAB sometimes still uses old code.  
This example, directly uses gcc, g++ as compiler instead of mex. Although mex is a scripting 
wrapper for real compilers like gcc, it does more than that. My guess is that it cleans up 
previous shared library loaded in the computer. 

## Use Makefile
Write a Makefile to compile your mex function, directly pass include directories and link directories. 
This is not hard to do, as these information is available in CMake build. To get the information, do 
```make mexTarget VERBOSE=1```. This shows you what header directories and link directories your mex 
file is using. To compile your mex function in MATLAB, you can use ```system('make')``` to call make.
Also, make sure you add the right directory to MATLAB PATH. 


