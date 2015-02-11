-------------------------------------------------------------------------------
PYBENCH 2.1
-------------------------------------------------------------------------------
* using CPython 2.7.9 (default, Dec 11 2014, 04:42:00) [GCC 4.9.2]
* disabled garbage collection
* system check interval set to maximum: 2147483647
* using timer: time.time

Creating benchmark: py2.bench (rounds=10, warp=10)

Calibrating tests. Please wait... done.

Running 10 round(s) of the suite at warp factor 10:

* Round 1 done in 5.169 seconds.
* Round 2 done in 5.381 seconds.
* Round 3 done in 5.382 seconds.
* Round 4 done in 5.158 seconds.
* Round 5 done in 5.188 seconds.
* Round 6 done in 5.394 seconds.
* Round 7 done in 5.357 seconds.
* Round 8 done in 5.354 seconds.
* Round 9 done in 5.244 seconds.
* Round 10 done in 5.287 seconds.

-------------------------------------------------------------------------------
Benchmark: py2.bench
-------------------------------------------------------------------------------

    Rounds: 10
    Warp:   10
    Timer:  time.time

    Machine Details:
       Platform ID:    Linux-3.18.5-1-ARCH-x86_64-with-glibc2.2.5
       Processor:

    Python:
       Implementation: CPython
       Executable:     /usr/bin/python2
       Version:        2.7.9
       Compiler:       GCC 4.9.2
       Bits:           64bit
       Build:          Dec 11 2014 04:42:00 (#default)
       Unicode:        UCS4


Test                             minimum  average  operation  overhead
-------------------------------------------------------------------------------
          BuiltinFunctionCalls:    100ms    101ms    0.20us    0.231ms
           BuiltinMethodLookup:     66ms     69ms    0.07us    0.239ms
                 CompareFloats:    113ms    116ms    0.10us    0.275ms
         CompareFloatsIntegers:    104ms    105ms    0.12us    0.203ms
               CompareIntegers:    122ms    132ms    0.07us    0.421ms
        CompareInternedStrings:    129ms    151ms    0.10us    1.091ms
                  CompareLongs:     72ms     74ms    0.07us    0.239ms
                CompareStrings:     92ms     97ms    0.10us    0.726ms
                CompareUnicode:     91ms     92ms    0.12us    0.547ms
    ComplexPythonFunctionCalls:    100ms    103ms    0.52us    0.350ms
                 ConcatStrings:     52ms     76ms    0.15us    0.403ms
                 ConcatUnicode:     64ms     65ms    0.22us    0.283ms
               CreateInstances:    111ms    112ms    1.00us    0.282ms
            CreateNewInstances:     82ms     86ms    1.03us    0.282ms
       CreateStringsWithConcat:     85ms     88ms    0.09us    0.716ms
       CreateUnicodeWithConcat:     62ms     63ms    0.16us    0.276ms
                  DictCreation:     77ms     78ms    0.19us    0.276ms
             DictWithFloatKeys:     79ms     80ms    0.09us    0.561ms
           DictWithIntegerKeys:     79ms     80ms    0.07us    0.715ms
            DictWithStringKeys:     72ms     74ms    0.06us    0.715ms
                      ForLoops:     48ms     49ms    1.95us    0.045ms
                    IfThenElse:     87ms     88ms    0.07us    0.533ms
                   ListSlicing:     73ms     76ms    5.41us    0.062ms
                NestedForLoops:     75ms     75ms    0.05us    0.016ms
      NestedListComprehensions:     93ms     96ms    7.97us    0.068ms
          NormalClassAttribute:     93ms     94ms    0.08us    0.353ms
       NormalInstanceAttribute:     85ms     86ms    0.07us    0.354ms
           PythonFunctionCalls:     88ms     89ms    0.27us    0.204ms
             PythonMethodCalls:    115ms    117ms    0.52us    0.103ms
                     Recursion:    136ms    138ms    2.77us    0.348ms
                  SecondImport:     89ms     93ms    0.93us    0.135ms
           SecondPackageImport:     88ms     89ms    0.89us    0.133ms
         SecondSubmoduleImport:    106ms    108ms    1.08us    0.133ms
       SimpleComplexArithmetic:     74ms     75ms    0.09us    0.275ms
        SimpleDictManipulation:    146ms    149ms    0.12us    0.351ms
         SimpleFloatArithmetic:     76ms     77ms    0.06us    0.422ms
      SimpleIntFloatArithmetic:     64ms     70ms    0.05us    0.422ms
       SimpleIntegerArithmetic:     66ms     66ms    0.05us    0.423ms
      SimpleListComprehensions:     79ms     82ms    6.85us    0.068ms
        SimpleListManipulation:     67ms     68ms    0.06us    0.460ms
          SimpleLongArithmetic:     37ms     37ms    0.06us    0.204ms
                    SmallLists:     79ms     80ms    0.12us    0.276ms
                   SmallTuples:     88ms     89ms    0.17us    0.318ms
         SpecialClassAttribute:     93ms     95ms    0.08us    0.354ms
      SpecialInstanceAttribute:    150ms    151ms    0.13us    0.355ms
                StringMappings:     80ms     83ms    0.33us    0.336ms
              StringPredicates:     90ms     98ms    0.14us    1.500ms
                 StringSlicing:     60ms     61ms    0.11us    0.596ms
                     TryExcept:     73ms     78ms    0.03us    0.533ms
                    TryFinally:     74ms     78ms    0.49us    0.294ms
                TryRaiseExcept:     76ms     77ms    1.20us    0.277ms
                  TupleSlicing:     94ms     98ms    0.37us    0.034ms
               UnicodeMappings:    102ms    102ms    2.85us    0.381ms
             UnicodePredicates:     84ms     90ms    0.17us    1.799ms
             UnicodeProperties:     99ms    100ms    0.25us    1.501ms
                UnicodeSlicing:     74ms     75ms    0.15us    0.541ms
                   WithFinally:    106ms    110ms    0.69us    0.277ms
               WithRaiseExcept:    154ms    162ms    2.02us    0.352ms
-------------------------------------------------------------------------------
Totals:                           5114ms   5292ms
