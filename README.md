# SharePoint indexing with Azure AI Search

Provision Azure AI Search, a Microsoft Foundry resource and a
`text-embedding-3-large` deployment, then optionally configure a SharePoint
indexing pipeline. Choose extracted text, text embeddings, image embeddings,
or both.

Deploy locally with Azure Developer CLI (`azd`), or manually from GitHub Actions
by selecting an environment. Both use `config_files/.<environment>.env`.
`azd provision` creates infrastructure and runs the enabled setup hooks;
there is no application to deploy and no need to run `azd deploy`.

> **Data access:** the SharePoint indexer is a preview. This project does not
> copy or enforce SharePoint document permissions: anyone allowed to query
> the index can retrieve its indexed content. Review access, costs, networking
> and preview limitations before using real data. Search supports both Entra
> authentication and API keys; protect admin keys and use query keys for
> read-only clients. Foundry and the default setup hooks use Entra authentication.

## Prerequisites for local deployment

- An Azure subscription and permission to create subscription deployments,
  resource groups, resources and role assignments. **Contributor** plus
  **Role Based Access Control Administrator** at subscription scope is one
  practical combination.
- [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) and
  [Azure Developer CLI](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
  Use a recent `azd` supporting `azd env set --file` and `azd hooks run`.
- [Python 3.11+](https://www.python.org/downloads/) and
  [uv](https://docs.astral.sh/uv/getting-started/installation/).
- PowerShell 7 on Windows, or a POSIX shell on Linux/macOS. Examples below use
  PowerShell from the repository root.
- Register the `Microsoft.Search` and `Microsoft.CognitiveServices` resource
  providers. Check regional availability and quota for Search, the embedding
  model and, for image modes, Vision/OCR. Azure charges apply.
- For SharePoint ingestion, complete the
  [indexer preview registration](https://aka.ms/azure-cognitive-search/indexer-preview)
  and [SharePoint app setup](docs/sharepoint-setup.md).
  Search serverless does not need the former preview feature-registration hook.

## Quick start

1. Copy the example **only if the destination does not already exist**:

   ```powershell
   Copy-Item .\config_files\.env.example .\config_files\.dev.env
   ```

   Edit `.dev.env`: set the subscription, Azure region and desired settings.
   The example leaves both post-provision flags `false` for an infrastructure-only
   first run. Set the SharePoint values and enable those flags only after
   completing [SharePoint setup](docs/sharepoint-setup.md).
   Environment files may be committed, but **must contain no secrets or keys**.

2. Sign in, import the file and provision:

   ```powershell
   az login --use-device-code
   azd auth login --use-device-code
   azd env new dev
   azd --environment dev env set --file .\config_files\.dev.env
   azd --environment dev provision
   ```

   Choose the intended tenant/subscription. `az` and `azd` have separate
   sign-ins; the hooks use the **azd** identity. If the azd environment already
   exists, skip `azd env new`. Re-import the file after changing its settings;
   `azd provision` does not load it automatically.

3. If Search setup was enabled, open **Search service > Indexers** in the Azure
   portal and inspect execution history. Creating Search objects does not
   prove indexing succeeded; role assignments and federation can take time
   to propagate.

Repeat with `.qa.env` / environment `qa` or `.prd.env` / environment `prd`.
Use a distinct resource group for each environment. Existing `.env.dev` files
still work with explicit local imports, but rename reviewed, non-secret files
to `.dev.env` for GitHub Actions; the old naming pattern remains Git-ignored.

## Deploy from GitHub Actions

Follow [Azure deployment identity and GitHub OIDC setup](docs/azure-deployment.md)
once. Commit the reviewed `config_files/.dev.env`, create the matching GitHub
environment, then select **Actions > Deploy Azure resources > Run workflow**
and choose `dev`. The workflow uses that file and short-lived federated
credentials, not an Azure client secret.

## Guides

- [Configuration reference](docs/configuration.md): all variables, pipeline
  modes, generated outputs and secret handling.
- [SharePoint app and federation](docs/sharepoint-setup.md): app registration,
  Graph permissions, admin consent and the administrator-assisted workflow.
- [Azure deployment and GitHub Actions](docs/azure-deployment.md): deployment
  app registration, Azure roles, OIDC trust and environment protection.
- [Operations](docs/operations.md): hooks, indexing checks, existing resources,
  API keys and cleanup.
