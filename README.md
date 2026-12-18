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


## Bonus part

`make bonus` builds the version with the `-`, `0`, `+`, ` ` and `#` flags,
width and precision (`srcs/main_bonus.c`).

**Known gap.** When zero-padding is combined with a prefix (`0x`, `+` or a
space), the zeros are printed *before* the prefix: `%#010x` on 255 gives
`0000000ff` instead of `0x000000ff`, `%+05d` on 42 gives `00+42` instead of
`+0042`. Precision 0 on the value 0 loses the sign and miscounts the width
(`%+.0d`, `%#5.0x`). `%#o` is not supported — `o` is not among the conversions
the subject asks for.

31 of 37 tested flag combinations match the libc byte for byte.

## Notes

The format string is parsed once, left to right, and each conversion is handed
to its own function — the bonus version reuses the same parser and only adds
the flag handling in `parsing.c` and `align.c`.
