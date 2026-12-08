# AWS Security Token Service

Product package for **AWS Security Token Service** in the ZeroBias catalog. AWS Security Token Service (AWS STS) is a service from Amazon Web Services (AWS) that issues temporary, limited-privilege credentials for AWS.

## Key capabilities

| Capability | What it does |
|---|---|
| Role assumption | Returns temporary credentials for an IAM role (AssumeRole). |
| Federation | Issues credentials for SAML and web identity (OIDC) federated users. |
| Session tokens | Issues session credentials, including for MFA-protected access. |
| Caller identity | Returns details about the identity making a request. |

## Official resources

| Resource | Link |
|---|---|
| Documentation | https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html |
| API reference | https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html |

## Package

| | |
|---|---|
| npm | `@zerobias-org/product-amazon-aws-sts` |
| Package code | `amazon.aws.sts` |
| Files | `index.yml` (product metadata), `logo.svg` |
