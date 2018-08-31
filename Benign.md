A false positive that doesn't have a harmful effect, even if it is possibly unexpected behavior See https://github.com/EthereumAnalysisBenchmarks/ethereum-analyzer-suites-runner/issues/6 for a discussion.

Consider this example from the [Suhabe benchmark suite](https://github.com/ConsenSys/evm-analyzer-benchmark-suite/blob/master/benchmarks/integer_overflow_benign_1.sol):

```solidity

//Single transaction undeflow
//Post-transaction effect: underflow never escapes function

pragma solidity ^0.4.19;

contract IntegerUnderflowBenign1 {
    uint public count = 1;

    function run(uint256 input) public {
        uint res = count - input;
    }
}
```

The expression `count - input` can underflow, but since `res` isn't used, there is no harm. In other words, the function `run()` is equivalent to: 

```
function run(uint256 input) public {
        ;
    }
```

So should an error be reported? 

One school of thought is no. However, in this case it doesn't hurt to point it out that possibility, because that code is suspicious and it would be clearer to a human if the above code is rewritten to omit the useless assignment statement. 

In other words, reworking benign errors so there are uncontrovertably no errors can improve the code by making it simpler and clearer.