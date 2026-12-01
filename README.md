*This project has been created as part of the 42 curriculum by adesmet.*

# get_next_line

## Description

**get_next_line** is a C function that returns **one line at a time** from a file
descriptor, each time it is called.

The goal of the project is to learn how to use **static variables**, how to manage
dynamic memory correctly, and how a program can read a file or the standard input
incrementally without loading the whole content at once.

The function reads from `fd` in chunks of `BUFFER_SIZE` bytes, keeps whatever has
not been returned yet in a static buffer (the *stash*), and returns the next line
on each call. A "line" is a string ending with `\n`, or the last string of the file
if it does not end with a newline.

### Prototype

```c
char	*get_next_line(int fd);
```

| Situation | Return value |
| :--- | :--- |
| A line was read | The line, allocated with `malloc`, including its trailing `\n` (if present) |
| End of file reached | `NULL` |
| Error (invalid `fd`, `read` failure, allocation failure) | `NULL` |

The caller is responsible for `free`-ing every non-`NULL` string returned.

### Mandatory part

- `get_next_line.c`, `get_next_line_utils.c`, `get_next_line.h`.
- Repeated calls in a loop read the whole file, one line at a time.
- Works with any `BUFFER_SIZE` (`1`, `2`, `42`, `9999`, `10000000`, ...) and also
  compiles **without** `-D BUFFER_SIZE`, in which case the header defaults to `1024`.
- Reads regular files **and** standard input (`fd = 0`).
- Returns `NULL` on end of file and on error, without crashing or leaking.

### Bonus part

- `get_next_line_bonus.c`, `get_next_line_utils_bonus.c`, `get_next_line_bonus.h`.
- Supports **multiple file descriptors at the same time**: reading from `fd` 3, then
  4, then 5, then back to 3, keeps an independent reading state for each descriptor
  and never returns a line belonging to another one.
- Implemented with **only one static variable**:
  ```c
  static char	*stash[MAX_FD];
  ```
  A single array indexed by the file descriptor holds every reading state, which is
  exactly what the bonus asks for. `MAX_FD` defaults to `1024`; any `fd >= MAX_FD`
  is rejected safely.

## Algorithm

This section explains the algorithm that was selected and why.

### Strategy: streaming read with a persistent stash

The function is a **single-pass streaming parser**. It never reads the whole file
up front: it reads only as many `BUFFER_SIZE` chunks as needed to reach the next
newline, and it remembers the leftover bytes for the next call in a static pointer.

State kept between calls (mandatory part):

```c
static char	*stash;   /* bytes already read but not returned yet */
```

Each call performs four steps:

1. **`read_to_nl`** — allocate a `BUFFER_SIZE + 1` buffer and call `read` in a loop.
   After every chunk the buffer is appended to the stash with `ft_strjoin`. The loop
   stops as soon as the stash contains a `\n`, or as soon as `read` returns `0`
   (end of file), or immediately on a `read` error.
2. **`get_line`** — find the first `\n` in the stash, allocate a new string and copy
   everything up to and **including** that `\n` (or up to the end of the stash when
   there is no newline).
3. **`clean_stash`** — allocate the new stash from the bytes that follow the returned
   line, free the old stash, and set the stash to `NULL` when nothing is left.
4. **Return** the line. On the next call the function continues from the stash, so no
   byte is read twice and no byte is lost.

Example with `BUFFER_SIZE = 8` and a file containing `"abc\ndef\n"`:

```
call 1: read "abc\ndef\n" -> stash = "abc\ndef\n"
        line  = "abc\n"                -> returned
        stash = "def\n"
call 2: no read needed (newline already in stash)
        line  = "def\n"                -> returned
        stash = NULL
call 3: nothing left -> NULL
```

### Why this algorithm

- **It respects the subject's "read as little as possible" rule.** The read loop
  stops at the first newline, so a huge file is never loaded in memory, and a second
  call does not re-read what is already buffered.
- **It works on non-seekable inputs.** Because it only uses `read`, it works with
  pipes and standard input just as well as with files — `lseek` is forbidden by the
  subject and is not needed at all.
