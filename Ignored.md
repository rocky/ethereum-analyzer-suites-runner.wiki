This report error status is given when the YAML configuration analyzer tool on the given benchmark is known to give problems. For example the the analyzer tool may hang. 

In these cases, the configuration marks that benchmark in the YAML has the `ignore` field for that benchmark set to `true` and the `reason` field gives the reason why the benchmark is skipped. 

For example, in `Suhabe-Manticore.yaml` you we might have: 

```YAML
attribute_store:
  ignore: true
  reason: Manticore bug
```
