# holbertonschool-printf

## Project description

Our homemade "printf" project consists of recreating the standard C library function `printf`.

The main goal is to understand how formatted output works in C by implementing our own version of `printf()`.

Throughout this project, we explore variadic functions, format strings, conversion specifiers and low-level output using the `write()` function.

This project helps us strengthen our understanding of C programming and improve our problem-solving skills.

## Requirements

- Ubuntu 20.04 LTS
- `gcc` compiler
- Code written in C, following the Betty style

## Compilation

`gcc -Wall -Werror -Wextra -pedantic *.c -o printf`

The flags enable strict warnings, and `-o printf` names the executable `printf`.

## Usage

Include `main.h` in your file and call `printf`:

```c
#include "main.h"

int main(void)
{
	int len;

	len = printf("Hello %s, you have %d points\n", "Sam", 42);
	printf("Characters printed: %d\n", len);
	return (0);
}
```

Output:

```text
Hello Sam, you have 42 points
Characters printed: 30
```

## What does it do?

Our homemade `printf` function, written from scratch, takes a format string and a variable number of arguments, formats them, writes the result to the standard output and returns the number of characters printed.

Supported conversion specifiers: `%c`, `%s`, `%%`, `%d` and `%i`.

### Conversion specifiers

Our homemade printf function supports the following specifiers:

`%c`

Prints a single character.

`printf("%c", 'A');`

`%s`

Prints a string of characters. If the string is `NULL`, it prints `(null)`.

`printf("%s", "Hello");`

`%%`

Prints the percentage symbol (%).

`printf("100%%");`

`%d`

Prints a signed integer in base 10.

`printf("%d", -42);`

`%i`

Prints a signed integer in base 10 (same as `%d`).

`printf("%i", 1234);`

This allows the function to handle different types of data and format them accordingly.

## How it works

![Flowchart of printf](Flowchart%20PrintF.drawio.png)

`printf` reads the format string one character at a time, and each character is printed using `putchar`.

When a `%` is read, the function decides what to print next, using the matching argument from the `va_list`.

Unknown specifiers (like `%z`) are printed as they are.

The function returns the total number of characters printed, or `-1` if the format is `NULL` or ends with a single `%`.

## Files

- `main.h` — Header file with the prototypes and the included libraries.
- `printf.c` — Main function: reads the format string and handles `%c`, `%s`, `%%`, `%d` and `%i`.
- `print_int.c` — Prints an integer in base 10 (used for `%d` and `%i`).
- `putchar.c` — Writes one character to standard output with `write`.
- `Flowchart PrintF.drawio.png` — Flowchart of the `printf` function.
- `README.md` — Project documentation.
