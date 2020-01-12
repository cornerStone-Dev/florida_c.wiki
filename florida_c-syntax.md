# Syntax of florida_c

Throughout this description I will contrast with the C programming language. This is a dialect of C. It has compatibility with most features through C17.



// is a comment

/* this is a comment, no nesting */

1. The star character as it relates to pointers has been replaced with $.
2. The & as it relates to taking an address has been replaced with @.

3. When accessing a struct through a pointer the '->' operator is optional. Use '.' and it will be automatically changed to '->' when it is needed.
4. Functions, globals, and types are C "static" scope by default. This means they are not public or callable outside of the fl_src directory code.
5. Use keyword "pub" to make functions, globals, and types public and they will be added to an interface.h file for you automatically.
6. Static keyword is gone, for scoping see 4 and 5 above. For local variable persistence use the new keyword "persist".
7. "++" and "--" operators have been removed in favor of the "+=1" and "-=1" because the increment operators cause too much mental gymnastics with *pointer++ doing unnecessary magic is this not obviously intuitive. I know this will be a polarizing stance.
8. "typedef" keyword removed.
9. New basic types, u8 s8 ... u64 s64 and f32 f64. These types cannot be "typedef" into another name. The amount of confusion over retyped basic types is avoided. If you "must" do this then make a single member struck. It will be equally efficient.
10. struct, union, enum, and function pointers have new syntax. They require "S_", "U_", "E_", and "F_" prefixes on their type names respectively. This removes all lexical ambiguity in the C language over identifiers vs types.
Ex:

`struct S_Car {
	u32 trunk;
};`

`union U_64bytes {
	u64 integer;
	u8  array[8];
};`

`enum E_vals {
	zero_val
};`

`fnptr s32 F_adder(s32, s32); // new type is "F_adder" which is a function which takes parameters two parameters of s32 and returns s32.`

11. Use types directly for variables: S_Car honda;
12. Use "T_" to escape types out of scope or that come from standard C.