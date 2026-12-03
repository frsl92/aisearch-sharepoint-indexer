# Operations

[Back to README](../README.md)

## Provisioning stages

`azd provision` runs these in order; a failure stops subsequent stages.
Already-created resources and credentials are not rolled back.

| Stage | Result |
| --- | --- |
| Infrastructure | Resource group, Search system-assigned identity, Foundry account, model deployment and Azure role assignments. No serverless preview registration hook. |
| Federation | If enabled, reads Search identity, adds/reuses/updates the ingestion app trust and saves the Search identity client ID. |
| Search pipeline | If enabled, verifies authentication and creates/updates the data source, index, indexer and, for embedding modes, skillset. |

Search gets **Cognitive Services OpenAI User** and **Cognitive Services User**
on Foundry. The azd provisioning principal gets **Search Service Contributor**
on Search. See [configuration flags](configuration.md#sharepoint-and-post-provision)
and [Graph permissions](sharepoint-setup.md#hook-caller-permissions).

## Indexing checks

In the Azure portal, open **Search service > Indexers** and inspect execution
history for the indexer named from the base name and deployment type.
A new indexer starts automatically; updating an existing one requests an
incremental run. Authentication, RBAC and federation can take time to
propagate. Resource and object creation alone do not prove indexing succeeded.

Re-running setup replaces named definitions but does not reset the indexer,
reprocess unchanged files, or delete old pipelines. Use a new index base name
or intentionally rebuild when a fresh crawl is required. Old pipeline types
can keep running and incurring charges.

## Search API keys

The Bicep template enables **both API keys and Microsoft Entra authentication**
on Search (`disableLocalAuth: false`, `authOptions.aadOrApiKey`). Existing
deployments get this setting when you re-run provisioning with the updated
template. The deployment does not retrieve, print or output any keys.

An authorized administrator can manage keys under **Search service >
Settings > Keys** in the Azure portal. Use a **query key** for read-only
query clients; keep **admin keys** in a secret store and restrict access.
Keys do not enforce SharePoint document permissions.

Hooks still use Entra by default. For the standalone script, a protected
`SEARCH_ADMIN_KEY` overrides Entra authentication. A query key cannot create
indexes or other Search objects. Foundry remains Entra-only; enabling Search
keys does not enable AI service keys or change service-to-service identity.

## Existing resources

For an existing Search service, `scripts/provision.py` runs separately. Copy
the example to a root `.env` (Git-ignored), supply the existing Search endpoint,
SharePoint and AI settings, then run:

```powershell
uv run --env-file .env python .\scripts\provision.py --dry-run
uv run --env-file .env python .\scripts\provision.py --search-auth azd
uv run --env-file .env python .\scripts\provision.py --search-auth azd --status
```

The standalone script does not load an azd environment, create federation or
grant roles. `--search-auth azd` uses azd sign-in for Python-to-Search.
Without that flag or an admin key, the script expects the Python host's managed
identity. Keys take precedence when populated. Search-to-SharePoint/AI access
still requires the corresponding managed-identity roles and trust.

## Cleanup

The following is destructive: confirm the environment, subscription and resource
group before running it:

```powershell
azd --environment dev down --purge
```

This deletes managed Azure resources, not the external SharePoint app or its
federated credentials. Have an app owner/administrator review and remove
obsolete trust credentials separately. Delete GitHub OIDC trust/roles only
when the deployment identity is no longer needed.

CI does not save azd state. To manage or delete CI-created resources locally,
create/select the same azd environment, import the same configuration, and
run `azd --environment dev env refresh` after signing in before inspecting or
deleting anything. Verify the discovered target carefully.
