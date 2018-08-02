From  https://empirehacking.slack.com/archives/C3PTWK7UM/p1527687839000321?thread_ts=1527646556.000096&cid=C3PTWK7UM : 

> feliam: Why is this a bug?

> Suhabe Bugrara: The benchmark has a bug because the failing assert is reachable (e.g. by sending a transaction to function `run`). Assert statements are supposed to be used by programmers to specify which states are safe at a program point. A failing assert that is reachable indicates that the program can enter an unsafe state.

> feliam: 
So reaching an INVALID instruction is considered a bug in the benchmark?

> Suhabe Bugrara:  Yes

> feliam: I fail to see the _unsafeness_ of that but I assume it is a solidity convention. I mean I can think of examples in which nothing bad happens (like that exact example (assert_minimal))

> Suhabe Bugrara: The intent of the assert statement is to enable programmers to specify application-level invariants. For example, see https://medium.com/blockchannel/the-use-of-revert-assert-and-require-in-solidity-and-the-new-revert-opcode-in-the-evm-1a3a7990e06e. Also see https://consensys.github.io/smart-contract-best-practices/recommendations/#enforce-invariants-with-assert

> feliam:  Great. So in this case we assume the intent of the programmer and what actually happened are exactly the same, correct? Like. There are no asserts reached with False that may lead to an unsafe state. Or asserts reached with True that may lead to a safe state. Or at least that all the asserts that failed would have lead to an unsafe state.

> Suhabe Bugrara: Yes

> feliam: 
Ok thanks! I can work with that. I'll make manticore report something like: "By convention the contract should not be able to reach an `INVALID` instruction. This state may be unsafe"