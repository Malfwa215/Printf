*This project has been created as part of the 42 curriculum by admoufle.*

# ft_printf

## Description

A reimplementation of the C `printf` function, built on top of variadic
arguments and a format parser. It reproduces the behaviour of the libc version
for the conversions required by the subject, and returns the number of
characters actually written — including partial writes and error cases.

## Build

```sh
make
```

The `libft/` directory holds a vendored copy of the library from the previous
project; it is compiled together with the printf sources.

## Usage

```c
#include "libftprintf.h"

ft_printf("value: %d, pointer: %p\n", 42, &value);
```

## What is handled

- the `%c`, `%s`, `%p`, `%d`, `%i`, `%u`, `%x`, `%X` and `%%` conversions;
- variadic argument retrieval, with the correct type promotion for each
  conversion;
- the return value, counting characters actually emitted.

## Notes

The format string is parsed once, left to right, and each conversion is handed
to its own function. Keeping this dispatch separate from the output routine is
what made the bonus flags easy to add later.
