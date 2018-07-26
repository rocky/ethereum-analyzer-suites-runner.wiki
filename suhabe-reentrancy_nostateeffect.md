Mythril analyzing this benchmark reports this  error:

> This contract executes a message call to an address provided as a function argument. Generally, it is not recommended to call user-supplied addresses using Solidity's call() construct. Note that attackers might leverage reentrancy attacks to exploit race conditions or manipulate this contract's state.

We feel that is correct because [the constructor is an interface](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/blob/master/benchmarks/suhabe/reentrancy_nostateeffect.sol#L3-L5) so it could be anything [when we run this](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/blob/master/benchmarks/suhabe/reentrancy_nostateeffect.sol#L10).

Suhabe however assess this as a false positive.