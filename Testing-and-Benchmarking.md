The Linear Programing solvers can be found in

MDP 1:
with states (0,..,3) and no actions.

    [0] --> [1]--0.5->[2]   [3] 
            |--0.5---------->|
     |<----------------|
                        
DFA 1: with label {l=1,l=0}
     
     [0]-l=1->[[1]]

Connection:  
     
     {0: set([0]), 1: set([1]), 2: set([0]),3: set([0])}

In *test_occupation_lp*, the following tests have been implemented:

test_occupation1 tests MDP1 and DFA1:

| test  | s0 = 0| s0 = 1| s0 = 2 |
|-------|-------|-------|--------|
| rprob | 0.5    | 1    |   0    |


test_occupation2
test_demo
test_demo_scaling
test_basic
test_basic_v2
test_basicv3
test_occupationv3