We currently have several different solvers for computing occupation metrics and LP type of problems,
this includes



1. solve_delta
Solve reachability with delta error in transition probabilities
Implemented with sparse tensor dots that take quite a bit of time. 
**TODO** target q needs to be the last one
Works with Gurobi and MOSEK


3. solve_robust
Solve reachability with delta and epsilon error in the transition probabilities and in the outputs. 
Implemented with sparse tensor dots that can take quite a bit of time. 
Epsilon error is implicitly defined via the non-determine in the labels of the stochastic systems. This nondeterminism is dealt with .....?
**TODO** target q needs to be the last one

Works with Gurobi and MOSEK



5. solve_ltl:
Works only with Gurobi
Solves reachability over MDPS with DFAs that have a delta error. 




1. solve_exact - obsolete, can be replaced by solve delta
   author: Petter Nilsson, 

4. solve_pure_occ
This solver only solves pure reachability problems. It does not solve reachability over the cross product of a MDP and a DFA
