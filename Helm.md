
## Debugging

The standard `helm install --debug --dry-run --generate-name <chart-dir> -f /path/to/values.yaml` flags can help in getting a working template but the `--debug` output can be a little less than helpful.
https://helm-playground.com/ offers live helm template debugging.

## Creating secrets, if no secret is found

There might be some useful cases for generating a random, default secret value but where that value should not change with upcoming releases.
This can be achieved using the [helm lookup function](https://helm.sh/docs/chart_template_guide/functions_and_pipelines/#using-the-lookup-function). An example can be found [here](https://github.com/sankalp-r/helm-charts-examples/blob/main/sample_chart/templates/secret.yaml)

## Creating a configMap to contain a script
https://suraj.io/post/use-configmap-for-scripts/

Look at this new directory structure. There is no Dockerfile. It is because the script does not need anything other than built-in stuff from a container image if you need specific packages to be installed then build a container image. Also, see that the script run.sh is moved to scripts directory in the helm chart.

```
.
└── echoscript
    ├── Chart.yaml
    ├── scripts
    │   └── run.sh
    ├── templates
    │   ├── configmap.yaml
    │   └── deployment.yaml
    └── values.yaml
```

3 directories, 5 files
There is a new configuration file called configmap.yaml. Look at the contents of that file:

```bash
$ cat echoscript/templates/configmap.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: scripts-configmap
data:
{{ (.Files.Glob "scripts/run.sh").AsConfig | indent 2 }}
```

## Deployments

### Getting a diff before push
Using the plugin [helm-diff](https://github.com/databus23/helm-diff?tab=readme-ov-file) you can get a comparison between current state and the changes from the helm chart. Useful to verify what changes are about to be made.

```bash
helm diff <command>
```

### Getting deployment history
It can be useful to get a deployment history, by default, k8s stores the last 10

```bash
helm history <chart_name> -n <namespace>
```

### Inspecting previous deployment state
If you want to know what the rendered helm template looks like for previous deployments
```bash
helm get all -n <namespace> --revision=<revision_no> <chart_name>
```