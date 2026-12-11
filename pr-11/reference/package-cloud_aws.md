# Package cloud/aws

## The cloud/aws package[​](#the-cloudaws-package "Direct link to The cloud/aws package")

## Configuration[​](#configuration "Direct link to Configuration")

The AWS SDK v2 based services use the following default settings for region and endpoint, meaning you get those values for every requested client if you don't specify anything else for the client.

```
cloud:

  aws:

    defaults:

      region: "eu-central-1"

      endpoint: "http://localhost:4566" #localstack
```

### General service config[​](#general-service-config "Direct link to General service config")

AWS service clients are created and configured by name. The pattern here is:

```
func ProvideClient(ctx context.Context, config cfg.Config, logger log.Logger, name string, optFns ...ClientOption) (*serviceX.Client, error)
```

`ClientOption` belongs to the selected service package and configures that service's `ClientConfig`, including its AWS SDK load options. The resulting client can be configured by:

```
cloud:

    aws:

        serviceX:

            clients:

                default: # name of the client

                    assume_role: ""

                    credentials_provider: default

                    backoff:

                        cancel_delay: 0s

                        initial_interval: 50ms

                        max_attempts: 10

                        max_elapsed_time: 10m0s

                        max_interval: 10s

                    credentials:

                        access_key_id: ""

                        secret_access_key: ""

                        session_token: ""

                    credentials_cache:

                        expiry_window: 5m

                        expiry_window_jitter_frac: 0.1

                    endpoint: http://localhost:4566

                    http_client:

                        timeout: 0s

                    profile: ""

                    region: eu-central-1
```

| Setting                                         | Description                                                                       | Default                      |
| ----------------------------------------------- | --------------------------------------------------------------------------------- | ---------------------------- |
| assume\_role                                    | If defined, this role will be used to gain access                                 | ""                           |
| credentials\_provider                           | Credential selection: `default`, `profile`, `assume_role`, or `web_identity`      | `default`                    |
| backoff.cancel\_delay                           | If the request gets canceled, how long cancellation should be delayed             | 0s                           |
| backoff.initial\_interval                       | The initial duration to wait before retrying the request on error                 | 50ms                         |
| backoff.max\_attempts                           | How many attempts should be done                                                  | 10 (0 means retry forever)   |
| backoff.max\_interval                           | Max duration between 2 calls when retrying                                        | 10s                          |
| backoff.max\_elapsed\_time                      | For how long the service should retry the request                                 | 10m (0m means retry forever) |
| credentials\_cache.expiry\_window               | The duration before cached credentials expire                                     | 5m                           |
| credentials\_cache.expiry\_window\_jitter\_frac | The fraction of the expiry window to use as jitter                                | 0.1                          |
| endpoint                                        | Which service endpoint should be called                                           | <http://localhost:4566>      |
| http\_client.timeout                            | After what duration the request should be canceled, if the server doesn't respond | 0s (no timeout)              |
| profile                                         | If defined, this aws profile will be used to fetch credentials                    | ""                           |
| region                                          | The region in use                                                                 | eu-central-1                 |

### Credentials provider selection[​](#credentials-provider-selection "Direct link to Credentials provider selection")

:::note Unreleased

