# Azure deployment identity and GitHub Actions

[Back to README](../README.md)

The manual workflow deploys with **GitHub Actions OpenID Connect (OIDC)** to
a Microsoft Entra app/service principal. This is not a GitHub App installation
and needs no Azure client secret.

Keep the two app registrations separate:

| Identity | Purpose |
| --- | --- |
| Deployment app | GitHub job provisions Azure resources and runs setup hooks through `azd`. GitHub is its federated issuer. |
| SharePoint ingestion app | Search reads SharePoint content. Search's managed identity is its federated subject. See [SharePoint setup](sharepoint-setup.md). |

## 1. Create a deployment app

In the Azure subscription's tenant, use **Entra ID > App registrations >
New registration**. Create a single-tenant app (for example
`sharepoint-search-deployer-dev`), with no redirect URI and no client secret.
Record its **Application (client) ID** and **Directory (tenant) ID**.

The tenant must permit app registration, or an authorized administrator must
create it. Azure RBAC permissions and Entra app administration are separate.

Ensure an enterprise application (service principal) exists for the app. In
**Entra ID > Enterprise applications**, find the app and record that object's
**Object ID**. This is `AZURE_PRINCIPAL_ID`, **not** the app registration's
object ID and not its client ID. An authorized administrator can also use:

```powershell
az login --tenant <tenant-id>
az ad sp create --id <application-client-id>
az ad sp show --id <application-client-id> --query id --output tsv
```

Skip `az ad sp create` if the service principal already exists. Prefer a
separate deployment app per environment, especially production.

## 2. Grant Azure deployment roles

On the target subscription's **Access control (IAM)**, assign the deployment
service principal:

- **Contributor** to create subscription deployments, resource groups and
  resources.
- **Role Based Access Control Administrator** to create the role assignments
  declared by Bicep.

An administrator with role-assignment write access must perform this bootstrap.
These are powerful subscription-wide permissions; use a dedicated subscription
or an appropriately constrained custom role/role-assignment condition when
your organization requires tighter scope. A resource-group-only Contributor
assignment does not cover this template's subscription-level deployment and
resource-group creation.

Register `Microsoft.Search` and `Microsoft.CognitiveServices` before the first
deployment. There is no Search serverless preview feature-registration step.

## 3. Create and protect the GitHub environment

In your repository, go to **Settings > Environments > New environment** and
create `dev`. Names used by this workflow must start with a lowercase letter,
contain only lowercase letters, digits or hyphens, and be 1-32 characters.

Set these **environment variables**:

| Variable | Value |
| --- | --- |
| `AZURE_CLIENT_ID` | Deployment app's application/client ID. |
| `AZURE_TENANT_ID` | Deployment app and subscription tenant ID. |
| `AZURE_PRINCIPAL_ID` | Deployment enterprise application's service principal object ID. |

The subscription and location stay in `config_files/.dev.env`; they do not
need to be duplicated in GitHub variables. Do not put an Azure client secret
in GitHub. If using the optional SharePoint secret-based flow, put
`SHAREPOINT_APPLICATION_SECRET` in this environment's **secrets**.

Configure deployment branch/tag restrictions, for example allowing only
`main`. Add required reviewers where supported, especially for `prd`.
The workflow can be dispatched against a chosen ref, so restrict which refs
may access each environment. Protect changes to the workflow and environment
files through branch protection and code review.

## 4. Add GitHub federation to the deployment app

On the **deployment app registration**, open **Certificates & secrets >
Federated credentials > Add credential**. Choose **GitHub Actions deploying
Azure resources**, fill in your organization/user and repository, choose
entity type **Environment**, and enter `dev`.

The trust must have these exact values (substitute your repository):

| Field | Value |
| --- | --- |
| Name | `github-dev` (or another unique credential name). |
| Issuer | `https://token.actions.githubusercontent.com` |
| Subject | `repo:OWNER/REPOSITORY:environment:dev` |
| Audience | `api://AzureADTokenExchange` |

For this repository the default subject is
`repo:frsl92/aisearch-sharepoint-indexer:environment:dev`.
Use your fork's owner/repository if deploying from a fork. Match case exactly.
This assumes GitHub's default OIDC subject format; a customized organization
or repository subject template needs a corresponding trust.
Do not use a branch subject (`ref:refs/heads/main`): this job declares a GitHub
environment, so its token uses an **environment subject**.

