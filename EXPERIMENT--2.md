# EXPERIMENT -2-

PURPOSE: obtain a neural network that is the union of 12 separate neural networks, one for each of 12 different tic-tac-toe games; study the effect of using this network on a different 13th tic-tac-toe game

TOOLS: asc, ttt.c

### SETUP -1-
         1. create 12 different tic-tac-toe games, each having a random set of inputs by the user
         2. run each game on asc
         3. obtain the excited-bits and error rate data for each run
         4. run each game on asc using that games training set
         5. obtain the excited-bits and error rate data for each run
         (these are benchmarks to use for comparison)

### DATA -1-
         ./asc --sample=br:400669 game_1
          - excited bits: 1524
          - error rate: 96.794%
         ./asc --sample=br:400669 game_1.* game_1
          - excited bits: 1524
          - error rate: 57.916%

        ./asc --sample=br:400669 game_2
         - excited bits: 1680
         - error rate: 100.000%
        ./asc --sample=br:400669 game_2.* game_2
         - excited bits: 1680
         - error rate: 57.000%

        ./asc --sample=br:400669 game_3
         - excited bits: 1778
         - error rate: 98.400%
        ./asc --sample=br:400669 game_3.* game_3
         - excited bits: 1778
         - error rate: 65.000%

        ./asc --sample=br:400669 game_4
         - excited bits: 1628
         - error rate: 99.000%
        ./asc --sample=br:400669 game_4.* game_4
         - excited bits: 1628
         - error rate: 62.000%

        ./asc --sample=br:400669 game_5
         - excited bits: 1657
         - error rate: 100.000%
        ./asc --sample=br:400669 game_5.* game_5
         - excited bits: 1657
         - error rate: 58.317%

        ./asc --sample=br:400669 game_6
         - excited bits: 1689
         - error rate: 99.799%
        ./asc --sample=br:400669 game_6.* game_6
         - excited bits: 1689
         - error rate: 46.586%

        ./asc --sample=br:400669 game_7
         - excited bits: 1541
         - error rate: 98.594%
        ./asc --sample=br:400669 game_7.* game_7
         - excited bits: 1541
         - error rate: 58.434%

        ./asc --sample=br:400669 game_8
         - excited bits: 1651
         - error rate: 95.382%
        ./asc --sample=br:400669 game_8.* game_8
         - excited bits: 1651
         - error rate: 46.586%

        ./asc --sample=br:400669 game_9
         - excited bits: 1793
         - error rate: 99.598%
        ./asc --sample=br:400669 game_9.* game_9
         - excited bits: 1793
         - error rate: 59.839%

        ./asc --sample=br:400669 game_10
         - excited bits: 1954
         - error rate: 99.200%
        ./asc --sample=br:400669 game_10.* game_10
         - excited bits: 1954
         - error rate: 58.600%

        ./asc --sample=br:400669 game_11
         - excited bits: 1786
         - error rate: 96.600%
        ./asc --sample=br:400669 game_11.* game_11
         - excited bits: 1786
         - error rate: 61.000%

        ./asc --sample=br:400669 game_12
         - excited bits: 1663
         - error rate: 99.598%
        ./asc --sample=br:400669 game_12.* game_12
         - excited bits: 1663
         - error rate: 43.976%

### SETUP -2-
        1. run tic-tac-toe game_1 on asc
        2. obtain excited-bit map and neural network from game_1 (e_1 and nn_1)
        3. save excited-bit map e_1 as e_union; save neural network nn_1 as nn_union
        4. run tic-tac-toe game_2 on asc using e_union and nn_union
        5. obtain excited-bit map and neural network for game_2 (e_2 represents the union of excited bit maps from game_1 and game_2 separately; nn_2 represents the union of neural network infrastructures from game_1 and game_2 separately)
        6. save excited-bit map e_2 as e_union; save neural network nn_2 as nn_union
        7. repeat steps 4-6 for remaining 10 games
        8. obtain e_union (union of excited-bit maps of all games) and nn_union (union of neural network infrastructures of all games)

