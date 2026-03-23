# Playfair Cipher

<p align="center">
	<img src="https://capsule-render.vercel.app/api?type=waving&color=7c3aed&height=140&section=header&text=Playfair%20Cipher&fontSize=34&fontColor=ffffff" alt="Playfair Cipher Banner" />
</p>

<p align="center">
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/table-cells.svg" alt="Matrix Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/key.svg" alt="Key Icon" />
	&nbsp;
	<img width="26" src="https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@6.5.2/svgs/solid/object-group.svg" alt="Pair Icon" />
</p>

<p align="center"><sub>Icon style from Font Awesome (<b>React Icons fa set compatible</b>)</sub></p>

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