For CLI-based setup, an app owner/authorized administrator can create a
local `github-dev-federation.json` containing:

```json
{
  "name": "github-dev",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:OWNER/REPOSITORY:environment:dev",
  "audiences": ["api://AzureADTokenExchange"]
}
```

Then run:

```powershell
az ad app federated-credential create --id <deployment-application-client-id> --parameters github-dev-federation.json
```

This configures trust only; it does not grant Azure roles.
Repeat the GitHub environment, app/roles and trust setup for `qa` and `prd`
with matching subjects.

## 5. Decide whether CI should configure SharePoint

For infrastructure only, leave both setup flags `false`. The deployment app
needs **no Microsoft Graph API application permissions** for that path because
the workflow supplies its service principal object ID explicitly.

If `CONFIGURE_SEARCH_PIPELINE=true` with SharePoint federation, the hooks
read the Search service principal and list the ingestion app's federated
credentials. The deployment app needs Microsoft Graph **application**
`Application.Read.All` with admin consent for this read-only path.

If `CONFIGURE_SHAREPOINT_FEDERATION=true`, a documented alternative is Graph
**application** `Application.ReadWrite.OwnedBy`, admin-consented, with the
**deployment service principal added as an owner of the SharePoint ingestion
application object**. It allows credential writes on owned apps and the
identity reads used by the hooks. Adding the human deployer as an owner is
not sufficient for app-only CI. An authorized administrator can set ownership:

```powershell
az ad app owner add --id <sharepoint-application-client-id> --owner-object-id <deployment-service-principal-object-id>
```

App ownership and this permission allow more than federated-credential
changes. Review with your administrator; avoid broad
`Application.ReadWrite.All` unless justified. Admin consent for Graph
application permissions requires an appropriately privileged Entra
administrator (not merely Azure subscription Owner).

Alternatively, have an administrator establish the SharePoint trust manually,
then run CI with federation setup disabled and read-only Graph access.
See [SharePoint permissions and manual setup](sharepoint-setup.md).
The ingestion app's `Files.Read.All` / `Sites.Read.All` permissions do not
belong on the deployment app.

## 6. Commit configuration and run

1. Copy `config_files/.env.example` to `config_files/.dev.env`, replace the
   required placeholders and choose the setup flags. Remove unused placeholder
   SharePoint values for infrastructure-only deployment if desired. Keep
   secrets and generated resource IDs out of this file.
2. Commit/push the workflow and reviewed file. The workflow must exist on the
   default branch to appear for manual dispatch.
3. Open **Actions > Deploy Azure resources > Run workflow**, select the
   intended ref and environment `dev`, and approve deployment if required.

The workflow validates the selection, signs **azd** in using OIDC, creates
a fresh runner-local azd environment, imports `.dev.env`, then provisions
resources and runs enabled hooks. It forces the selected name and deployment
identity (`ServicePrincipal`) after import. It does not call `azd deploy`,
print the environment, or upload `.azure/` state/secrets.
Repeated runs target the same deterministic resource names when subscription
and resource-group settings are unchanged. Keep those settings stable to
update existing resources; changing them can create a new deployment.

Runs for the same environment are serialized and do not cancel an in-progress
deployment. Different environments may run concurrently, so give each a
separate resource group. Keep shared-ingestion-app credential changes
coordinated when multiple environments use the same app.

## Troubleshooting

| Failure | Check |
| --- | --- |
| Missing config or identity variable | File is committed on the selected ref and all three GitHub environment variables are set. |
| No matching federated credential | Issuer, audience, owner/repository, case and environment subject match; allow time for Entra propagation. |
| Azure role-assignment authorization failure | Deployment service principal has role-assignment write permission at the needed scope. |
| Graph 403 | Deployment app has the correct application permissions/admin consent and, for OwnedBy writes, owns the ingestion application. Azure Contributor is insufficient. |
| Search 403 just after creation | RBAC propagation can take time; the hook retries. Confirm the deployment principal has Search Service Contributor. |
| Indexer fails after provisioning | Inspect indexer execution history; successful resource creation does not establish SharePoint/model connectivity. |

References: [azd GitHub Actions](https://learn.microsoft.com/azure/developer/azure-developer-cli/pipeline-github-actions),
[Azure OIDC setup](https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect),
[GitHub OIDC security](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure).
