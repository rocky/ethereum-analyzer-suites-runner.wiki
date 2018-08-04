Terminology
-----------

The below starts out with teminology used in Suhabe's [EVM Code Analysis Tool Evaluation](https://consensys.net/diligence/evm-analyzer-benchmark-suite/#terms). 

| Term 	        | Description                                                                                            |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| [True Positive](TruePositive) |	Benchmark actually has the bug, and the tool reports that the benchmark has the bug.             |
|True Negative 	| Benchmark does not actually have the bug, and the tool does not report that the benchmark has the bug. |
|False Positive 	| Benchmark does not actually have the bug, but the tool reports that the benchmark has the bug. |
|False Negative 	| Benchmark actually has the bug, but the tool does not report that the benchmark has the bug. |
|False Negative 	| Benchmark actually has the bug, but the tool does not report that the benchmark has the bug. |
|Unsupported 	        | The tool does not support this particular bug type. |
|Analysis Failed 	| The tool prints an exception. |
|Timed out       	| The tool did not terminate within the specified time limit. |
| Benign                | A false positive that doesn't have harmful effect, even if it is possibly unexpected behavior See [Issue #32](https://github.com/EthereumAnalysisBenchmarks/evm-analyzer-benchmark-suite/issues/6) for discussion. |
