# EXPERIMENT -2-

PURPOSE: study the effect of using a single neural network, it being the union of 12 separate neural networks, on 12 tic-tac-toe games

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