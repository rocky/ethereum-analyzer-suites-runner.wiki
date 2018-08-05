The benchmark is listed in the analyzer configuration as taking longer than the time allowed on the `run.py` command.

Inside each benchmark configuration, e.g. `Suhabe-Mythril.yaml`, `nss-Mythril.yaml` is a pessimistic estimate on the amount of time in seconds it takes to run a benchmark.
This is set by the `run-time` field for each benchmark. For example:

```yaml
honeypots/GiftBox/GiftBox:
  run_time: 140.0
  # ...
```

Also, when you run `runner/run.py` you'll can give a default timeout (as a floating point number) using the `-t` or `--timeout` option. If that option is not given a default value of around 7 seconds is used.

If the number of seconds in the YAML estimate is larger than the estimate that `run.py` finds from a YAML configuration, then that test is skipped without trying to run it.