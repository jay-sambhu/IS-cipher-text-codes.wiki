# FAQ

## Why are some outputs uppercase?
Some algorithms normalize text to uppercase for consistent alphabet operations.

## Why is X inserted in Playfair?
X is used to separate repeated letters in a pair and to pad odd-length inputs.

## Why is Stream Cipher output shown in bytes/hex?
XOR operates on bytes, so raw encrypted output is non-printable and best shown as bytes/hex.

## Why does Rail Fence need rails >= 2?
With one rail, no transposition happens and encryption is ineffective.