### DATA -2-
         ./asc --sample=br:400669 game_1
          - excited bits: 1524
          - error rate: 98.196%

        ./asc --sample=br:400669 e_union nn_union game_2
         - excited bits: 1780
         - error rate: 86.400%

        ./asc --sample=br:400669 e_union nn_union game_3
         - excited bits: 1968
         - error rate: 75.000%

        ./asc --sample=br:400669 e_union nn_union game_4
         - excited bits: 2002
         - error rate: 73.000%

        ./asc --sample=br:400669 e_union nn_union game_5
         - excited bits: 2004
         - error rate: 77.555%

        ./asc --sample=br:400669 e_union nn_union game_6
         - excited bits: 2037
         - error rate: 68.072%

        ./asc --sample=br:400669 e_union nn_union game_7
         - excited bits: 2037
         - error rate: 61.446%

        ./asc --sample=br:400669 e_union nn_union game_8
         - excited bits: 2037
         - error rate: 44.980%

        ./asc --sample=br:400669 e_union nn_union game_9
         - excited bits: 2037
         - error rate: 59.438%

        ./asc --sample=br:400669 e_union nn_union game_10
         - excited bits: 2171
         - error rate: 87.800%

        ./asc --sample=br:400669 e_union nn_union game_11
         - excited bits: 2174
         - error rate: 74.000%

        ./asc --sample=br:400669 e_union nn_union game_12
         - excited bits: 2178
         - error rate: 64.859%

         ----> e_union: excited-bit map with 2178 excited bits in total; these bits are the union of all bits excited by games 1-12
         ----> nn_union: neural network with infrastructure supporting all 2178 excited bits 

### SETUP -3-
         1. run game_1 on asc using e_union and nn_union
         2. obtain excited-bit map from game_1 (e_1): 
            - e_1 must be identical to e_union since the excited bits from game_1 are a subset of all excited bits of the 12 games
         3. obtain neural network from game_1 (nn_1):
            - the infrastructure of nn_1 must be identical to that of nn_union because the excited bits from game_1 are a subset of all excited bits of 12 games
            - after this round of online training, nn_1 has modified the weights corresponding to the excited-bits of game_1
            - save nn_1 as nn_union; nn_union is now trained on game_1
         4. repeat steps 1-3 for remaining 11 games
         5. obtain nn_union (union of neural networks trained on games 1-12)

### DATA -3-
         ./asc --sample=br:400669 e_union nn_union game_1
          - excited bits: 2178
          - error rate: 59.118%

        ./asc --sample=br:400669 e_union nn_union game_2
         - excited bits: 2178
         - error rate: 58.400%

        ./asc --sample=br:400669 e_union nn_union game_3
         - excited bits: 2178
         - error rate: 60.400%

        ./asc --sample=br:400669 e_union nn_union game_4
         - excited bits: 2178
         - error rate: 60.000%

        ./asc --sample=br:400669 e_union nn_union game_5
         - excited bits: 2178
         - error rate: 55.511%

        ./asc --sample=br:400669 e_union nn_union game_6
         - excited bits: 2178
         - error rate: 47.992%

        ./asc --sample=br:400669 e_union nn_union game_7
         - excited bits: 2178
         - error rate: 60.241%

        ./asc --sample=br:400669 e_union nn_union game_8
         - excited bits: 2178
         - error rate: 45.582%

        ./asc --sample=br:400669 e_union nn_union game_9
         - excited bits: 2178
         - error rate: 59.639%

        ./asc --sample=br:400669 e_union nn_union game_10
         - excited bits: 2178
         - error rate: 55.800%

        ./asc --sample=br:400669 e_union nn_union game_11
         - excited bits: 2178
         - error rate: 58.600%

        ./asc --sample=br:400669 e_union nn_union game_12
         - excited bits: 2178
         - error rate: 41.968%

         ----> nn_union: neural network trained on all 12 games

### SETUP -4-
         1. create tic-tac-toe game_13 having a random set of inputs by the user
         2. run game_13 on asc using e_union and nn_union 
         3. record results

### RESULTS -4-
         ./asc --sample=br:400669 e_union nn_union game_13
          - excited bits: 2178
          - error rate: 60.078%

          ----> nn_union was able to correctly predict the state of game_13 at several instances by using the training it has on games 1-12
         