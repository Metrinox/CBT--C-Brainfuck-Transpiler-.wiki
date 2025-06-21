It's a shame the array section of the C2BF implementation could not be finished within time constraints. By the submission deadline, the tokeniser and parser had been adapted to handle arrays, yet the code for the emitter was too complex to finish within the dying minutes. Implementations for the tokenizer and parser are left in the code or commented out if it interferes with the main program.

Had there been enough time, it would have been implemented somewhere along the lines of this:
```
<stmt> ::= char <atom>[ <atom> ];
where the first atom has to be an identifier and the second one a natural number [0..255]

<atom> ::= <atom>[ <expr> ]
where atom is an identifier and expr is any expression of type char
```
This presents a problem unique to brainfuck: the lack of random access memory. As the expression within the square brackets may not be known during compile time, how would we go about moving the pointer to the correct memory location to access the required element?

My first idea was to somehow move the pointer to the right and back, and decrement a temporary cell (x) as I go. Something along the lines of:

Memory layout: [x] [arr[0]] [arr[1]] [arr[2]] [arr[3]] ... where x is the index we want to access in arr
[shorthand: x means goto(x), x = y means set M[x] to M[y]]
``` bf
><
>><<
>>><<<
>>>><<<<... Until 0 is reached in the temporary cell
```
But I couldn't figure out how to set up the control flow.
It is probably possible to hard-code this using ifs, but it is highly inefficient and would result in thousands of lines of code just from one array access.

My second idea was to march towards the right, decrementing a temporary variable as it goes. But how would we get space to decrement the variable? Here's what I came up with at about 2 pm on submission day:

Memory layout: [x] [arr[0]] [temp1] [arr[1]] [temp2] [arr[2]] [temp3] [arr[3]] ...
That would be padding every array element with one blank cell used for counting
The code would run like this:
x[[->>+<<]>>-]>

[->>+<<] is a common idiom for moving the contents of one cell to another, destroying the original in the process. 
Let's say we want to get to arr[0]: the trivial case. x is set to 0, the code in the square brackets doesn't run, we shift right once, done. We're at arr[0].
A slightly more complicated case, arr[2]: x is 2. Entering the outer loop, we move x to temp1 and decrement. (temp1 = 1) != 0. Then we move temp1 to temp2 and decrement. temp2 = 0. Then we can break out of the loop and shift right once. There, we're at arr[2].

That's all and good, but how do we actually extract the value out of the array?

The solution is to add more padding! 

Memory layout: [x] [y] [arr[0]] [temp1a] [temp1b] [arr[1]] [temp2a] [temp2b] [arr[2]]...

x[[->>>+<<<]>[->>>+<<<]<-]>>[-<<+>>]<[[-<<<+>>>]<[-<<<+>>>]<<-]<

This time, both x and y start as the index. The key point here is that only x is decremented, while y stays the same until we reach our element.
Once x reaches the element (left loop), arr[x] is copied into tempxa, and we use y to march back to the left. We end up with arr[x] in x, which we know the address of at compile time because of the variable table.

Array read complete!

How about array write?
That would involve expanding the padding to 3 cells.

Memory layout: [x] [y] [z] [arr[0]] [temp1a] [temp1b] [temp1c] [arr[1]] [temp2a] [temp2b] [temp2c] [arr[2]]...

Similar to the code above, but also move the value to be written in z.


Piecing everything together:
The declaration would be implemented as follows:
1. Refactor the variable table code to read parsed statements instead of tokens, such that arrays can be recognized (recursive algorithm)
2. add 3 blank spaces between each array element, make the variable table point to the actual elements

Array access:
1. Calculate the expression within the square brackets and save it in M[INDEX_TEMP]
2a. Array read. Evaluate the expression on RHS with array element and save to LHS via M[RESULT_INDEX]
2b. Array write. Evaluate the expression on RHS and save to array position via M[RESULT_INDEX]
3. Clear control indices.

~Lonz
