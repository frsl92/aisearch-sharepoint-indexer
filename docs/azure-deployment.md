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
The portal creates the app registration and its enterprise application
(service principal) in that tenant. You do not need to create a second app or
run `az ad sp create`.

The tenant must permit app registration, or an authorized administrator must
create it. Azure RBAC permissions and Entra app administration are separate.

Record the **Application (client) ID** and **Directory (tenant) ID** from the
app registration's **Overview** page. Then open **Entra ID > Enterprise
applications**, select the matching app, and record its **Object ID**. That is
the service principal object ID (`AZURE_PRINCIPAL_ID`), not the app
registration's object ID and not its client ID. The three IDs are used
differently:

| GitHub environment variable | Copy from |
| --- | --- |
| `AZURE_CLIENT_ID` | App registration **Overview > Application (client) ID** |
| `AZURE_TENANT_ID` | App registration **Overview > Directory (tenant) ID** |
| `AZURE_PRINCIPAL_ID` | Matching enterprise application **Overview > Object ID** |

If the matching enterprise application is missing, ask an Entra administrator
to check the tenant and create its service principal for the app. Prefer a
separate deployment app per environment, especially production.

## 2. Grant Azure deployment roles

On the target subscription's **Access control (IAM)**, assign the deployment
service principal:

- **Contributor** to create subscription deployments, resource groups and
  resources.
- **User Access Administrator** to create the role assignments
  declared by Bicep.

An administrator with role-assignment write access must perform this bootstrap.
User Access Administrator grants broader authorization-management permissions
than Role Based Access Control Administrator. These are powerful
subscription-wide permissions; use a dedicated subscription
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
Azure resources**. The steps below match the portal's **Connect your GitHub
account** form.

### Find the numeric GitHub IDs

The portal asks for both names and numeric IDs. These are **GitHub IDs**, not
the Entra client, tenant or service principal IDs from section 1. Despite the
portal's **Organization** label, a personal account such as `frsl92` is also
a valid repository owner.

With [GitHub CLI](https://cli.github.com/) installed and signed in
(`gh auth login`), run:

```powershell
# Account/owner ID: 56741179
gh api users/frsl92 --jq '.id'

# Repository ID: 1436973126
gh api repos/frsl92/aisearch-sharepoint-indexer --jq '.id'
```

Replace the account and repository names if using a fork. For an
organization-owned repository, you can obtain the owner's numeric ID with
`gh api orgs/ORGANIZATION --jq '.id'`.

Alternatively, open these URLs in a browser and find the **top-level `id`**
field, not `node_id` or a nested object's ID:

- Account: <https://api.github.com/users/frsl92>
- Repository: <https://api.github.com/repos/frsl92/aisearch-sharepoint-indexer>

The normal GitHub website does not prominently display these numeric IDs.
Browser API access works for public repositories; for private repositories,
use the authenticated CLI with access to that repository.

### Fill in the Azure portal form

For this repository's `dev` environment, enter:

| Portal field | Value |
| --- | --- |
| Issuer | `https://token.actions.githubusercontent.com` |
| Organization | `frsl92` |
| Organization ID | `56741179` (numeric account/owner ID, not the name `frsl92`). |
| Repository | `aisearch-sharepoint-indexer` (repository name only). |
| Repository ID | `1436973126` |
| Entity type | **Environment** |
| Environment name | `dev` (shown after choosing the entity type; must match the GitHub environment). |
| Subject identifier | Generated by the portal; verify it against the subject below. |
| Name | `github-dev` (a unique credential name on this app). |
| Audience | `api://AzureADTokenExchange` |

The expected **Subject identifier** for this repository is:

```text
repo:frsl92@56741179/aisearch-sharepoint-indexer@1436973126:environment:dev
```

Save the credential after checking the generated subject and audience. These
are trust settings, not secrets; creating the credential does not grant Azure
deployment roles.

### Verify the subject format

This repository uses GitHub's **immutable OIDC subject format**, which includes
both numeric IDs. Do not remove the `@56741179` and `@1436973126` segments.
You can inspect the repository's settings without changing them:

```powershell
gh api repos/frsl92/aisearch-sharepoint-indexer/actions/oidc/customization/sub
```

For this repository, the response includes `use_immutable_subject: true` and
this `sub_claim_prefix`:

```text
repo:frsl92@56741179/aisearch-sharepoint-indexer@1436973126
```

For the default environment-based subject, append `:environment:dev` to that
prefix. Access to the settings endpoint requires appropriate repository
permissions.

GitHub repositories created after July 15, 2026 use immutable subjects by
default; older repositories can opt in, and renames/transfers after that date
also adopt the new format. A repository still using the legacy format instead
has a subject such as `repo:OWNER/REPOSITORY:environment:dev`. Check the target
repository rather than copying the legacy format from an older example.

Match owner/repository names and environment case exactly. If the repository
uses a customized subject template, the trust must match the actual `sub`
produced by that template, not assume the default examples apply.
Do not use a branch subject (`ref:refs/heads/main`): this job declares a GitHub
environment, so its token uses an **environment subject**.

### Optional: create the credential with Azure CLI instead

Use this **instead of** creating the same credential in the portal. An app
owner/authorized administrator can create a local `github-dev-federation.json`
containing the following for this repository:

```json
{
  "name": "github-dev",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:frsl92@56741179/aisearch-sharepoint-indexer@1436973126:environment:dev",
  "audiences": ["api://AzureADTokenExchange"]
}
```

For a fork or another repository, replace the subject with its verified value.
Then run:

```powershell
az ad app federated-credential create --id <deployment-application-client-id> --parameters github-dev-federation.json
```

Here `--id` identifies the **existing deployment app registration** from
section 1. This command adds a trust credential; it does not create another
app registration.

### Deploy multiple environments with one app

If one deployment app serves `dev`, `qa` and `prd`, create a separate federated
credential on that same app for each environment. Keep the GitHub owner and
repository IDs unchanged; change the environment suffix and credential name,
for example `:environment:qa` / `github-qa` and
`:environment:prd` / `github-prd`. Reuse the same three Entra identity variables
for those environments, or define them once under **Repository Settings >
Secrets and variables > Actions > Variables**. Environment-level variables
override repository-level variables with the same name.

All credentials authenticate as the **same Azure principal**, with its combined
permissions across environments. A `dev` job could therefore access production
resources if the shared principal has that access; production environment
approvals alone do not provide Azure-side isolation. Prefer a separate
production app when you need that boundary. Give each app deployment roles
on its target subscription(s) and create the matching GitHub environments.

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
not sufficient for app-only CI.

An Entra administrator or other authorized operator can add the owner with
Azure CLI. This is a one-time setup step; run it in PowerShell from a machine
with Azure CLI installed. First get these values:

- The **tenant ID** where both app registrations live.
- The **SharePoint ingestion app's Application (client) ID**. This is the
  app whose owners you are changing; it becomes `--id` in the final command.
- The **deployment app's Application (client) ID**. Use this to look up its
  service principal; do not use its app-registration Object ID.

Replace the example values below with those IDs, then sign in to the tenant
where the apps are registered:

```powershell
$tenantId = "<tenant-id>"
$sharePointAppClientId = "<sharepoint-ingestion-app-client-id>"
$deploymentAppClientId = "<deployment-app-client-id>"

az login --tenant $tenantId
```

Look up the deployment app's **service principal Object ID** (also called its
principal/object ID). The lookup takes the deployment app's client ID and
returns the directory object's `id`:

