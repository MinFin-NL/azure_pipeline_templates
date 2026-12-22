# azure_pipeline_templates

Shared Azure DevOps pipeline templates.

> ⚠️ **Proof of concept.** These templates are experimental, and most of the code is
> generated with Claude Code. See [DISCLAIMER.md](DISCLAIMER.md).

| Template | What it does |
|----------|--------------|
| [`steps/cleanup-old-versions.yml`](steps/cleanup-old-versions.yml) | Keeps only the last N images per ACR repository and the last N revisions per Container App. |

## Using a template

Declare this repo as a resource, pinned to a tag, and reference the template with
`@templates`:

```yaml
resources:
  repositories:
    - repository: templates
      type: github
      name: minfin-nl/azure_pipeline_templates
      ref: refs/tags/v1
      endpoint: <GitHub service connection with read access to this repo>
```

Always pin to a tag. A pipeline that points at `main` picks up every template change on
its next run, and the cleanup template deletes images. Release changes as a new tag
(`v1.1`, `v2` for breaking parameter changes) and move pipelines over one by one.

Templates are expanded when the pipeline is compiled, so no `checkout` of this repo
is needed.

## steps/cleanup-old-versions.yml

Put it after the deploy steps:

```yaml
steps:
  # ... deploy steps ...
  - template: steps/cleanup-old-versions.yml@templates
    parameters:
      azureSubscription: $(AZURE_SERVICE_CONNECTION)
      resourceGroup: rg-myapp-inno-d
      keepVersions: 3
      apps: [ ca-myapp-api-inno-d, ca-myapp-web-inno-d ]
      repos: [ myapp-api, myapp-web ]
```

| Parameter | Default | |
|-----------|---------|---|
| `azureSubscription` | (required) | Service connection. |
| `resourceGroup` | (required) | Resource group of the listed apps (and of the ACR if `registry` is empty). |
| `registry` | first ACR in `resourceGroup` | ACR name. |
| `apps` | `[]` | Container apps whose revisions to limit (`maxInactiveRevisions = keepVersions-1`). |
| `repos` | `[]` | ACR repositories to prune. Only list your own: the template prunes whatever you name. |
| `keepVersions` | `3` | Versions to keep, the live one included. |
| `tagPattern` | `^[0-9]+$` | Extended regex. Only matching tags are pruned, so `latest` is safe by default. Numeric tags are ordered by value, others by push time. |
| `imageTag` | `$(Build.BuildId)` | This run's tag, always kept. |
| `displayName` | `Clean up old images and revisions` | |
| `continueOnError` | `true` | A failed cleanup shows as a warning instead of failing the deploy. |

How it stays safe:

- It never removes a running image. To find those, it checks the containers and init
  containers of *every* container app and job in the subscription, so other projects that
  pull from a shared ACR are protected too. For apps it looks at all active revisions, so
  an older one that still gets traffic keeps its image. If a lookup fails, or finds no
  running image from the registry (for example, no read access), it deletes nothing.
- It untags old versions first. An unchanged rebuild can give an old tag the same digest
  as a newer one, and deleting that manifest would delete the newer tag too. Manifests
  left without any tag are deleted afterwards, except those that a tagged
  multi-arch/attestation index still references.

It does not see apps in *other subscriptions* that pull from the same ACR. Keep the
registry within one subscription, or don't share repos across subscriptions.

The service connection needs write on the listed container apps, read on the container
apps and jobs in the subscription, and delete on the ACR. Contributor on the resource group
plus Reader on the subscription is enough.

Once an older revision's image is gone, that revision can't be reactivated.

## Contributing and licence

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or propose a change, and
[SECURITY.md](SECURITY.md) for vulnerabilities.

© Ministerie van Financiën. Licensed under the [EUPL-1.2](LICENSE).
