**Symbol** A symbol is an abstract entity that shall not be defined formally.
E.g. a...z,0...9,A...Z

**Alphabets($\sum$)**: It is defined as a finite set of symbols
E.g. 
- $\sum$={0,1}
- $\sum$={a,b,c....z}

**String**: A string over an alphabet is a finite sequence of symbol from that alphabet, which is usually written next to another and not seperated by commas.
E.g. w=abc,w=10101

**Length of String**: 
- Denote by |w|
- No. of symbols company the string 
- |a| = 1
- |wa| = |w| + 1

**Prefix and Suffix**: 
- Prefix is any no. of leading symbol
- Suffix is any no. of trailing string

E.g. w=abc
- Prefix: $\epsilon$, a, ab, abc
- Suffix: $\epsilon$, c, bc, abc

**Concatenation**: Formed by writing the first followed by the second without any interleaving space 
E.g. X=0111 Y=100 XY=0111100 YX=1000111

**Reverse of String**: 
E.g. $w=a_{1}a_{2}\dots a_{n}$ $w^r=a_{n}a_{n-1}\dots a_{1}$

**Substring**:
E.g. w=abc
Substring=a,b,c,ab,bc,abc

**Power**
If 'w' is a string then $w^n$ stands for the string obtained by repeating w, n- times
E.g. w=abc $w^3$=abcabcabc $w^0=\epsilon$ 

**Star Closure**: Ser of all strings over alphabet $\sum$ including the empty is denoted by $\sum^*$ 
E.g. $\sum=\{a\}$ $\sum^*=\{\epsilon,a,aa,aaa,aaaa\dots\}$  

$\sum^+=\sum^*-\{\epsilon\}$

# Languages
Any set of string over an alphabet $\sum$ is called a language.

- $\phi$ empty set, language with zero members.
	- $\phi = \{\}$
- $\{\epsilon\}$ set containing empty string, language with one string

Complement: $L'=\sum^*-L$
Reverse: $L^R=\{w^R:w \in L \}$
Concatenation: $L_{1}L_{2}=\{xy:x \in L_{1},y\in L_{2}\}$
Star closure: $L^*=L^0 \cup L^1 \cup L^2\dots$
Positive closure: $L^*=L^1 \cup L^2\dots$

