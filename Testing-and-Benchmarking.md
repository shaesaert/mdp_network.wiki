
The Linear Programing solvers can be found in

## Small problem used for testing
MDP 1:
with states (0,..,3) and no actions.

    [0] --> [1]--0.5->[2]   [3] 
            |--0.5---------->|
     |<----------------|
                        
DFA 1: with label {l=1,l=0}
     
     [0]-l=1->[[1]]


In *test_occupation_lp*, the following tests have been implemented:

*MDP1_and_DFA1_target1* tests MDP1 and DFA1 with target = 1 :

Connection:  
     
     {0: set([0]), 1: set([1]), 2: set([0]),3: set([0])}


| test  | s0 = 0| s0 = 1| s0 = 2 |
|-------|-------|-------|--------|
| rprob | 0.5    | 1    |   0    |

Tests solve_exact, solve_robust, solver_lp_new, solve_ltl


*MDP1_and_DFA1_target1_nondet* tests MDP 1 and DFA 1 
Connection:  
     
     {0: set([0]), 1: set([0,1]), 2: set([0]),3: set([0])}

| test  | s0 = 0| s0 = 1| s0 = 2 |
|-------|-------|-------|--------|
| rprob | 0     | 1    |   0    |


*test_MDP1* tests the implementation of solve_pure_occ 

## Big problem used for testing / benchmarking
The MDP Robot model:


     10|----------------|
       |                |
       |                |
       |       robot    |
       |                |
    -10|----------------|10
      -10


test_demo Robot model
  test gridding of size 1.6 * [[0.69294], [0.721]]
  for different values of delta

test_demo_scaling:
  tests solve_ltl
  test gridding of size [1.8,1.7,1.6,1.5,1.4] x grid size [[0.69294], [0.721]]


test_basic
