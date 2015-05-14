# EXPERIMENT-1-

PURPOSE: illustrate the importance of the excited-bit map; the excited-bits map tells the network where to look for the bits/data that it will learn from

TOOLS: asc, ttt.c

### SETUP -1-
       1. run tic-tac-toe game_1 and game_2 on asc
       2. obtain excited-bit maps and neural networks for game_1 and game_2 (e_1, e_2 and nn_1, nn_2 respectively)
       3. run game_1 on asc using e_1 and nn_1; record excited-bit count and error rate
       4. run game_2 on asc using e_2 and nn_2; record excited-bit count and error rate   
       (these are benchmarks to use for comparison)

### RESULTS -1-
       ./asc --sample=br:400669 game_1  --> e_1, nn_1
       ./asc --sample=br:400669 game_2  --> e_2, nn_2

       ./asc --sample=br:600669 e_1 nn_1 game_1
       - excited bits: 1632
       - error rate: 45.691%

       ./asc --sample=br:400669 e_2 nn_2 game_2
       - excited bits: 1798
       - error rate: 60.200%


***

### SETUP -2-
       1. run tic-tac-toe game_1 on asc
       2. obtain excited-bit map for game_1 (e_1)
       3. run tic-tac-toe game_2 on asc using e_1; record excited-bit count and error rate
       4. obtain union of excited-bit maps e_1 and e_2; call this e_union
       5. run game_1 on asc using e_union; record excited-bit count and error rate
       6. run game_2 on asc using e_union; record excited-bit count and error rate

### RESULTS -2-
       ./asc --sample=br:400669 game_1  --> e_1
       ./asc --sample=br:400669 e_1 game_2  --> e_union
       - excited bits: 1808
       - error rate: 76.200%
_The excited-bit map from game_1 tells the neural network of game_2 where to look for excited bits. Since game_1 and game_2 run on the same code, the only difference being the different moves played in the games, their excited-bit maps share many common regions. The extra bits that are excited in game_2 and not in game_1 are added to the excited_bit map from game_1, creating an excited-bit map that is the union of the excited-bit maps from game_1 and game_2. This establishes the input for the neural network of game_2 faster than establishing it by running game_2 with no knowledge of what regions of the state vector to look at. Consequently, we see a 76.200% error rate (versus an error rate above 90% when running game_2 without e_1)._

       ./asc --sample=br:600669 e_union game_1
       - excited bits: 1808
       - error rate: 61.942%

       ./asc --sample=br:400669 e_union game_2
       - excited bits: 1808
       - error rate: 77.200%
_The union excited-bit map tells the neural networks of game_1 and game_2 where to look for excited bits. Although trained neural networks are not provided, the fact that the neural network infrastructure is established from the start allows more time for the networks to modify their weights while running the games online. Consequently, we see 61.942% and 77.200% error rates (versus error rates above 90% when running game_1 and game_2 without previous knowledge of where the excited-bits are)._

***


### SETUP -3-
       1. run tic-tac-toe game_1 on asc
       2. obtain excited-bit map and neural networks for game_1 (e_1 and nn_1)
       3. run tic-tac-toe game_2 on asc using e_1 and nn_1; record excited-bit count and error rate
       4. obtain union of excited-bit maps e_1 and e_2; call this e_union; obtain union of neural nets nn_1 and nn_2; call this nn_union
       5. run game_1 on asc using e_union and nn_union; record excited-bit count and error rate
       6. run game_2 on asc using e_union and nn_union; record excited-bit count and error rate

### RESULTS -3-
       ./asc --sample=br:400669 game_1  --> e_1, nn_1
       ./asc --sample=br:400669 e_1 nn_1 game_2  --> e_union, nn_union
       - excited bits: 1808
       - error rate: 71.800%
_The excited-bit map from game_1 tells the neural network of game_2 where to look for excited bits. Because game_2 has more excited bits than game_1 does, the neural network nn_1 is immediately thrown out; we do not benefit from whatever modifications its weights had. However, as stated above, the union excited-bit map helps establish the neural network for game_2 quickly. This network has as input the excited-bits of both games; hence, we call it nn_union, although after this run is over, only the weights corresponding to excited bits from game_2 are modified (the weights corresponding to excited-bits from game one are nothing but random initializations, because n_1 was thrown out upon starting the run). We see a 71.800% error rate (versus an error rate above 90% when running game_2 without e_1)._

       ./asc --sample=br:600669 e_union nn_union game_1
       - excited bits: 1808
       - error rate: 43.487%
_Although the neural network provided has random weights for the excited bits of game_1 that game_2 doesn't touch, the weights for all of the other shared excited bits have been modified by online training. This helps increase prediction accuracy, hence the relatively low error rate._

       ./asc --sample=br:400669 e_union nn_union game_2
       - excited bits: 1808
       - error rate: 55.600%
_The neural network provided has modified weights for the excited bits of game_2 that game_2. This case is identical to the case when running game_2 using e_2 and nn_2; the excited-bit map is known and the neural network is known with its weights modified by training._


***


**Knowledge of the regions of the excited bit vector that need to be examined speeds up the establishment of a relevant neural network. This enhances the prediction process.**




