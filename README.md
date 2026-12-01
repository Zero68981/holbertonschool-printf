Integration Project: printf

![Flowchart de _printf](flowchart_printf.drawio)

Project Description
The _printf() project consists of recreating the standard C library function printf().

The main goal is to understand how formatted output works in C by implementing our own version of printf().

Throughout this project, we explore variadic functions, format strings, conversion specifiers and low-level output using the write() function.

This project helps us strengthen our understanding of C programming and improve our problem-solving skills.

What does it do?
our "homemade" printf function written from scratch takes the a forma of string variable and numbers of arguements formats them and write the results  adn then returns all the characters printed.

supported conversion specifiers: %c, %s and %%.
# holbertonschool-printf

 # Project description

The "printf" project consists of recreating the standard C library function `printf()`.

The main goal is to understand how formatted output works in C by implementing our own version of `printf()`.

Throughout this project, we explore variadic functions, format strings, conversion specifiers and low-level output using the `write()` function.

This project helps us strengthen our understanding of C programming and improve our problem-solving skills.

## What does it do?


our "homemade" printf function written from scratch takes the a format of strings variable and numbers of arguements formats them and write the results  adn then returns all the characters printed.

supported conversion specifiers: 


### Conversion specifiers

our homemade printf function supports the following specfiers;

### Conversion specifiers

Our homemade printf function supports the following specifiers:

`%c`

Prints a single character.

`_printf("%c", 'A');`

`%s`

Prints a string of characters. If the string is `NULL`, it prints `(null)`.

`_printf("%s", "Hello");`

`%%`

Prints the percentage symbol (%).

`_printf("100%%");`

`%d`

Prints a signed integer in base 10.

`_printf("%d", -42);`

`%i`

Prints a signed integer in base 10 (same as `%d`).

`_printf("%i", 1234);`

This allows the function to handle different types of data and format them accordingly.

##### How it works

printf uses strings, a chaacter at the time, they're printed using with putchar.
when "%" is read, the function decides what will be printed nextwith matching arguments from the "va_list"
uncommon specifiers are printed as they are.
as requested the return is the totale amount of character printed or -1 if the format is NULL.

###### files 

`main.h` Header file with the prototypes and the included libraries  
`printf.c`  Main function: reads the format string and handles `%c`, `%s`, `%%`, `%d` and `%i` 
`print_int.c` Prints an integer in base 10 (used for `%d` and `%i`) 
`putchar.c` Writes one character to standard output with `write` 
`Flowchart PrintF.drawio.png` Flowchart of the `_printf` function 
`README.md` Project documentation
 


