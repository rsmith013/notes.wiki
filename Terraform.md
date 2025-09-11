
## Multi account deployment with make method
https://github.com/cobusbernard/hashitalks-africa-demo/tree/master

This worked well at first, but as the projects grew in size, I started having issues where my network would get interrupted making the plan/apply phase very slow and stopping me from using the internet in the background to keep working. This was on an M1 mac but none of my colleagues experienced the same issue. It was solved completely by using docker 🤷 

## Multi-account deployment with Docker Compose

The project should be setup like this, then docker compose and the entrypoint script are used to read the correct env_vars.

```
📦terraform
 ┣ 📂env_vars
 ┃ ┣ 📜target1.tfvars
 ┃ ┗ 📜target2.tfvars
 ┣ 📂modules
 ┣ 📜Dockerfile
 ┣ 📜README.md
 ┣ 📜docker-compose.yaml
 ┣ 📜entrypoint.sh
 ┣ 📜main.tf
 ┣ 📜terraform.tf
 ┗ 📜variables.tf
```

The entrypoint script is responsible for initialising the environment and selecting the right env vars file.
This approach still makes use of workspaces and combines all the state under a single prefix.

```bash
#!/bin/sh
# entrypoint.sh

if [ $# -eq 0 ]; then
  echo "no terraform command provided. exiting..."
  exit 1
fi

command=$1

echo "Using environment ${ENV}"
terraform init
terraform workspace select ${ENV}

case $1 in
    "plan")
        terraform plan -var-file="/app/env_vars/${ENV}.tfvars" -out ${ENV}.plan
        ;;
    "apply")
        terraform apply ${ENV}.plan
        ;;
    "destroy")
        terraform plan -destroy -out ${ENV}.destroy.plan
        terraform destroy ${ENV}.destroy.plan
        ;;
    "import")
        shift
        terraform import -var-file="/app/env_vars/${ENV}.tfvars" "$@"
        ;;
    *)
        terraform $@
        ;;
esac
```

If you wanted the state to live in the target AWS account, you would need to make use of a tfbackend file to configure the state location
e.g.
```
# target1.tfbackend
bucket="state-bucket"
key="key/to/state.tfstate"
region="aws-region"
```

This changes the entrypoint script to push the configuration into the init step and you don't need switch workspace or specify the var file for each command.
```bash
# entrypoint.sh
terraform init \
-backend-config="configs/$(value ENV).tfbackend" \
-var-file="configs/$(value ENV).tfvars"
```

The dockerfile is very basic and allows you to easily change versions. The extra installs are to enable aws commands from the container.
```dockerfile
# dockerfile
FROM hashicorp/terraform:1.10

RUN apk update && apk upgrade && apk add aws-cli
```

The docker compose file has an entry for each target, setting the env and AWS profile to use for authentication with the target account.

```yaml
# docker-compose.yaml
services:
  target1: &terraform
    platform: linux/amd64
    build:
      context: .
      dockerfile: Dockerfile
    environment:
      - ENV=target1
      - AWS_PROFILE=profile
    volumes:
      - .:/app
      - ~/.aws:/root/.aws
    entrypoint: ["sh", "/app/entrypoint.sh"]
    working_dir: /app
  target2:
    <<: *terraform
    environment:
      - ENV=target2
```