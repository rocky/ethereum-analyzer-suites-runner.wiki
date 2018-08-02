Why is this a bug? 

From Suhabe in https://empirehacking.slack.com/archives/C3PTWK7UM/p1527687839000321?thread_ts=1527646556.000096&cid=C3PTWK7UM : 

> The benchmark has a bug because the failing assert is reachable (e.g. by sending a transaction to function `run`). Assert statements are supposed to be used by programmers to specify which states are safe at a program point. A failing assert that is reachable indicates that the program can enter an unsafe state.