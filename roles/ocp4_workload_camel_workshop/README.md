# ocp4_workload_camel_workshop

Provision the "Day in the Life Camel" workshop on OpenShift.

## What it does

- Creates DevSpaces, installs the Dev Spaces operator, and creates per-user
  DevWorkspaces (`user-devspaces` namespaces, `user1`..`userN`)
- Installs Streams for Apache Kafka and creates per-user Kafka clusters
- Deploys the tutorial-web-app ("Solution Explorer") and the Camel DocServer
- Deploys Filestash, and Matrix/RocketChat messaging integrations per user

## Input variables

See `defaults/main.yml`. All public variables are prefixed
`ocp4_workload_camel_workshop_`.

The workshop content repositories default to `main`:

- `ocp4_workload_camel_workshop_git_repo` — workshop sources cloned into each
  user workspace
- `ocp4_workload_camel_workshop_git_branch` — ref of that repo
- `ocp4_workload_camel_workshop_docs_git_branch` — ref of the walkthrough docs

## Requirements

- OCP cluster with the `agnosticd.core_workloads.ocp4_workload_authentication`
  workload already applied (htpasswd users)
- OpenShift Data Foundation (external ODF) for the Filestash/S3 features
- `num_users` set to the user count (or detected from the htpasswd secret)
