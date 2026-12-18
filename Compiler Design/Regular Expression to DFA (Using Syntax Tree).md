**Example:** $(a|b)^*abb\#$
# Construct Syntax Tree

1. Leaves node corresponds to operands `{a,b}`.
2. Interior node corresponds to operators `{|, *, .}`.
3. Operands constitute string.
![](<./Untitled Diagram.svg>)
4. Number all the leaf nodes (except $\epsilon$)

# Functions

1. **nullable(n):** True if n represents ε.
2. **firstpos(n):** Set of positions that corresponds to first symbol of string in n's subtree.
3. **lastpos(n):** Set of positions that corresponds to the last symbol of string in n's subtree.
4. **followpos(n):** Set of next possible positions from n for valid string.

## nullable(n)
![](<./Untitled Diagram 1.svg>)
All leaf node are False, except $\epsilon$

### OR node 
![](<./Untitled Diagram 2.svg>)

| a   | b   | \|  |
| --- | --- | --- |
| T   | T   | T   |
| T   | F   | T   |
| F   | T   | T   |
| F   | F   | F   |
### Concatination Node
![](<./Untitled Diagram 2 1.svg>)

| a   | b   | \|  |
| --- | --- | --- |
| T   | T   | T   |
| T   | F   | F   |
| F   | T   | F   |
| F   | F   | F   |
## firstpos(n)
Represented by: { }

| Node n               | firstpos(n)                                                        |
| :------------------- | :----------------------------------------------------------------- |
| leaf labeled ε       | { }                                                                |
| leaf with position i | {i}                                                                |
| or-node n = c1 \| c2 | firstpos(c1) ∪ firstpos(c2)                                        |
| cat-node n = c1c2    | if (nullable(c1)) firstpos(c1) ∪ firstpos(c2)<br>else firstpos(c1) |
| star-node n = c*     | firstpos(c)                                                        |
## lastpos()
Represented by: \[ ]

| Node n               | lastpos(n)                                                      |
| :------------------- | :-------------------------------------------------------------- |
| leaf labeled ε       | { }                                                             |
| leaf with position i | {i}                                                             |
| or-node n = c1 \| c2 | lastpos(c1) ∪ lastpos(c2)                                       |
| cat-node n = c1c2    | if (nullable(c2)) lastpos(c1) ∪ lastpos(c2)<br>else lastpos(c2) |
| star-node n = c*     | lastpos(c)                                                      |
![](<./Untitled Diagram 1 1.svg>)

## followpos(n)
If n is a cat node with child nodes c1 & c2, then for each pos in lastpos(c1), all positions in firstpos(c2) follow.

| N | followpos() |
|---|---|
| 1 | {3} |
| 2 | {3} |
| 3 | {4} |
| 4 | {5} |
| 5 | {6} |
| 6 | {} |

If n is a star node, then for each position in lastpos(n), all positions in firstpos(n) follow.

| N | followpos() |
|---|---|
| 1 | {1, 2, 3} |
| 2 | {1, 2, 3} |
| 3 | {1, 2, 3} |
| 4 | {1} |
| 5 | {6} |
| 6 | {} |
# DFA

## Start with Root Node

firstpos(root) = {1,2,3}

```mermaid
flowchart LR
S(( )) --> A((123))
```
## Check the corresponding symbol of firstpos(root) and their followpos()

| Number      | 1       | 2       | 3   |
| ----------- | ------- | ------- | --- |
| Symbol      | a       | b       | a   |
| followpos() | {1,2,3} | {1,2,3} | {4} |
### For symbol 'a' : {1,2,3,4}
### For symbol 'b' : {1,2,3}

```mermaid
flowchart LR
S(( )) --> A((123))
A -->|a| B((1234))
A -->|b| A
```
## Repeat for each node

```mermaid
flowchart LR
S(( )) --> A((123))

A -->|a| B((1234))
A -->|b| A

B -->|a| B
B -->|b| C((12345))

C -->|a| B
C -->|b| D(((1236)))

D -->|a| B
D -->|b| A
```
# Algorithm

```text
create unmarked state
    firstpos(root)

while there exists unmarked state S {
    mark S

    for each input symbol a {
        U = ∪ followpos(p)
            where p is in S labelled a

        transition[S, a] = U

        if U does not exist
            unmark U
    }
}