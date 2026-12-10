# Ansible Collection — rhpds.dil_camel3_workshop

AgnosticD (v2) workload for the **Day in the Life Camel** workshop. It installs
Apache Camel / Kaoto tooling on OpenShift: DevSpaces with Camel JBang, Streams
for Apache Kafka, Filestash, and Matrix/RocketChat messaging for the lab
exercises.

## Roles

- `ocp4_workload_camel_workshop` — provision the workshop on OpenShift.

## Usage

Referenced from AgnosticV as a collection installed by the chained execution
environment. See the `openshift_cnv/dil-camel3-cnv` catalog item:

```yaml
workloads:
  - rhpds.dil_camel3_workshop.ocp4_workload_camel_workshop
```

The workload expects to run on top of a cluster created by
`agd-v2/ocp-cluster-cnv-pools` (OCP 4.22, SNO) and the
`agnosticd.core_workloads.ocp4_workload_authentication` workload.

## Development

Changes are tested by deploying the catalog item. Keep `yamllint` clean.
