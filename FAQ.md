# FAQ

## Why are some outputs uppercase?
Some algorithms normalize input to uppercase for consistent alphabet indexing.

## Why does Playfair insert `X`?
`X` handles repeated letters in a pair and pads odd-length text.

## Why does Stream Cipher show bytes/hex output?
XOR works on bytes, and encrypted bytes may be non-printable as plain text.

## Why must Rail Fence rails be at least 2?
With one rail, zig-zag transposition does not occur, so encryption effect is lost.

## Is this wiki enough for exam prep?
Yes for conceptual understanding and demos, but also practice manual steps for each algorithm.
