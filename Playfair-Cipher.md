# Playfair Cipher

![Type](https://img.shields.io/badge/Type-Digraph%20Substitution-blue)
![Matrix](https://img.shields.io/badge/Matrix-5x5-purple)

## Overview

Playfair encrypts text as letter pairs using a key-based 5x5 matrix.

## Run

```bash
python3 PlayfairCipher.py
```

## Core Rules

| Rule | Behavior |
|---|---|
| I/J merge | `J` is treated as `I` |
| Repeated pair letters | Insert `X` between duplicates |
| Odd text length | Pad with `X` |

## Features

- Key matrix generation
- Pair-by-pair transformation output
- Encryption and decryption tables

## Follow on YouTube

🎥 [DeveloperXgmaer](https://www.youtube.com/@developerXgmaer)
