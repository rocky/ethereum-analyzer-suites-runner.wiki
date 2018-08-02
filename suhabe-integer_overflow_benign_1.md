From https://empirehacking.slack.com/archives/C3PTWK7UM/p1527782327000235

> feliam:I am a bit confused about the statement `overflow never escapes function`, is it because it's never used in storage, or because it's never used at all? 
> Suhabe Bugrara @montyly So there the result of overflowing the integer does not change the behavior of the contract in any way.
> It smells. But it wont lead to an unsafe state. (Whatever that is)
> As for the solidity semantics of that code and not accounting for gas expense of it. Can not the compiler remove the body of that func?

> montyly: it's unclear for me if following the definition this code will be a bug or not:

```solidity
contract Benchmark {
    uint public count = 100;

    function run(uint256 input) public {
        uint res = count - input;
        if (res > 50){
            // do stuff
        }
    }
}```
```