-------------------------------------------------------------------------------
PYBENCH 2.1
-------------------------------------------------------------------------------
* using CPython 3.4.2 (default, Jan 12 2015, 11:38:40) [GCC 4.9.2 20141224 (prerelease)]
* disabled garbage collection
* system check interval set to maximum: 2147483647
* using timer: time.perf_counter
* timer: resolution=1e-09, implementation=clock_gettime(CLOCK_MONOTONIC)

Calibrating tests. Please wait... done.

Running 10 round(s) of the suite at warp factor 10:

* Round 1 done in 5.790 seconds.
* Round 2 done in 5.763 seconds.
* Round 3 done in 5.728 seconds.
* Round 4 done in 6.032 seconds.
* Round 5 done in 5.907 seconds.
* Round 6 done in 5.812 seconds.
* Round 7 done in 5.782 seconds.
* Round 8 done in 5.888 seconds.
* Round 9 done in 5.934 seconds.
* Round 10 done in 6.418 seconds.

-------------------------------------------------------------------------------
Benchmark: 2015-02-11 16:26:57
-------------------------------------------------------------------------------

    Rounds: 10
    Warp:   10
    Timer:  time.perf_counter

    Machine Details:
       Platform ID:    Linux-3.18.5-1-ARCH-x86_64-with-arch
       Processor:      
    
    Python:
       Implementation: CPython
       Executable:     /usr/bin/python3
       Version:        3.4.2
       Compiler:       GCC 4.9.2 20141224 (prerelease)
       Bits:           64bit
       Build:          Jan 12 2015 11:38:40 (#default)
       Unicode:        UCS4


Test                             minimum  average  operation  overhead
-------------------------------------------------------------------------------
          BuiltinFunctionCalls:    115ms    118ms    0.23us    0.365ms
           BuiltinMethodLookup:     68ms     69ms    0.07us    0.427ms
                 CompareFloats:    102ms    104ms    0.09us    0.489ms
         CompareFloatsIntegers:    158ms    163ms    0.18us    0.364ms
               CompareIntegers:    159ms    163ms    0.09us    0.736ms
        CompareInternedStrings:    120ms    124ms    0.08us    1.859ms
                  CompareLongs:     92ms     99ms    0.09us    0.426ms
                CompareStrings:     98ms    101ms    0.10us    1.246ms
    ComplexPythonFunctionCalls:    102ms    106ms    0.53us    0.614ms
                 ConcatStrings:     78ms     78ms    0.16us    0.689ms
               CreateInstances:    124ms    131ms    1.17us    0.566ms
            CreateNewInstances:     95ms     96ms    1.14us    0.441ms
       CreateStringsWithConcat:    141ms    143ms    0.14us    1.231ms
                  DictCreation:    113ms    117ms    0.29us    0.488ms
             DictWithFloatKeys:     89ms     94ms    0.10us    0.922ms
           DictWithIntegerKeys:     70ms     73ms    0.06us    1.232ms
            DictWithStringKeys:     72ms     73ms    0.06us    1.231ms
                      ForLoops:     77ms     77ms    3.09us    0.055ms
                    IfThenElse:    124ms    134ms    0.10us    0.922ms
                   ListSlicing:     68ms     70ms    5.01us    0.076ms
                NestedForLoops:    120ms    124ms    0.08us    0.004ms
      NestedListComprehensions:    114ms    117ms    9.72us    0.120ms
          NormalClassAttribute:    169ms    175ms    0.15us    0.641ms
       NormalInstanceAttribute:    100ms    104ms    0.09us    0.643ms
           PythonFunctionCalls:     99ms    102ms    0.31us    0.365ms
             PythonMethodCalls:    132ms    133ms    0.59us    0.210ms
                     Recursion:    172ms    182ms    3.63us    0.613ms
                  SecondImport:     88ms     89ms    0.89us    0.240ms
           SecondPackageImport:     95ms    101ms    1.01us    0.240ms
         SecondSubmoduleImport:    238ms    243ms    2.43us    0.240ms
       SimpleComplexArithmetic:     67ms     70ms    0.08us    0.488ms
        SimpleDictManipulation:    147ms    158ms    0.13us    0.613ms
         SimpleFloatArithmetic:     74ms     83ms    0.06us    0.736ms
      SimpleIntFloatArithmetic:     86ms     88ms    0.07us    0.736ms
       SimpleIntegerArithmetic:     88ms     93ms    0.07us    0.736ms
      SimpleListComprehensions:     92ms    128ms   10.67us    0.119ms
        SimpleListManipulation:     79ms     80ms    0.07us    0.798ms
          SimpleLongArithmetic:     60ms     63ms    0.10us    0.364ms
                    SmallLists:     96ms    104ms    0.15us    0.488ms
                   SmallTuples:    106ms    109ms    0.20us    0.550ms
         SpecialClassAttribute:    169ms    182ms    0.15us    0.644ms
      SpecialInstanceAttribute:    100ms    106ms    0.09us    0.643ms
                StringMappings:    203ms    216ms    0.86us    0.523ms
              StringPredicates:    120ms    125ms    0.18us    2.436ms
                 StringSlicing:    119ms    125ms    0.22us    1.023ms
                     TryExcept:    108ms    109ms    0.05us    0.922ms
                    TryFinally:     85ms     93ms    0.58us    0.489ms
                TryRaiseExcept:     50ms     51ms    0.80us    0.488ms
                  TupleSlicing:    119ms    128ms    0.49us    0.053ms
                   WithFinally:    142ms    149ms    0.93us    0.488ms
               WithRaiseExcept:    139ms    142ms    1.77us    0.613ms
-------------------------------------------------------------------------------
Totals:                           5638ms   5906ms

