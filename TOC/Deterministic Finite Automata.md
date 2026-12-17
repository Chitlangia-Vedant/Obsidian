# Acceptor
![](<./Untitled Diagram 1.svg>)
$$M=(Q,\Sigma,\delta,q_0,F)$$
- $Q$: Finite set of state.
- $\Sigma$: Input alphabet.
- $\delta$: Transition function. $\delta:Q\times\Sigma\rightarrow Q$
- $q_0$: Initial state in which automata start; $q_0\in Q$.
- $F$: Set of final state or accepting states; $F\subseteq Q$.
  
  # Extension of Transition Function ($\delta^*$ or $\hat{\delta}$)
$$\delta^*:Q\times\Sigma^*\rightarrow Q$$
- $\delta^*(q,\epsilon)=q$
- $\delta^*(q,w a)=\delta(\delta^*(q,w),a)$
- $\delta^*(q,aw)=\delta^*(\delta(q,a),w)$
- $\delta^*(q,w)$ is the unique state 'p such that there is a path in the transition dig. from 'q' to 'p' labeled w.
w=abz
```mermaid
flowchart LR
    q((q)) -->|a| n1(( )) -->|b| n2(( )) -->|z| p((p))
```
# Properties of Transition Function

i) $\delta(q,\epsilon)=q$
ii) $\delta(q,\omega a)=\delta(\delta(q,\omega),a)$
iii) $\delta(q,a\omega)=\delta(\delta(q,a),\omega)$

**NOTE**: A language is a regular set or regular if it is the set accepted by some finite automata.