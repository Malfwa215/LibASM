*This project has been created as part of the 42 curriculum by admoufle.*

# LibASM

## Description

A small library of functions written in **x86-64 assembly** (NASM syntax), with
the same prototypes and the same behaviour as their libc equivalents. The goal
is to touch the calling convention directly: which registers carry the
arguments, which one carries the return value, and how `errno` is set.

## Build

```sh
nasm -f elf64 _ft_strlen.s -o ft_strlen.o
ar rcs libasm.a ft_strlen.o
cc main.c -L. -lasm -o program
```

## What is implemented

- `_ft_strlen` — length of a NUL-terminated string, `rax` as return value.
- `_ft_strcpy` — copy of a string, return value in `rax`.
- `_ft_strcmp` — signed comparison, result in `eax`.

## Notes

The subject also asks for `ft_write`, `ft_read`, `ft_strdup` and a linked-list
module; those are not included in this repository. The PDF of the subject sits
next to the sources for reference.

On Linux x86-64, the arguments arrive in `rdi`, `rsi`, `rdx`, and the syscall
number goes in `rax` — a detail worth checking twice, since a swapped register
produces a silent wrong answer rather than a crash.
