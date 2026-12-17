$$M=(Q,\Sigma,\delta,q_0,F)$$
- $Q$: finite set of state.
- $\Sigma$: input alphabet.
- $\delta$: Transition function.
$$\delta:Q\times\Sigma\rightarrow 2^Q$$- $q_0$: Initial state; $q_0\in Q$.
- $F$: Set of final state; $F\subseteq Q$.
$$\delta(q,a)=P$$
P is the set of all states $p$ such that there is a transition on $a$ from $q$ to $p$.

**NOTE**
i) 0, 1 or more transition for each input symbol out of each state.
ii) Any set accepted by an NFA can also be accepted by a DFA.
iii) DFA is a special case of the NFA in which for each state there is a unique transition on each symbol.
