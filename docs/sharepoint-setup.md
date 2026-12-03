# SharePoint app registration and Search federation

[Back to README](../README.md)

This is the **ingestion app**, not the
[GitHub deployment app](azure-deployment.md). It authorizes Search to read
SharePoint content. Bicep does not create it or grant Graph permissions.
Complete the [SharePoint indexer preview registration](https://aka.ms/azure-cognitive-search/indexer-preview)
and review Microsoft's
[current indexer requirements](https://learn.microsoft.com/azure/search/search-how-to-index-sharepoint-online).
This project indexes document libraries without document ACL enforcement.

## 1. Register the ingestion app

Reuse a suitable existing app or, in the SharePoint tenant:

1. Open **Entra ID > App registrations > New registration** in the
   [Entra admin center](https://entra.microsoft.com/).
2. Choose a name and **Single tenant only**; no redirect URI is needed for
   this app-only flow.
3. Copy **Application (client) ID** to `SHAREPOINT_APPLICATION_ID` and
   **Directory (tenant) ID** to `SHAREPOINT_TENANT_ID` in the environment file.
4. Open **API permissions > Add a permission > Microsoft Graph >
   Application permissions**, and add `Files.Read.All` and `Sites.Read.All`.
5. Have an authorized administrator grant tenant-wide admin consent and
   verify that both permissions show granted consent.

These are broad tenant-wide ingestion permissions. Review them with your
administrator. They are separate from permissions of the user or app running
the provisioning hooks.

App registration can be done by an **Application Developer** or, if tenant
policy permits, a regular user. Granting these Microsoft Graph **application**
permissions requires **Privileged Role Administrator** or an appropriately
configured custom role; **Application Administrator** and **Cloud Application
Administrator** alone cannot grant them. See
[register an app](https://learn.microsoft.com/entra/identity-platform/quickstart-register-app)
and [grant admin consent](https://learn.microsoft.com/entra/identity/enterprise-apps/grant-admin-consent).

Set `SHAREPOINT_SITE_URL` to the site, not a document-library URL.
`SHAREPOINT_LIBRARY_URL` optionally selects a specific library; blank uses the
default document library.

## 2. Choose authentication

**Recommended: Search managed-identity federation.** Leave
`SHAREPOINT_APPLICATION_SECRET` unset. Search and the ingestion app must be in
the **same tenant**. Once Search exists, an authorized caller or administrator
creates a federated credential on the ingestion app trusting Search's
system-assigned identity.

For automatic setup, set `CONFIGURE_SHAREPOINT_FEDERATION=true`. To also create
Search objects, set `CONFIGURE_SEARCH_PIPELINE=true`. The stages run in that
order after infrastructure provisioning.

Alternatively, use an ingestion app client secret in protected storage and
set federation setup to `false`. Search setup can then run without federation
or its Graph verification. Do not commit the secret. For GitHub Actions use the
`SHAREPOINT_APPLICATION_SECRET` environment secret; for local deployment import
an ignored `*.local.env` file after the non-secret environment file.

## Hook caller permissions

Azure RBAC permissions do not grant Microsoft Graph access.

| Caller/path | Graph and Entra requirements |
| --- | --- |
| Signed-in user creating/updating trust | A supported option is a non-admin member who owns this ingestion app with default user permissions. The calling client needs delegated `Application.ReadWrite.All` consent and access to read the Search service principal. Supported Entra/custom roles can be alternatives to ownership. |
| Signed-in user verifying existing trust | Delegated `Application.Read.All` plus appropriate user permissions/app ownership. This path does not write credentials. |
| CI app creating/updating trust | Application `Application.ReadWrite.OwnedBy` with admin consent and ownership of the ingestion application by the deployment service principal. |
| CI app verifying existing trust | Application `Application.Read.All` with admin consent; an appropriately configured write-capable path also permits verification. |

The hooks use **AzureDeveloperCliCredential**, so these permissions must apply
to the **azd sign-in/calling client**, not just the separately signed-in Azure
CLI. The ingestion app's content-read permissions are not caller permissions.
Tenant policy may impose additional restrictions.

References: [create credential](https://learn.microsoft.com/graph/api/federatedidentitycredential-post),
[update credential](https://learn.microsoft.com/graph/api/federatedidentitycredential-update),
[list credentials](https://learn.microsoft.com/graph/api/federatedidentitycredential-list),
[read service principal](https://learn.microsoft.com/graph/api/serviceprincipal-get).

## Administrator-assisted setup

Use this path when you can create Azure resources but cannot change the
ingestion app's credentials.

1. Set both flags to `false` in `config_files/.dev.env`, sign in, and provision:

   ```powershell
   azd env new dev
   azd --environment dev env set --file .\config_files\.dev.env
   azd --environment dev provision
   ```

   Skip `env new` if the environment exists. Do not set an app secret for this
   federation path.

2. Give the app owner/administrator the ingestion app client ID and these
   deployment outputs:

   ```powershell
   azd --environment dev env get-value AZURE_SEARCH_SERVICE_NAME
   azd --environment dev env get-value SEARCH_IDENTITY_PRINCIPAL_ID
   azd --environment dev env get-value AZURE_TENANT_ID
   ```

   For a CI deployment, find the Search name and identity principal ID in the
   Azure portal (Search service **Identity**) and the tenant ID in Entra.
   The workflow intentionally does not publish runner-local azd state.

3. On the ingestion app, have the administrator create this federated credential:

   | Field | Value |
   | --- | --- |
   | Name | Search service name recommended; verification accepts a matching trust under another name. |
   | Issuer | `https://login.microsoftonline.com/<azure-tenant-id>/v2.0` |
   | Subject | `SEARCH_IDENTITY_PRINCIPAL_ID` (object/principal ID, **not** client ID). |
   | Audience | `api://AzureADTokenExchange` |

   The portal's managed-identity picker may only offer user-assigned identities;
   an administrator can use Microsoft Graph with the values above for this
   system-assigned identity. Confirm the app's content permissions and admin
   consent as well. See
   [managed identity federation](https://learn.microsoft.com/entra/workload-id/workload-identity-federation-config-app-trust-managed-identity).
   SharePoint guidance describes system-assigned federation, while the general
   Entra guide describes user-assigned identities; verify actual indexing for
   this preview flow.

4. Once the administrator confirms the trust, enable Search setup:

   ```powershell
   azd --environment dev env set CONFIGURE_SHAREPOINT_FEDERATION false
   azd --environment dev env set CONFIGURE_SEARCH_PIPELINE true
   azd --environment dev hooks run postprovision
   ```

   The caller needs **Search Service Contributor** on Search plus Graph read
   access described above. The hook verifies trust, resolves/saves the Search
   identity's client ID, and creates/updates Search objects. It fails before
   those writes when trust is missing or Graph verification is denied.
   No `azd deploy` or reprovisioning is needed locally.

   Update the source file's flags too, before any future import. For CI, commit
   those flag changes and re-run the workflow; infrastructure is reprovisioned
   before the enabled hooks.

## Re-runs and recreated Search identities

Automatic federation reuses a matching trust. Otherwise it creates a credential
named after Search. If Search was recreated under the same name, it updates
the existing credential subject only when issuer/audience match and the
description is exactly `Search identity for azd environment <environment>.`,
as set by this project. A conflicting same-name credential needs administrator
review; differently named credentials are left untouched.

In-place updates work at the app's 20-credential limit; new credentials at the
limit fail. The current Search client ID is saved only after successful trust
verification/update. Retry just the enabled stages with:

```powershell
azd --environment dev hooks run postprovision
```

The Search stage polls when a matching federated credential is not yet visible
in Microsoft Graph. It checks immediately, then retries up to 10 times with
30 seconds between attempts (up to five minutes of waiting, plus request time).
This covers the read-after-write delay after the federation stage creates or
updates a credential. Each attempt reads all credential pages; verification
never creates or changes a trust. An already-visible trust needs no wait.
An incompatible audience, malformed response or credential-list HTTP error
fails immediately rather than being treated as propagation.

If no matching trust appears within the retry budget, the hook fails before
creating Search objects. Check the app, tenant and Search identity, have an
administrator confirm the trust, and retry the hook. Do not remove and recreate
credentials just to retry.

Trust verification checks configuration, not token propagation or successful
indexing. Inspect indexer execution history after setup and allow time for
Entra and RBAC propagation.
