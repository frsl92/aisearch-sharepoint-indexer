# Configuration reference

[Back to README](../README.md)

Copy `config_files/.env.example` to `config_files/.dev.env`, `.qa.env` or
`.prd.env`. Local deployment imports the chosen file with
`azd --environment dev env set --file .\config_files\.dev.env`.
GitHub Actions imports the matching file automatically.
Files use dotenv `NAME="value"` syntax, not shell scripts.

These environment files are intended for Git and must contain only non-secret
settings. Subscription, tenant and client IDs are identifiers, not credentials.
Review site URLs and all configuration against your organization's disclosure
policy before committing. Never commit client secrets, API keys, tokens, or
azd's generated `.azure/` directory.

For CI, put `SHAREPOINT_APPLICATION_SECRET`, if needed instead of federation,
in the matching GitHub environment's **secrets**, not its committed file.
Locally, keep secrets in a Git-ignored `*.local.env` file and import it after
the non-secret file. Avoid `azd env get-values` in shared logs: it prints secrets.
The default managed-identity flow needs no keys or client secrets.

## Azure resources and pipeline

| Variable | Description |
| --- | --- |
| `AZURE_SUBSCRIPTION_ID` | Required subscription GUID where resources are created. |
| `AZURE_RESOURCE_GROUP` | Blank uses `rg-<AZURE_ENV_NAME>`. Use a distinct group per environment. |
| `AZURE_LOCATION` | Required Search region. Foundry uses it unless overridden. |
| `DEPLOYMENT_TYPE` | `no_embedding`, `image_embeddings`, `text_embeddings` (default), or `all_embeddings`. |
| `AZURE_OPENAI_DEPLOYMENT` | Deployment name, not model selector; default `text-embedding-3-large`. Created in every mode. |
| `EMBEDDING_MODEL_VERSION` | Model version, default `1`; verify regional availability. |
| `EMBEDDING_CAPACITY` | Positive model quota capacity units, not raw tokens/minute. Bicep defaults to `1`; example requests `20`. |
| `SEARCH_SKU` | `basic` (default), `standard`, `standard2`, `standard3`, or `serverless`. Availability varies by region/subscription. |
| `SEARCH_SEMANTIC_SEARCH` | `disabled`, `free`, or `standard` (example and parameter-file default). Availability and limits depend on SKU. |
| `SEARCH_INDEX_NAME` | Required for Search setup. Base name; deployment-type suffix is appended. Example: `sharepoint-rag-text-embeddings`. Lowercase letters, digits and hyphens; avoid consecutive hyphens. |
| `INDEXER_SCHEDULE` | `PT<n>H<n>M`, e.g. `PT15M`, `PT1H`, `PT24H`; 5 minutes to 24 hours. Explicitly blank disables scheduling, not manual runs. |

| Pipeline mode | Result |
| --- | --- |
| `no_embedding` | Extracted text and metadata; no vectors or skillset. |
| `image_embeddings` | OCR-enriched text and 1,024-dimension image vectors using Vision. |
| `text_embeddings` | Text chunks and 3,072-dimension OpenAI vectors; no OCR. |
| `all_embeddings` | OCR-enriched text, text vectors and image vectors. |

