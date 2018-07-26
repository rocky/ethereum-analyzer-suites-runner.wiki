The test here involves an integer overflow of [`count`](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/blob/master/benchmarks/suhabe/integer_overflow_benign_2.sol#L7) that isn't
publicly readible. In fact, the assigment [`count = res`](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/blob/master/benchmarks/suhabe/integer_overflow_benign_2.sol#L16) might even be
considered dead code. Although solidity optimization doesn't detect or remove
this, possibly someday an optimizing compiler might.

Furthermore, even though the overflow is harmless, it is probably
_unintended_, so giving a message about the fact might not be so bad,
especially if the severity is suitably adjusted.


rocky: My take with respect to _warning_ about this harmless overflow is also benign. And I suspect the difficulty for detecting it might be hard, although it might be attacked by some sort of compiler optimization technique of "dead code elimiation".