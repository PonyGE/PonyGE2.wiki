# Search Loop and Step

The `algorithm.search_loop.search_loop()` function in PonyGE2 controls the overall duration of the search process. The search loop controls the initialisation of the initial population, along with the main generations loop. In canonical GE, the search process loops over the total number of specified generations.

*__NOTE__ that in PonyGE2 the total number of generations refers to the number of generations over which the search process loops (i.e. over which evolution occurs), __NOT__ including initialisation. Thus, specifying 50 generations will mean an initial population will be generated and evaluated, and then the evolutionary process will loop for 50 generations. Since the initialised generation will be Generation 0, the total number of individuals evaluated across an entire evolutionary run will by __population x (generations + 1)__.*

At each generation in the main search loop, the `step` function is called, which by default is  `algorithm.step.step()`. The `step` function executes one full iteration of the evolutionary process, typically:

1. Selection
2. Variation
  - Crossover
  - Mutation
3. Evaluation
4. Replacement

The default search loop and step functions are stored in `algorithm.search_loop` and `algorithm.step`. Alternatives suitable for hill-climbing approaches are stored in `algorithm.hill_climbing`. While PonyGE2 is currently set up to only use the main search loop and step functions (save for special cases such as re-loading an evolutionary run from state), it is possible for users to write their own search loop or step functions. It is possible to specify the desired search loop or step function directly through the parameters dictionary. The desired search loop can be specified with the argument:

    --search_loop [SEARCH_LOOP]

or by setting the parameter `SEARCH_LOOP` to `[SEARCH_LOOP]` in either a parameters file or in the params dictionary, where `[SEARCH_LOOP]` is the name of the desired search loop function. For example, a late-acceptance hill-climbing approach (see below) can be chosen by saying:

    --search_loop algorithm.hill_climbing.LAHC_loop

The desired search loop step function can be specified with the argument:

    --step [STEP]

or by or by setting the parameter `STEP` to `[STEP]` in either a parameters file or in the params dictionary, where `[STEP]` is the name of the desired step function contained in the `algorithm/step.py` file.

# Population Options

There are a number of parameters within PonyGE2 for controlling overall populations.

## Population Size

The population size controls the total number of individuals to be generated at each generation. The default value is 500. This value can be changed with the argument:

    --population_size [INT]

or by setting the parameter `POPULATION_SIZE` to `[INT]` in either a parameters file or in the params dictionary, where `[INT]` is an integer which specifies the population size.

Higher population sizes can improve performance on difficult problems, but require more computational effort and may lead to premature convergence.

## Generations

The number of generations the evolutionary algorithm will run for. The default value is 50. This value can be changed with the argument:

    --generations [INT]

or by setting the parameter `GENERATIONS` to `[INT]` in either a parameters file or in the params dictionary, where `[INT]` is an integer which specifies the number of generations.

Higher numbers of generations can improve performance, but will lead to longer run-times.

## Hill-climbing

A simple hill-climbing approach, and two modern variants, are provided in `algorithm.hill_climbing`. In simple HC, there is a single current individual (no population), and a mutation operator creates a candidate individual. If better, the move is "accepted" -- the candidate replaces the current individual. In late-acceptance hill-climbing, due to [Bykov](http://www.cs.nott.ac.uk/~yxb/LAHC/LAHC-TR.pdf), and step-counting hill-climbing, due to [Bykov](http://link.springer.com/article/10.1007/s10951-016-0469-x), the acceptance decision depends on whether the candidate is better than one considered some time previously, dependent on a "history length" parameter. This can allow search to escape local optima. The following arguments will select one of these methods:

    --search_loop algorithm.hill_climbing.LAHC_loop

    --search_loop algorithm.hill_climbing.SCHC_loop

The "history length" parameter is set as follows:

    --hill_climbing_history 1000

Both LAHC and SCHC reduce to simple hill-climbing with a history length of 1, so for simple hill-climbing behaviour, use:

    --search_loop algorithm.hill_climbing.LAHC_loop
    --hill_climbing_history 1
