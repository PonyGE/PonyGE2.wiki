# Fitness Functions

Evaluation of individuals in PonyGE2 is carried out by the specified fitness function. All fitness functions are located in `src/fitness`. Fitness functions in PonyGE2 must be a class instance contained in its own separate file.

*__NOTE__ that fitness function classes in PonyGE2 must have the same name as their containing file. For example, a fitness function class titled "my_ff" __must__ be contained in a file called "my_ff.py". Doing otherwise will produce an error.*

## The Base Fitness Function Class

All fitness functions in PonyGE2 inherit from a main base fitness function class, contained in `fitness.base_ff_classes.base_ff`. Using object inheritance allows for various checks and balances to be implemented in the base class, which makes writing new fitness functions a more streamlined and easier process.

*__NOTE__ that while all example fitness functions in PonyGE2 inherit from the* `fitness.base_ff_classes.base_ff` *fitness function class, it is not strictly necessary that any new fitness functions do so. However, it is strongly recommended that new fitness functions follow this convention.*

Inheriting from the `fitness.base_ff_classes.base_ff` fitness function class has a number of benefits:
 
1. The base fitness function class defines the [[default fitness|Evaluation#default-fitness]] correctly as `NaN`. Any fitness function that inherits from the base class automatically inherits the correct default fitness value, and as such does not have to implement the default fitness.
2. The base fitness function class defines the [[fitness maximisation/minimisation|Evaluation#fitness-maximisation-minimisation]] attribute as `False`. Any fitness function that inherits from the base class is automatically set up to minimise fitness values, and as such does not have to implement/define the `maximise` attribute if this is the aim of the new fitness function.

The base fitness function class defines the framework for any new fitness function which seeks to inherit from the base class. There are three methods defined in the base class:
 
1. `__init__(self)`

    The `__init__()` method contains all code to be executed during the initialisation of the fitness function. This typically includes the definition of class attributes or instance variables such as [[default fitness|Evaluation#default-fitness]] or [[fitness maximisation/minimisation|Evaluation#fitness-maximisation-minimisation]].
2. `__call__(self, ind, **kwargs)`
    
    The `__call__()` method of a fitness function class is called when an individual is evaluated. Fitness functions in PonyGE2 are called automatically from `representation.individual.Individual.evaluate`. In the base fitness function class, the `__call__()` method contains a number of exception handling clauses designed to catch a number of pre-determined errors (see the [[default fitness|Evaluation#default-fitness]] section for more information). The `__call__()` method of the base fitness function class directly calls the `evaluate()` method of the class.
3. `evaluate(self, ind, **kwargs)`

    The `evaluate()` method of a fitness function contains the code that is used to directly evaluate the phenotype string of an individual.

### Inheritance from the Base Class

Through the magic of object inheritance, any new fitness function which inherits from the base fitness function class only needs to define *__two__* of the above three methods:
 
1. A new `__init__(self)` method. As with the base class, this method can be used to define class attributes or instance variables, and can also be used to execute potentially computationally expensive code such as the importing/reading of [[dataset|Evaluation#datasets]] files.

    *__NOTE__ that any new fitness function which inherits from the base fitness function class __must__ initialise the* `super()` *class (i.e. the* `fitness.base_ff_classes.base_ff` *from whence inheritance comes) in the* `__init__()` *of the new fitness function with the following line of code:*
    
        super().__init__()
        
    *See all PonyGE2 fitness functions for examples of this.*

2. A new `evaluate(self, ind, **kwargs)` method. A skeleton `evaluate()` method has been made available in the base fitness function class, for the sole explicit function of being over-written by any class which inherits from the base class. Defining a new `evaluate()` method in a new fitness function will over-write the existing `evaluate()` method in the base class, but will still retain the `__call__()` method of the base class. Thus, when the call to evaluate an individual is made (from `representation.individual.Individual.evaluate`), the original `__call__()` method of the base fitness function class is first called, and the new `evaluate()` method of the new fitness function is then called from within the `__call__()` method.

    *__NOTE__ that any new fitness function which inherits from the base fitness function class and which over-writes the base `evaluate()` method __must__ use the same method signature as the original base `evaluate()` method, i.e. the definition of the `evaluate()` method in any fitness function which inherits from the base class __must__ be:*

        def evalaute(self, ind, **kwargs):
    
    *Doing otherwise will produce an error.*

    *__NOTE__ that any new fitness function which __does not__ inherit from the base fitness function class __does not__ require an* `evaluate()` *method to be defined.*

Any new fitness function which inherits from the base class *__does not__* need to define a new `__call__()` method. Doing so will over-write the original `__call__()` method of the base class, and will essentially render inheritance from the base class useless, as all exception handling checks from the base class will be over-written. This is why a dedicated skeleton `evaluate()` method has been written for the base class.

## Default Fitness

The use of a "default fitness" is used in PonyGE2 for a number of reasons:
 
1. With traditional GE, [[invalid individuals|Representation#invalid-individuals]] are individuals which cannot produce a valid phenotype string from their given genome. Since they do not have a valid phenotype, they cannot be executed/evaluated correctly, and as such can not be assigned a fitness value in the regular way. Note that this does not occur with the use of [[context-aware "intelligent" operators|Representation#context-aware-intelligent-operations]].
2. Grammars can often produce large individuals, or individuals with complex behaviour. While valid phenotype strings may be generated, in some cases (such as nested exponential terms, or division by zero), these phenotypes may not evaluate correctly and may raise Exceptions or Errors. Examples of such errors include `FloatingPointError`, `ZeroDivisionError`, `OverflowError`, or `MemoryError`. These individuals are also counted as "runtime_error" individuals in the stats. 

Since all individuals require *some* fitness value to be assigned to them, this is accomplished in the above cases through the use of a "default" fitness value. The default "default fitness" value in the base PonyGE2 fitness function class is `NaN`. This allows for easy filtering during the statistical gathering process, to ensure that invalid individuals are not so included.

Since a default fitness value is defined in the [[base fitness function class|Evaluation#the-base-fitness-function-class]], any fitness function which inherits from the base class does not need to define a new default fitness value. However, any newly implemented fitness function which *__does not__* inherit from the base class *__must__* define a `default_fitness` attribute.

*__NOTE__ that the use of "default fitness" in PonyGE2 is distinct from the concept of a fitness "penalty", as might be found in e.g. constrained optimisation problems.*

## Fitness Maximisation/Minimisation

A key concept in any optimisation technique is the notion of a fitness gradient, which allows solutions to be ranked in binary terms of "better" or "worse" on any single given objective. The definition of how one single objective fitness value is considered "better" or "worse" than another fitness value is done through maximisation or minimisation.

Put simply, if the objective of a single given fitness function is to maximise fitness, then given two different individuals with valid (i.e. not [[default fitness|Evaluation#default-fitness]]) fitness values, the individual with the greater fitness value will be deemed the "better" solution. Conversely, if *minimisation* is the goal of the fitness function, then the individual with the lowest fitness value will be deemed the "better" of the two.

Fitness maximisation or minimisation is handled in PonyGE2 by the `maximise` attribute of the fitness function. If the `maximise` attribute is set to `True`, then the fitness function will seek to *maximise* fitness. Conversely, if the `maximise` attribute is set to `False`, then the fitness function will seek to *minimise* fitness. Fitness comparison between two individuals is done through the definition of a customised `__lt__(self, other)` function in the `representation.individual.Individual` class.

Since the `maximise` attribute is set to `False` in the [[base fitness function class|Evaluation#the-base-fitness-function-class]], any fitness function which inherits from the base class is automatically set up to *__minimise__* fitness by default. However, if you are either seeking to *__maximise__* fitness, or if your newly implemented fitness function *__does not__* inherit from the base class, you *__must__* define a `maximise` attribute in the new fitness function.

## Supervised Learning Problems: Evaluating on Training and Test Data

For supervised learning fitness functions which evaluate solutions on either training or test data, PonyGE2 requires the fitness function to have a `training_test` attribute. This allows PonyGE2 to evaluate individuals on training data by default, and on test data by specifying the correct optional input argument to the fitness function call itself. There are a number of example supervised learning problems implemented in PonyGE2 which demonstrate these attributes.

*__NOTE__ that the call to evaluate individuals on optional test data for supervised learning problems is made in* `stats.stats.get_stats`.

## Specifying Fitness Functions

Fitness functions can be specified with the argument:

    --fitness_function [FITNESS_FUNCTION_NAME]

or by setting the parameter `FITNESS_FUNCTION` to `[FITNESS_FUNCTION_NAME]` in either a parameters file or in the params dictionary, where `[FITNESS_FUNCTION_NAME]` is a string specifying the name of the desired fitness function.

## Error Metrics

Some supervised learning fitness functions require an error metric (e.g. mean-squared error, or `mse`) to be specified. While the default `regression` and `classification` fitness functions provided in PonyGE2 have their error metrics set to `rnse` and `f1_score` respectively by default, it is possible to specify new error metrics with the argument:

    --error_metric [ERROR_METRIC_NAME]

or by setting the parameter `ERROR_METRIC` to `[ERROR_METRIC_NAME]` in either a parameters file or in the params dictionary, where `[ERROR_METRIC_NAME]` is a string specifying the name of the desired error metric. A list of currently implemented error metrics is available in `utilities.fitness.error_metric`.

*__NOTE__ that for some supervised learning problems that use specified error metrics (e.g. mean-squared error), these error metrics have their own* `maximise` *attributes. This* `maximise` *attribute is automatically used by the specified supervised learning fitness function.*

## Datasets

Some fitness functions may require a dataset across which to be evaluated. Datasets for PonyGE2 are saved in the `datasets` folder. Most supervised learning problems require two datasets: training and test data. These are specified independently.

Training datasets can be specified with the argument:

    --dataset_train [DATASET_NAME]

or by setting the parameter `DATASET_TRAIN` to `[DATASET_NAME]` in either a parameters file or in the params dictionary, where `[DATASET_NAME]` is a string specifying the full file name of the desired training dataset. For example, the argument:

    --dataset_train Dow/Train.txt

will load in the `Train.txt` dataset saved in the `Dow` folder within `datasets`.

Testing datasets can be specified with the argument:

    --dataset_test [DATASET_NAME]

or by setting the parameter `DATASET_TEST` to `[DATASET_NAME]` in either a parameters file or in the params dictionary, where `[DATASET_NAME]` is a string specifying the full file name of the desired testing dataset.

*__NOTE__ that you __must__ specify the file extension when specifying the dataset names.*

While it is recommended that supervised learning problems implement training *and* unseen testing data, it is not necessary to use testing data with these problems. If you wish to run PonyGE2 with no test dataset, you can simply use the argument:

    --dataset_test None

### Dataset Delimiters

By default, PonyGE2 will try to automatically parse specified datasets using the following set of data delimiters in the following order:

1. "\t" [tab]
2. ","  [comma]
3. ";"  [semi-colon]
4. ":"  [colon]

If the data cannot be parsed using the above separators, then PonyGE2 will default to using whitespace as the delimiter for separating data. However, it is possible to directly specify the desired dataset delimiter with the argument:

    --dataset_delimiter [DELIMITER]

or by setting the parameter `DATASET_DELIMITER` to `[DELIMITER]` in either a parameters file or in the params dictionary, where `[DELIMITER]` is a string specifying the desired dataset delimiter.

*__NOTE__ that you __do not__ need to escape special characters such as "\\t" with "\\\\t" when passing in the* `--dataset_delimiter` *argument from the command line. Simply specify the raw desired string.*

## Targets

Some fitness functions may require a target. For example, a string match fitness function will require a target value to match. All target values will be stored in PonyGE2 as a string by default. If a fitness function requires any data structure other than a string, the target string itself must be parsed to the desired data structure within the fitness function itself (*__NOTE__ that if this parsing is done in the* `__init__()` *call of the fitness function, it only needs to be done once rather than at every fitness evaluation.*)

Target strings can be specified with the argument:

    --target [TARGET_STRING]

or by setting the parameter `TARGET` to `[TARGET_STRING]` in either a parameters file or in the params dictionary, where `[TARGET_STRING]` is a string specifying the desired target string.

# Multicore evaluation

Evaluation of a population of individuals can be done in series (single core evaluation) or in parallel (multi core evaluation). Multicore evaluation can be activated with the argument:

    --multicore

or by setting the parameter `MULTICORE` to `True` in either a parameters file or in the params dictionary.

Additionally, the number of processor cores used for multicore evaluation can be controlled with the argument:

    --cores [INT]

or by setting the parameter `CORES` to `[INT]` in either a parameters file or in the params dictionary, where `[INT]` is an integer which specifies the number of cores used for fitness evaluations. The default value is to use all available cores.

*__NOTE__ that at present multicore evaluation does not work on Windows operating systems.*

*__NOTE__ that multicore evaluations may not necessarily improve computational runtime for small problems as a certain overhead is necessary to run the multicore evaluation process.*

*__NOTE__ that for smaller problems fitness evaluations may not necessarily present a bottleneck in terms of computational run-time. It is advised to use a python profiler to ascertain whether or not fitness evaluations present such a bottleneck. If this is the case, multicore evaluation  may improve the run-time of a single evolutionary run.*

*__NOTE__ that when running batches of multiple experiments, it will __always__ be faster to run multiple single-core experiments in parallel, rather than multiple multi-core experiments in series.*

# Caching

Caching is provided in PonyGE2 to save on fitness evaluations and to track the number of unique solutions encountered during an evolutionary run. Cached individuals have their fitness stored in the `utilities.trackers.cache` dictionary. Dictionary keys are the string of the phenotype. Caching can be activated with the argument:

    --cache

or by setting the parameter `CACHE` to `True` in either a parameters file or in the params dictionary.

There are currently three optional extras for use with the cache:

## Fitness Lookup

This is the default case when caching is activated. Individuals which have already been evaluated have their previous fitness read directly from the cache, thus saving fitness evaluations. Fitness lookup can be de-activated with:

    --dont_lookup_fitness

or by setting the parameter `LOOKUP_FITNESS` to `False` in either a parameters file or in the params dictionary.

## Fitness Penalty

Individuals which have already been evaluated (i.e. duplicate individuals) are given a default bad fitness. The fitness to be assigned is the default fitness value specified in the fitness function. This parameter can be activated with the argument:

    --lookup_bad_fitness

or by setting the parameter `LOOKUP_BAD_FITNESS` to `True` in either a parameters file or in the params dictionary.

## Mutate Duplicates

Individuals which have already been evaluated (i.e. duplicate individuals) are mutated to produce new unique individuals which have not been encountered yet by the search process. This parameter can be activated with the argument:

    --mutate_duplicates

or by setting the parameter `MUTATE_DUPLICATES` to `True` in either a parameters file or in the params dictionary.

*__NOTE__ that the various caching options are __mutually exclusive__. For example, you cannot specify* `--mutate_duplicates` *with* `--lookup_bad_fitness`.
