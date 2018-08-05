Terminology
-----------

The below starts out with teminology used in Suhabe's [EVM Code Analysis Tool Evaluation](https://consensys.net/diligence/evm-analyzer-benchmark-suite/#terms). 

| Term 	        | Description                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| [True Positive](True-Positive)    | Benchmark actually has the bug, and the tool reports that the benchmark has the bug.             |
|[True Negative](True-Negative)     | Benchmark does not actually have the bug, and the tool does not report that the benchmark has the bug. |
|[False Positive](False-Positive)   | Benchmark does not actually have the bug, but the tool reports that the benchmark has the bug. |
|[False Negative](False-Negative)   | Benchmark actually has the bug, but the tool does not report that the benchmark has the bug. |


|[Unsupported](Unsupported)         | The tool does not support this particular bug type. |
|[Analysis Failed](Alalysis-Failed) | The tool prints an exception. |
|[Timed out](Timed-Out)             | The tool did not terminate within the specified time limit. |
|[Benign](Benign)                   | A false positive that doesn't have harmful effect, even if it is possibly unexpected behavior See [Issue #32](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/issues/6) for discussion. |

The following results can occur. They are listed separately since they are about the test or analyzer code or benchmark suite rather than the results reported by the analyzer.

| Term 	        | Description                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------ |
|[Unconfigured](Unconfigured)    | Analysis tool did not terminate within the specified time limit.                           |
|[Timed Out](Timed-Out)    | Analysis tool did not terminate within the specified time limit.                                 |
|[Too Long](Too-Long)     | Benchmark is listed in the analyzer configuration as taking longer than the time allowed on the run.py command. |
