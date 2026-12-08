# Binary Authorization

Product package for **Binary Authorization** in the ZeroBias catalog. Binary Authorization is a Google Cloud service that enforces deploy-time policies so that only trusted container images are deployed.

## Key capabilities

| Capability | What it does |
|---|---|
| Deploy-time policy | Allows or blocks container image deployments based on a policy. |
| Attestations | Requires images to be signed by trusted attestors before they can be deployed. |
| Platform support | Works with Google Kubernetes Engine and Cloud Run, among others. |
| Audit logging | Records policy decisions in Cloud Audit Logs. |

## Official resources

| Resource | Link |
|---|---|
| Documentation | https://docs.cloud.google.com/binary-authorization/docs |
| Overview | https://docs.cloud.google.com/binary-authorization/docs/overview |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-google-gcp-binaryauthorization` |
| Package code | `google.gcp.binaryauthorization` |
| Files | `index.yml` (product metadata), `logo.svg` |
