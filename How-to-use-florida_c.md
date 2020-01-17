# Usage

After you have build the project you will have fltc in the bin directory. When making a program with florida_c start by making a project directory.
1. create fl_src directory within your directory
2. create c_src (or other custom dir name using option -dDIR_NAME) directory within your directory
3. create your source code with .fl.c extension within the fl_src directory
4. run fltc from your project directory (one level above the two directories we created)
5. use your friendly C compiler to compile c_src/source.c
6. build this workflow (4+5) into your Makefile

## Notes

* Recommend using gcc options -Wno-pointer-sign and -Wno-main. You will get spurious warnings from the compiler about pointer sign not being correct for string functions like strlen. These are because the compiler thinks char != unsigned char AND char != signed char. Same goes for main().