- **Memory stays bounded.** At any moment the function holds at most the pending
  part of the current line plus one `BUFFER_SIZE` chunk, instead of the entire file.
- **It is independent of `BUFFER_SIZE`.** The size only changes how many bytes each
  `read` returns; the logic is identical for `1`, `42` or `10000000`.
- **It follows the project's teaching goal.** The stash is a `static` variable, which
  is precisely the concept the subject is meant to teach. No global variable is used
  (globals are forbidden) and no libft function is used (libft is forbidden here).

### Bonus: per-descriptor state

```c
static char	*stash[MAX_FD];
```

Using an array for the single allowed static variable gives each file descriptor its
own stash slot, so the states can never overwrite each other regardless of the order
in which the descriptors are read. Everything else — reading, line extraction,
cleanup — is the same algorithm as the mandatory part. This one-static-variable
design is what makes the bonus both compliant and naturally correct for interleaved
reads.

## Instructions

### Files

| File | Role |
| :--- | :--- |
| `get_next_line.c` | Mandatory: the main function and its static helpers |
| `get_next_line_utils.c` | Mandatory: `ft_strlen`, `ft_strchr`, `ft_strdup`, `ft_strjoin` |
| `get_next_line.h` | Mandatory: prototypes and the default `BUFFER_SIZE` |
| `get_next_line_bonus.c` | Bonus: multi file descriptor version |
| `get_next_line_utils_bonus.c` | Bonus: same utilities, built for the bonus header |
| `get_next_line_bonus.h` | Bonus: prototypes, `BUFFER_SIZE` and `MAX_FD` |

All files sit at the root of the repository, as required by the subject. The subject
does not require a `Makefile`, so the function is compiled directly with `cc`
together with your own `main`.

### Compilation

Mandatory part:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
	get_next_line.c get_next_line_utils.c main.c -o gnl
```

Bonus part:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
	get_next_line_bonus.c get_next_line_utils_bonus.c main_bonus.c -o gnl_bonus
```

The project also compiles without the `-D BUFFER_SIZE` flag (default `1024`):

```bash
cc -Wall -Wextra -Werror \
	get_next_line.c get_next_line_utils.c main.c -o gnl
```

### Usage example

```c
/* main.c */
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include "get_next_line.h"

int	main(int argc, char **argv)
{
	int		fd;
	char	*line;

	if (argc != 2)
		return (1);
	fd = open(argv[1], O_RDONLY);
	if (fd < 0)
		return (1);
	line = get_next_line(fd);
	while (line != NULL)
	{
		printf("%s", line);
		free(line);
		line = get_next_line(fd);
	}
	close(fd);
	return (0);
}
```

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
	get_next_line.c get_next_line_utils.c main.c -o gnl
./gnl some_file.txt
```

Reading several files at the same time (bonus):

```c
char	*line_a;
char	*line_b;

line_a = get_next_line(fd_a);   /* reads from file A */
line_b = get_next_line(fd_b);   /* reads from file B, A keeps its own stash */
free(line_a);
free(line_b);
```

## Resources

### References

- `man 2 read`, `man 3 malloc`, `man 3 free` — the only external functions allowed
  by the subject.
- [`open(2)` / `close(2)` man pages](https://man7.org/linux/man-pages/man2/open.2.html) — used in the test `main`s.
- [C reference — `<stdlib.h>`](https://en.cppreference.com/w/c/header) — `malloc`/`free` semantics.
- Peer-created testers such as `francinette`, `gnlTester` and `42_GNL_Testers` were
  used during development to verify edge cases.

### AI usage

AI was used for the following tasks, and only on those:

- **Documentation** — drafting and structuring this README: sections, wording, the
  algorithm explanation and the usage examples.
- **Testing advice** — suggesting edge cases (empty file, missing trailing newline,
  interleaved file descriptors, very large `BUFFER_SIZE`) and how to check them with
  `valgrind`.

AI was **not** used to design or write the core logic: the stash handling, the
helpers `read_to_nl` / `get_line` / `clean_stash`, and the per-`fd` static array of
the bonus were designed, written and debugged independently. All code was read,
understood and validated by me before submission.
