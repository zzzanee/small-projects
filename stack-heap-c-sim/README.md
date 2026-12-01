# C-like memory REPL

This simulator uses C-like commands to demonstrate stack frames, local scope, 
heap allocation, and pointers by showing how commands change simulated memory.


## Datasets

No external datasets are used. Input are either commands entered by the user
or read from a script such as `example.txt`.

## Design

Uses Python's `re` module to parse commands and expressions, and `sys` to detect interactive input/output.

`MemoryMachine` coordinates a `Stack` of `StackFrame` objects and a byte-addressable `Heap`.
Each frame holds local variables; `Pointer` objects identify heap addresses.
`Allocator` tracks the heap's free and allocated regions using `MemoryBlock` objects.

`main()` reads commands, calls `execute()`, and displays memory with `render()`.
`execute()` uses `value()` to parse/evaluate expressions and `destination()` to resolve writes, then updates frame locals or calls heap/allocator methods.

The stack uses a list of frames; each frame uses a dictionary of locals.
The allocator uses an address-ordered list of blocks, and expressions use tuple-based trees. The simulated memory heap is a bytearray, not a heap data structure.

## Algorithms

### Expression parsing and evaluation

Recursive parsing builds an expression tree via tuples, giving PMD%AS evaluation order. Evaluation is via recursive tree traversal and computes child nodes before applying their operator.

### First-fit allocation

The allocator scans blocks in address order and picks the first free block large
enough. Any leftover space becomes a separate free block.

### Free-block coalescing

After freeing a block, the allocator scans for neighboring free blocks that touch
in memory and merges them.



## Run it

```sh
python3 memory_repl.py
```
You start inside `main`, with a 64-byte heap and 16 available frames. Enter one command per line. Trailing semicolons are optional except for `quit`/`exit`.

## Example usage script

Use [`example.txt`](example.txt) as the visual walkthrough of the available
operations, including pointer aliases, nested frames, and allocation reuse.

Run it line by line, or pipe it with:

```sh
python3 memory_repl.py < example.txt
```

## Command reference

### Variables/expressions

| Command | Meaning |
| --- | --- |
| `int x = 10` | Create a local integer. |
| `ptr p = NULL` | Create a pointer with no target. |
| `x = (x + 2) * 3` | Update a local using an expression. |
| `print x` | Print a value below the memory display. |
| `x + 1` | Evaluate and print without storing. |

Expressions support decimal integers, local names, `NULL`, unary `+` and `-`,
and binary `+`, `-`, `*`, `/`, `%`. Arithmetic follows PEMD%AS and division 
truncates to zero (`-7 / 3` = `-2`).

`int` and `ptr` are declaration labels and not enforced types. Plain assignment
can also create a local. Ordinary local arithmetic uses Python integers.

### Heap allocation and pointers

| Command | Meaning |
| --- | --- |
| `ptr p = malloc(8)` | Reserve 8 heap bytes; report their location. |
| `ptr q = calloc(2, 4)` | Reserve 2 × 4 bytes and fill them with zeros. |
| `ptr alias = p` | Copy a pointer, not the bytes it points to. |
| `*p = 42` | Write a signed 4-byte integer through a pointer. |
| `print *p` | Read through a pointer. |
| `p[1] = -7` | Write using an index (which may be an expression). |
| `print p[1]` | Read an indexed integer. |
| `q = p + 1` | Advance one integer: 4 bytes. |
| `q = 1 + p` | Integer + pointer also works. |
| `q = p - 1` | Move backward one integer. |
| `q - p` | Distance between pointers in 4-byte integer elements. |
| `*(p + 1) = 20` | Write through a calculated pointer. |
| `print *(p + 1)` | Read through a calculated pointer. |
| `free(p)` | Release an allocation using its starting pointer. |
| `free(NULL)` | Do nothing. |

`malloc`/`calloc` must be the entire right-hand side of a local assignment.
Their arguments may be integer expressions and must be positive. Heap integers
are signed 32-bit and stored little-endian (least significant byte first).

Heap address zero is valid and is **not** `NULL`. Freeing memory does not erase
its bytes or clear pointer variables. `malloc` will reuse old bytes without 
clearing but `calloc` will zero its allocation.

### Frames and display

| Command | Meaning |
| --- | --- |
| `enter helper` | Push a new frame |
| `leave` | Remove the current frame/its locals. |
| `show` | Redraw the memory display. |
| `quit` or `exit` | Stop the REPL. |

Only the current frame's locals are accessible. Leaving a frame does **not**
free its heap allocation. If you leave `main`, enter another frame before 
assigning locals again.

The display shows every frame, pointer arrows, allocated/free byte ranges,
decimal integers in allocated blocks, and raw hexadecimal bytes. A range like
`heap[0:8]` is end exclusive. A partial integer at the end of an allocation is
shown only in the raw bytes.

## Results and interpretation

### Example result

Enter these commands:

```text
int x = 7
ptr p = malloc(4)
*p = -x
```

Final memory display:

```text
STACK
  main
    x = 7
    p → heap[0] (0x0000)
HEAP (byte ranges; end address excluded)
  heap[0:4] — 4 bytes allocated
    heap[0] = -7
  heap[4:64] — 60 bytes free
RAW BYTES (hex addresses and values)
  0000: f9 ff ff ff 00 00 00 00 00 00 00 00 00 00 00 00
  0010: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0020: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
  0030: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

### Interpretation

The stack holds local integer `x` and pointer `p`; the heap holds the integer `-7`
as bytes `f9 ff ff ff` (little-endian, signed). Writing through `p` changes heap
memory without changing `x`. The allocation uses 4 bytes, leaving 60 bytes free.

## Test cases

| Test | Expected result |
|---|---|
| `print 1 + 2 * 3` | `7` |
| Create `x` in two frames, then leave the inner frame | Original `x` remains unchanged |
| Write through an alias of `p` | Reading through `p` shows the change |
| Free a block, then allocate a smaller block | First-fit reuses the freed region |
| Free adjacent allocations | Regions coalesce |
| `calloc(2, 4)` | Both integers read as zero |
| Request `malloc(65)`, then evaluate an expression | Error reported; REPL continues |

## Expectations and weaknesses

### Expected behavior

The simulator should show how local variables, stack frames, pointer aliases,
and heap allocation/freeing affect memory, including reuse of freed blocks.

### Memory safety

Memory is **not safe** in this demonstration, and it is easy to write unsafe code.
Reads and writes check only the overall heap bounds, not allocation boundaries or whether memory has been freed.
Pointers can access freed memory or overwrite another allocation within the heap; these accesses are not rejected.

### Other limitations

This is only a C-like interpreter: it has no functions, loops, or enforced variable types. Stack frames are managed manually, heap integers are always 4 bytes, and memory capacity is fixed.

## Improvements applied

Before, there was no error handling and any mistaken input would crash the entire program.
Now many circumstances result in an error within the REPL, and will let you continue
whilst still in the same instance.

## References

- [Stack and Heap](https://courses.grainger.illinois.edu/cs225/sp2022/resources/stack-heap/)
- [C pointers](https://www.geeksforgeeks.org/c/dynamic-memory-allocation-in-c-using-malloc-calloc-free-and-realloc/)
- [Endianness](https://www.geeksforgeeks.org/dsa/little-and-big-endian-mystery/)
- [First-fit Alloction](https://courses.grainger.illinois.edu/cs240/sp2021/notes/heapMemoryAllocation.html)
- [Python bytearray](https://www.geeksforgeeks.org/python/python-bytearray-function/)
