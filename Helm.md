
## Debugging

The standard `--debug --dry-run` flags can help in getting a working template but the `--debug` output can be a little less than helpful.
https://helm-playground.com/ offers live helm template debugging.

## Creating secrets, if no secret is found

There might be some useful cases for generating a random, default secret value but where that value should not change with upcoming releases.
This can be achieved using the [helm lookup function](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/#using-the-lookup-function). An example can be found [here](https://github.com/sankalp-r/helm-charts-examples/blob/main/sample_chart/templates/secret.yaml)
