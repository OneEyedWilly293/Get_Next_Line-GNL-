# get_next_line

A C function that reads from a file descriptor one line at a time, whatever the length of the line. A Hive Helsinki (42 network) project.

```c
char *get_next_line(int fd);
```

Each call returns the next line, including its `\n` if it has one, or `NULL` at the end of the file or on an error. The caller frees each line.

## Build and run

The repo includes a small test program that prints a file line by line:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c -o gnl
./gnl text.txt
```

`BUFFER_SIZE` sets how many bytes each `read()` asks for. It works with any size from 1 to millions, and gives the same lines either way.

## How it works

- A `static` buffer keeps whatever was read past the end of the current line, so the next call starts from there. There's one buffer per file descriptor, so you can read several files in turn without mixing their lines.
- The function keeps reading `BUFFER_SIZE` bytes and adding them to that buffer until it contains a `\n` or the file ends.
- It cuts the line off the front of the buffer, returns it, and keeps the rest for next time.
- Every allocation is freed on the way out, including on read errors.

## What I learned

How static variables persist between calls, and how to handle memory carefully when a line may arrive in many small pieces.
