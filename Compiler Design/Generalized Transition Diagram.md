- Transition diagrams are generalized DFA with the following differences:
	- Edge may be labelled by a symbol, a set of symbols, or a regular definition.
	- Some accepting states may be indicated as **retracting states**, indicating that the lexeme does not include the symbol that brought us to the accepting state.
	- Each accepting state has an action attached to it, which is executed when that state is reached.
	- Typically, such an action returns a token and its attribute value.

## Transition Diagram for Identifiers & Reserved Word
```text
letter = [a-z A-Z]
digit = [0-9]
identifier = letter(letter | digit)*
```

```mermaid
flowchart LR
    start(( )) --> q0((0))
    q0 -->|letters| q1((1))
    q1 -->|letter/digit| q1
    q1 -->|other| q2((("2*")))
    q2 --> f["Return (get_token_code(), name)"]
```
`*` indicates retraction state.

`get_token_code()` searches a table to check if name is a reserved word and if so, returns its integer code. Otherwise, it returns the integer code of IDENTIFIER token, with name containing the string of characters forming the token.

```
TOKEN get_token() {
    TOKEN mytoken;
    char c;

    while (1) {
        switch (state) {
            case 0:
                c = nextchar();

                if (letter(c))
                    state = 1;
                else
                    state = failure();

                break;

            case 1:
                c = nextchar();

                if (letter(c) || digit(c))
                    state = 1;
                else
                    state = 2;

                break;

            case 2:
                retract(1);
                mytoken.token = search_token();

                if (mytoken.token == IDENTIFIER)
                    mytoken.value = get_id_string();

                return(mytoken);
        }
    }
}
```

# Lexical Analyzer Implementation from Transition Diagram

- Different transition diagrams must be combined appropriately to yield an LA.
	- Combining TDs is not trivial.
	- It is possible to try different TDs one after another.
	- However, this does not use the "longest match" characteristic.
	- To find the longest match, all TDs must be tried and the longest match must be used.
- Using LEX to generate a lexical analyzer makes it easy for the compiler writer.