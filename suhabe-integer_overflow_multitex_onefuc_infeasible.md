The benchmark has an integer underflow [in some code that can't be
reached](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/blob/master/benchmarks/suhabe/integer_overflow_multitx_onefunc_infeasible.sol#L15). 

It can't be reached because it is guarded by an if expression, where expression is basically a
constant, "false". The [value is set once and never changed](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/blob/master/benchmarks/suhabe/integer_overflow_multitx_onefunc_infeasible.sol#L15).

Traditional Compiler optimization techniques: "constant propagation"
and "dead-code" elimination might catch this. Here, it would notice
that the "initialized" value is never changed, so it is virtually a
constant. When the zero value is propagated the we will find that the
"if" branch will always trigger (not sure what the compiler
optimization name for that is), and then with the return the non-if
branch becomes dead code and can be elimninated.

## severity

I don't think it severe.

## ease of detection

Not easy.

