```mermaid
flowchart LR
    SP[/Source Program/] --> LA[Lexical Analyzer]
    LA -->|Token| P[Parser]
    P -->|Get Next Token| LA
```
# Token, Pattern & Lexemes

**Example:** `float abs_zero_kelvin = -2`

## Token (also called token):
- A string of characters which logically belong together.
- Tokens are treated as terminal symbols of the grammar specifying the source language.
- `float`, identifier, equals, minus, intnum, semicolon.

## Pattern:
- The set of strings by which the same token is produced.
- The pattern is said to match each string in the set.
- `float`, `l(l+d+_)*`, `=`, `-`, `d+`.

Where:
- `l`: alphabet (a-z)
- `d`: 0-9

## Lexeme:
- The sequence of characters matched by a pattern to form the corresponding token.
- `"float"`, `"abs_zero_kelvin"`, `"="`, `"-"`, `"223"`, `";"`.

# Attributes for Token
1. **Integer representing the token:**
	- A unique integer representing token is passed by LA to parser.
2. **Identifier:**
	- The lexeme of the token, or a pointer into the symbol table where lexeme is stored.
3. **intnum:**
	- The value of integer.
4. **string:**
	- The string itself.
# Difficulties
1. Certain lang do not have any reserved words.
	- e.g. `while`, `do`, `else`, `if` etc. are reserved in C but not in PL/1.
2. In FORTRAN, some keywords are context-dependent.

Example:
```fortran
   DO 10 l = 10.86, [DO 1 l: Identifier]
```

```fortran
   DO 10 l = 10, 86, [DO: Keyword]
```

Blanks are not significant in FORTRAN & can appear in middle of identifiers, but not in C.

3. LA cannot catch any significant error except for simple errors such as illegal symbol etc.
	- In such cases, LA skips characters in the input until a well-formed token is found.

