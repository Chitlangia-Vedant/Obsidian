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