```powershell
$deploymentSpObjectId = az ad sp show `
  --id $deploymentAppClientId `
  --query id `
  --output tsv

if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($deploymentSpObjectId)) {
  throw "Could not find the deployment app's service principal in this tenant."
}

Write-Host "Deployment service principal Object ID: $deploymentSpObjectId"
```

If the lookup cannot find the service principal, first confirm `az account
show --query tenantId --output tsv` returns the intended tenant and ask an
administrator to check **Enterprise applications**. Do not substitute the
deployment app registration's Object ID.

Now add that service principal as an owner of the SharePoint app. Here,
`--id` is the **SharePoint app's client ID**; `--owner-object-id` is the
**deployment service principal's Object ID** returned by the lookup:

```powershell
az ad app owner add `
  --id $sharePointAppClientId `
  --owner-object-id $deploymentSpObjectId

if ($LASTEXITCODE -ne 0) {
  throw "Failed to add the deployment service principal as a SharePoint app owner."
}
```

Verify that the deployment service principal appears in the SharePoint app's
owner list:

```powershell
az ad app owner list `
  --id $sharePointAppClientId `
  --query "[].{displayName:displayName,id:id}" `
  --output table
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
| No matching federated credential | Check issuer, audience and the exact environment subject, including numeric owner/repository IDs for immutable subjects. Verify the target repository's OIDC settings and allow time for Entra propagation. |
| SharePoint credential was created but the Search stage cannot see it | Verification retries missing credentials up to 10 times, 30 seconds apart. If it still fails, confirm the ingestion app and Search identity match and retry the post-provision hook; see [SharePoint propagation handling](sharepoint-setup.md#re-runs-and-recreated-search-identities). This is separate from the GitHub OIDC trust. |
| Azure role-assignment authorization failure | Deployment service principal has role-assignment write permission at the needed scope. |
| Graph 403 | Deployment app has the correct application permissions/admin consent and, for OwnedBy writes, owns the ingestion application. Azure Contributor is insufficient. |
| Search 403 just after creation | RBAC propagation can take time; the hook retries. Confirm the deployment principal has Search Service Contributor. |
| Indexer fails after provisioning | Inspect indexer execution history; successful resource creation does not establish SharePoint/model connectivity. |

References: [azd GitHub Actions](https://learn.microsoft.com/azure/developer/azure-developer-cli/pipeline-github-actions),
[Azure OIDC setup](https://learn.microsoft.com/azure/developer/github/connect-from-azure-openid-connect),
[GitHub OIDC security](https://docs.github.com/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-azure),
[GitHub OIDC subject reference](https://docs.github.com/actions/reference/security/oidc).
