**Status: implemented.** Arrays in C2BF were left unfinished at the submission deadline and have since been completed, following the design described in the original notes below.

## Syntax
```
<stmt> ::= char <ident>[ <nat> ];
where nat is the array size [1..255]

<atom> ::= <ident>[ <expr> ]
where expr is any expression of type char
```
Array elements can be read, written, incremented and decremented, and used anywhere a variable can: in arithmetic, comparisons, conditions, `putchar`, and inside other indices.
``` c
char a[6];
a[0] = 53; a[1] = 50; a[2] = 57; a[3] = 49; a[4] = 55; a[5] = 51;
for (char i = 0; i < 5; i = i + 1) {
    char lim = 5 - i;
    for (char j = 0; j < lim; j = j + 1) {
        char p = a[j];
        char q = a[j + 1];
        if (p > q) {
            a[j] = q;
            a[j + 1] = p;
        }
    }
}
```
See `cbt/c2bf/sample_programs/bsort.c` for the full program.

## Memory layout
Each array gets a 3-cell window `[x] [y] [z]` at its base, and every element is padded with 3 blank cells:

`[x] [y] [z] [arr[0]] [pad] [pad] [pad] [arr[1]] [pad] [pad] [pad] [arr[2]] ...`

So `arr[i]` lives at `base + 3 + 4*i`, and an array of size N takes 4N cells. The window cells and padding are always 0 between accesses. The padding in front of each element has the same shape as the window, which lets the window march along the array one element (4 cells) at a time.

## Reaching an element
Before an access, x and y are both set to the index (z holds the value to write, for writes). Starting at x:
``` bf
[-[->>>>+<<<<]>[->>>>+<<<<]>[->>>>+<<<<]>>]
```
Each step decrements x, then moves x, y and z four cells right. When x hits 0 the window sits directly in front of `arr[index]`. y still holds the index so the window can find its way back.

## Read
At the element's window, copy the element into x (using z as a temporary so the element is restored), then march back to the base using y as the counter, carrying x along:
``` bf
>>>[-<<<+>>+>]<[->+<]<
[-<[-<<<<+>>>>]>[-<<<<+>>>>]<<<<]
```
The value ends up in x at the array's base, which has a known address from the variable table. It is then moved into its destination, leaving the window clear.

## Write
Clear the element, move z into it, then march back the same way:
``` bf
>>>[-]<[->+<]<
[-<[-<<<<+>>>>]>[-<<<<+>>>>]<<<<]
```

Both operations always finish at the base's y cell, whatever the index was, so the compiler still knows where the data pointer is.

## Index expressions
Evaluating an index expression uses the same temporary cells (0-9) as the rest of the expression. To avoid clobbering them, array operands are fetched before the surrounding expression is evaluated, into scratch cells 10-17 (two per nesting level, up to 4 levels deep, e.g. `a[b[c[i]]]`). User variables start at cell 18.

## Variable table
The variable table is built from parsed statements rather than tokens (walking nested blocks recursively), so array declarations can be recognised and given 4 cells per element.

## Limitations
- Indices are not bounds checked. An out-of-range index will overwrite whatever comes after the array.
- Each access takes time proportional to the index, since the window has to march to the element and back.
- Array accesses can be nested at most 4 deep.

---

## Original design notes

It's a shame the array section of the C2BF implementation could not be finished within time constraints. By the submission deadline, the tokeniser and parser had been adapted to handle arrays, yet the code for the emitter was too complex to finish within the dying minutes.

This presents a problem unique to brainfuck: the lack of random access memory. As the expression within the square brackets may not be known during compile time, how would we go about moving the pointer to the correct memory location to access the required element?

My first idea was to somehow move the pointer to the right and back, and decrement a temporary cell (x) as I go. Something along the lines of:

Memory layout: [x] [arr[0]] [arr[1]] [arr[2]] [arr[3]] ... where x is the index we want to access in arr
``` bf
><
>><<
>>><<<
>>>><<<<... Until 0 is reached in the temporary cell
```
But I couldn't figure out how to set up the control flow.
It is probably possible to hard-code this using ifs, but it is highly inefficient and would result in thousands of lines of code just from one array access.

My second idea was to march towards the right, decrementing a temporary variable as it goes, padding every array element with a blank cell used for counting:

Memory layout: [x] [arr[0]] [temp1] [arr[1]] [temp2] [arr[2]] [temp3] [arr[3]] ...

`[->>+<<]` is a common idiom for moving the contents of one cell to another, destroying the original in the process. Repeatedly moving x one element along and decrementing it brings it to the right element.

To get the value back out, add more padding: a second counter y that keeps the index, so after reaching the element we can use y to march back to the left with the element's value in tow. We end up with arr[x] in x, which we know the address of at compile time because of the variable table.

For writes, expand the padding to 3 cells, and carry the value to be written in z. This 3-cell version is what was implemented above.

~Lonz