Explicit `credentials_provider` selection is introduced by [Gosoline PR #1479](https://github.com/justtrackio/gosoline/pull/1479). Use a Gosoline version containing that change before configuring this setting.

:::

| Value                           | Behavior                                                                                                                                                                          |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `default` (also unset or empty) | Select configured `profile`, then configured static credentials when `credentials.access_key_id` is set, then configured `assume_role`, then the build-specific default provider. |
| `profile`                       | Require a nonblank `profile`. Use the AWS SDK's selected-profile resolution, including SSO and role settings defined by that profile.                                             |
| `assume_role`                   | Require a nonblank `assume_role`. Use STS AssumeRole with source credentials from the SDK default chain.                                                                          |
| `web_identity`                  | Require `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE`. Use only STS AssumeRoleWithWebIdentity, without credential fallback.                                                    |

Unknown selector values and missing required inputs return errors. Explicit selection ignores competing Gosoline settings, including inherited `profile`, `assume_role`, and static credentials. It does not reject or remove those settings.

The `default` provider supports local SSO/profiles and configured static credentials for LocalStack. In ordinary builds its final step uses the AWS SDK default credential chain. With the `integration` build tag, that step instead uses Gosoline's static test credentials. Explicit providers bypass those test credentials.

The selector follows the [normal client inheritance](#different-client-names). For example:

```
# All AWS clients:

cloud.aws.defaults.credentials_provider: web_identity



# All clients named geoip:

cloud.aws.defaults.clients.geoip.credentials_provider: web_identity



# Only the S3 client named geoip:

cloud.aws.s3.clients.geoip.credentials_provider: web_identity
```

These are alternative scopes; choose the scope needed by your application. A more specific `default` or empty string resets inherited provider selection. This can reactivate inherited profile or static credentials. An empty map does not clear inherited fields.

For explicit local profile selection:

```
cloud.aws.defaults.credentials_provider: profile

cloud.aws.defaults.profile: developer
```

Profiles are selected through `GetCredentialsOption`, which returns an SDK `WithSharedConfigProfile` load option. Direct `GetCredentialsProvider` calls with `credentials_provider: profile` return an error; use `GetCredentialsOption` or a service client factory instead.

#### Programmatic overrides[​](#programmatic-overrides "Direct link to Programmatic overrides")

Service-specific `ClientOption` callbacks can append AWS SDK load options:

```
import (

    awsConfig "github.com/aws/aws-sdk-go-v2/config"

    gosoS3 "github.com/justtrackio/gosoline/pkg/cloud/aws/s3"

)



client, err := gosoS3.NewClient(ctx, config, logger, "geoip",

    func(c *gosoS3.ClientConfig) {

        c.LoadOptions = append(c.LoadOptions,

            awsConfig.WithRegion("eu-west-1"),

        )

    },

)
```

`ClientConfig.LoadOptions` are applied last and can override the configured credentials provider. This is a deliberate programmatic override, not credential fallback. Required inputs for the configured provider are still validated before custom options apply. `ProvideClient` accepts the same callbacks, but caches clients by name; options apply only when the client is first created.

#### Web identity (IRSA)[​](#web-identity-irsa "Direct link to Web identity (IRSA)")

For a remote workload using an IRSA-injected role:

```
cloud:

  aws:

    defaults:

      credentials_provider: web_identity

      endpoint: ""
```

Provider selection does not change service endpoints. Clear Gosoline's localhost endpoint when connecting to AWS rather than LocalStack.

The role ARN and token-file path come only from `AWS_ROLE_ARN` and `AWS_WEB_IDENTITY_TOKEN_FILE`, typically injected into the pod by IRSA. `AWS_ROLE_SESSION_NAME` is optional; otherwise the SDK generates a session name. Every web-identity client in one process uses the same injected role and token. Client-level selection does not provide multiple IRSA identities or role chaining.

Without a programmatic provider override, ambient static credentials, profiles, container credentials, and node credentials cannot replace web identity. Token-file errors, invalid tokens, STS denial, and refresh failures return errors without credential fallback. STS bootstrap uses anonymous credentials because AssumeRoleWithWebIdentity needs no source credentials. Standard AWS region, endpoint, and transport configuration still applies; malformed shared configuration can still fail loading. The target service endpoint is not copied into STS.

Missing environment inputs fail client construction. Token reads and STS calls are lazy: successful client construction does not prove that IRSA or IAM permissions work. The SDK reads the token file again at each refresh, supporting projected token rotation. STS validates the token; Gosoline does not parse the JWT.

Clients use the SDK credentials cache, configured by `credentials_cache.expiry_window` (default `5m`) and `credentials_cache.expiry_window_jitter_frac` (default `0.1`). The expiry window advances refresh before the credentials expire; jitter varies that window. Refresh is request-driven, with no background refresh loop. Direct callers of the web-identity or AssumeRole provider must supply caching where needed; normal client factories handle it.

Provider selection is not an IAM policy or a sandbox for application code. Do not log credentials, JWTs, or STS request bodies. Downstream applications must upgrade Gosoline and opt into these settings. Service-account configuration, IAM permissions, and templates that require exported credentials are separate concerns. This setting cannot fix a template that fails before the application starts.

### Cloudwatch[​](#cloudwatch "Direct link to Cloudwatch")

Call

```
import(

    gosoCloudwatch "github.com/justtrackio/gosoline/pkg/cloud/aws/cloudwatch"

)



cloudwatchClient, err := gosoCloudwatch.ProvideClient(ctx, config, logger, "default")

if err != nil {

    return err

}
```

to get the default cloudwatch client. You don't have to provide any config if you want to go with the default settings. The default settings are:

```
cloud:

    aws:

        cloudwatch:

            clients:

                default:

                    assume_role: ""

                    credentials_provider: default

                    backoff:

                        cancel_delay: 0s

                        initial_interval: 50ms

                        max_attempts: 10

                        max_elapsed_time: 10m0s

                        max_interval: 10s

                    credentials:

                        access_key_id: ""

                        secret_access_key: ""

                        session_token: ""

                    credentials_cache:

                        expiry_window: 5m

                        expiry_window_jitter_frac: 0.1

                    endpoint: http://localhost:4566

                    http_client:

                        timeout: 0s

                    profile: ""

                    region: eu-central-1
```

These are the default values which are used if you don't provide any config by yourself.

In ordinary builds, empty credentials leave credential resolution to the AWS SDK's default chain. The `integration` build tag supplies test credentials instead. Set `endpoint: ""` when using AWS endpoints rather than LocalStack. See the [released client settings](https://github.com/justtrackio/gosoline/blob/v0.68.3/pkg/cloud/aws/awsv2.go) and [credential selection](https://github.com/justtrackio/gosoline/blob/v0.68.3/pkg/cloud/aws/credentials.go).

### Different Client Names[​](#different-client-names "Direct link to Different Client Names")

You can specify different client names to customize specific fields for a particular client while inheriting the rest of the configuration. For example:

```
cloud:

  aws:

    dynamodb:

      clients:

        someClientName:

          naming:

            table_pattern: "{app.namespace}-{name}"
```

The configuration for a specific client name (e.g., `someClientName`) is resolved by merging settings in the following order of precedence:

1. **Client-specific settings for the given service** (e.g., `cloud.aws.dynamodb.clients.someClientName`)
2. **Service-wide default settings for the given service** (e.g., `cloud.aws.dynamodb.clients.default`)
3. **Client-specific settings from the defaults** (e.g., `cloud.aws.defaults.clients.someClientName`)
4. **Global defaults for all clients** (e.g., `cloud.aws.defaults.clients.default`)
5. **Global defaults for all AWS clients** (e.g., `cloud.aws.defaults`)

For example, if you specify:

```
cloud:

  aws:

    defaults:

      region: "eu-west-1"

      credentials:

        access_key_id: "default-access-key"

        secret_access_key: "default-secret"

      clients:

        default:

          region: "eu-west-2"

        clientWithoutEnvInName:

          backoff:

            type: infinite

    dynamodb:

      clients:

        default:

          region: "eu-central-1"

          naming:

            table_pattern: "{app.namespace}-{name}"

        clientWithoutEnvInName:

          naming:

            table_pattern: "{app.tags.group}-{name}"

    sqs:

      clients:

        clientWithoutEnvInName:

          naming:

            queue_pattern: "{app.tags.group}-{queueId}"
```

Then, the dynamodb client `clientWithoutEnvInName` will use:

* **`region`**: `eu-central-1` (from `cloud.aws.dynamodb.clients.default` since `region` is not explicitly set for `clientWithoutEnvInName`).
* **`naming.table_pattern`**: `{app.tags.group}-{name}` (from `cloud.aws.dynamodb.clients.clientWithoutEnvInName`).
* **`credentials`**: `default-access-key` and `default-secret` (from `cloud.aws.defaults`).
* **`backoff.type`**: `infinite` (from `cloud.aws.defaults.clients.clientWithoutEnvInName`).

The sqs client `clientWithoutEnvInName` will use:

* **`region`**: `eu-west-2` (from `cloud.aws.defaults.clients.default` since `region` is not explicitly set for `clientWithoutEnvInName`).
* **`naming.queue_pattern`**: `{app.tags.group}-{queueId}` (from `cloud.aws.sqs.clients.clientWithoutEnvInName`).
* **`credentials`**: `default-access-key` and `default-secret` (from `cloud.aws.defaults`).
* **`backoff.type`**: `infinite` (from `cloud.aws.defaults.clients.clientWithoutEnvInName`).

### Full reference[​](#full-reference "Direct link to Full reference")

```
cloud:

  aws:

    defaults:

      assume_role: "arn:aws:iam::123456789012:role/gosoline-test-role"

      credentials_provider: default

      credentials:

        access_key_id: "justtrack"

        secret_access_key: "justtrack"

        session_token: "justtrack"

      credentials_cache:

        expiry_window: 5m

        expiry_window_jitter_frac: 0.1

      profile: "sdlc-dev-account"

      endpoint: "http://localhost:4566"

      region: "eu-central-1"

    cloudwatch:

      clients:

        default:

          assume_role: "arn:aws:iam::123456789012:role/gosoline-test-role"

          credentials_provider: default

          credentials:

            access_key_id: "justtrack"

            secret_access_key: "justtrack"

            session_token: "justtrack"

          profile: "sdlc-dev-account"

          endpoint: "http://localhost:4566"

          region: "eu-central-1"

          http_client:

            timeout: 0s

          backoff:

            cancel_delay: 1s

            initial_interval: 50ms

            max_attempts: 10

            max_elapsed_time: 15m0s

            max_interval: 10s

    dynamodb:

      clients:

        default:

          naming:

            table_pattern: "{app.namespace}-{name}"

    kinesis:

      clients:

        default:

          credentials:

            access_key_id: "*******************"

            secret_access_key: "****************************************"

            session_token: "********************************************************************"

    s3:

      clients:

        default:

          usePathStyle: false

          endpoint: "https://s3.eu-central-1.amazonaws.com"

    sqs:

      clients:

        default:

          naming:

            queue_pattern: "{app.namespace}-{queueId}"
```

## Kinesis components[​](#kinesis-components "Direct link to Kinesis components")

The Kinesis package's reader, writer, and active consumer API have separate metric references:

* [Kinesis shard reader](/docs/pr-11/reference/package-cloud_aws_kinesis-reader/.md)
* [Kinesis RecordWriter](/docs/pr-11/reference/package-cloud_aws_kinesis-writer/.md)
* [Kinsumer](/docs/pr-11/reference/package-kinsumer/.md)
