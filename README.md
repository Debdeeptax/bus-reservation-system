# Bus reservation system

A command-line program in C for viewing buses, booking and cancelling tickets, and checking seat status. It keeps its data in text files.

## Run it

The program uses Windows-only functions (`itoa` and `cls`), so compile it on Windows, for example with MinGW:

```bash
gcc code.c -o bus
bus
```

Before you start it, create `tr1.txt` to `tr5.txt` in the same folder, one for each bus. Each file holds the number of free seats, for example `32`.

## What I practised

File handling, functions, arrays and menus in C.

## Known limits

- It does not check for missing files or invalid input.
- It does not stop you from booking more seats than are free.