Image modes use the same multi-service Foundry account
(`Microsoft.CognitiveServices/accounts`, kind `AIServices`, SKU `S0`) as
OpenAI. No extra classic Cognitive Services account is needed. Search's
system-assigned identity receives **Cognitive Services User** for OCR/Vision
and **Cognitive Services OpenAI User** for embeddings on that account.
The skillset uses the Search identity for billing.
Check [Vision multimodal availability](https://learn.microsoft.com/azure/search/vector-search-vectorizer-ai-services-vision).

Changing pipeline type creates separately named Search objects; it does not
delete or stop the old pipeline. Old schedules and charges can continue.

## SharePoint and post-provision

| Variable | Description |
| --- | --- |
| `SHAREPOINT_TENANT_ID` | SharePoint tenant GUID. Federation requires the same tenant as Search. |
| `SHAREPOINT_SITE_URL` | Site URL, e.g. `https://contoso.sharepoint.com/sites/DocumentHub`. |
| `SHAREPOINT_APPLICATION_ID` | Ingestion app's client/application GUID, not Search identity client ID. |
| `SHAREPOINT_LIBRARY_URL` | Optional library URL within the site. Blank selects the default library. |
| `SHAREPOINT_APPLICATION_SECRET` | Optional app secret instead of federation. Use protected secret storage; never commit. Disable federation setup when set. |
| `CONFIGURE_SHAREPOINT_FEDERATION` | `true` creates/reuses/updates the app trust; `false` skips. Omitted defaults to `false`. |
| `CONFIGURE_SEARCH_PIPELINE` | `true` verifies authentication and creates/updates Search objects; `false` skips. Omitted defaults to `true`. |

The example explicitly sets **both flags to `false`** for an infrastructure-only
first run. Use only `true` or `false`.

| Desired result | Federation flag | Search pipeline flag |
| --- | --- | --- |
| Infrastructure, federation and Search objects | `true` | `true` |
| Infrastructure and federation only | `true` | `false` |
| Infrastructure and Search objects using an existing trust | `false` | `true` |
| Infrastructure only | `false` | `false` |

With an app secret, keep federation `false`; Search setup can be `true`
without a federated trust or its Graph preflight. The ingestion app still
needs its permissions and admin consent.

## Optional infrastructure and naming overrides

| Variable | Description |
| --- | --- |
| `FOUNDRY_LOCATION` | Blank uses `AZURE_LOCATION`; check model/Vision availability. |
| `AZURE_TENANT_ID` | Authentication tenant GUID; also emitted as a deployment output. GitHub Actions uses its environment variable instead of a file override. |
| `AZURE_PRINCIPAL_TYPE` | `User` locally by default. GitHub Actions forces `ServicePrincipal`. |
| `SEARCH_REPLICA_COUNT` | Dedicated Search replicas, default `1`, subject to SKU limits. Ignored for serverless. |
| `SEARCH_PARTITION_COUNT` | `1`, `2`, `3`, `4`, `6`, or `12`, subject to SKU/region limits; default `1`. Ignored for serverless. |
| `EMBEDDING_SKU` | Default `Standard`; verify model and region quota. |
| `SEARCH_DATASOURCE_NAME` | Optional data source base name. |
| `SEARCH_SKILLSET_NAME` | Optional skillset base name. |
| `SEARCH_INDEXER_NAME` | Optional indexer base name. All three receive the deployment-type suffix; otherwise derived from the index name. |

## Optional key authentication

Search accepts both API keys and Entra tokens; the hooks still use Entra by
default. Keys take precedence when set. **Foundry disables local/key
authentication**, so leave AI keys unset for resources created by this project.
Only use them with separately configured existing AI resources.

| Secret variable | Connection |
| --- | --- |
| `SEARCH_ADMIN_KEY` | Python to Search; requires an admin key, not a query key. |
| `AZURE_OPENAI_KEY` | Search to embedding skill/vectorizer. |
| `AZURE_AI_SERVICES_KEY` | Search to OCR/Vision skills and image vectorizer. |

Never put these keys in committed configuration. The workflow does not import
AI or Search keys; its setup hooks use Entra.

## Generated values and CI identity

Normally these are populated by azd, Bicep or the hooks:

| Variable | Meaning |
| --- | --- |
| `AZURE_ENV_NAME` | Selected azd environment, resource tag and default resource-group suffix. Actions forces the selected GitHub environment name. |
| `AZURE_PRINCIPAL_ID` | Object ID of the provisioning user or service principal. Actions requires the deployment service principal's object ID as a GitHub environment variable. |
| `AZURE_SEARCH_SERVICE_NAME` | Provisioned Search service name. |
| `SEARCH_ENDPOINT` | Provisioned Search endpoint. |
| `SEARCH_IDENTITY_PRINCIPAL_ID` | Search system-assigned identity object ID; the SharePoint federation subject. |
| `SEARCH_IDENTITY_CLIENT_ID` | Search identity application/client ID. Either post-provision stage resolves/saves it after trust verification, replacing stale values after recreation. |
| `AZURE_AI_ACCOUNT_NAME` | Provisioned Foundry account name. |
| `AZURE_OPENAI_ENDPOINT` | Foundry endpoint used for text embeddings. |
| `AZURE_AI_SERVICES_ENDPOINT` | Multi-service endpoint used for Vision/OCR. |

`AZURE_RESOURCE_GROUP`, `AZURE_TENANT_ID`, `AZURE_OPENAI_DEPLOYMENT` and
`DEPLOYMENT_TYPE` are also deployment outputs. Do not copy generated IDs or
endpoints between environments.

`AZURE_CLIENT_ID` is the deployment app's client ID for GitHub OIDC, configured
as a GitHub environment variable, not the SharePoint app ID. See
[deployment identity setup](azure-deployment.md).
