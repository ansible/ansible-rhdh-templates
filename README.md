# backstage-templates

expected app-config configuration -
```
ansible:
  creatorService:
    baseUrl: 127.0.0.1
    port: '5000'
  devSpacesBaseUrl: >-
    https://devspaces.dummy.test-tests.testing.check.com/
```

## Add an execution environment to Controller

Register the URL for `templates/use-execution-environment-in-controller.yaml`
directly in the Automation Portal catalog. For a disconnected deployment,
mirror this repository to the deployment's GitHub or GitLab instance and
register the same file from the mirror.

Open an execution environment image in Portal, pick a version, and select
**Use in Controller**. Start **Add execution environment to Controller** from
the filtered Templates list. The **Tags** field uses the Automation Content
plugin to list the selected image’s registry tags and display the resolved
digest. If you start the template directly, enter an image pull reference.
Choose the Controller organization and run the task with your signed-in AAP
account. The completed task links to the execution environment in Controller.

To verify native Scaffolder token handling, run this from the
`ansible-backstage-plugins` checkout with the absolute path to this template:

```sh
CONTROLLER_TEMPLATE_PATH=/path/to/use-execution-environment-in-controller.yaml \
  yarn workspace @ansible/portal-scaffolder test aapUserTokenDecorator.integration.test.tsx --watch=false
```

## Catalog registration

Templates are registered two different ways. Both are supported; pick the one
that matches the template.

| Template | Registration |
| --- | --- |
| `templates/playbooks.yaml`, `templates/collections.yaml` | Bulk-seeded via `all.yaml` |
| `generic-seed/template.yaml` | Bulk-seeded via `seed.yaml` |
| `templates/ee-*.yaml`, `templates/use-execution-environment-in-controller.yaml` | Registered individually by URL, pinned to a release tag |

The execution environment templates are deliberately absent from `all.yaml`.
Installers and tests register them by URL at a pinned tag so a deployment can
choose which of them to expose.

## Compatibility mapping

Use this table to pin a template revision in chart, operator, bootc and local
test configuration. Register templates at a tag, never at `main`.

| Item | Value |
| --- | --- |
| Templates revision | `v3.0.0` (proposed — supersedes `v2.0.1`) |
| Backstage baseline | 1.54.9 |
| RHDH baseline | 2.1 |
| Plugins source revision | `ansible-backstage-plugins` @ `9571b27a` |

Plugin packages providing the actions and custom fields these templates
reference:

| Package | Version | Provides |
| --- | --- | --- |
| `@ansible/plugin-scaffolder-backend-module-aap` | 2.2.9 | `rhaap:*` actions |
| `@ansible/plugin-scaffolder-backend-module-content-development` | 2.2.9 | `ansible:create:ee-definition`, `ansible:content:create`, `ansible:prepare:publish` |
| `@ansible/scaffolder-backend-module-apme` | 0.1.0 | `ansible:register:git-repository` |
| `@ansible/portal-scaffolder` | 2.3.1 | `BaseImagePicker`, `PackagesPicker`, `FileUploadPicker`, `AdditionalBuildStepsPicker`, `EEFileNamePicker`, `ScmSelector`, `AAPResourcePicker`, `aapUserTokenDecorator` |
| `@ansible/plugin-automation-content` | 0.1.0 | `CollectionsPicker`, `EEImageVersionPicker` |

The baselines above are the validated development baseline for this template
revision. They are not a support claim for every release.

### Breaking change in v3.0.0

Per ADR-021 (template type taxonomy), templates now use
`spec.type: automation-template` instead of `spec.type: service`, alongside the
existing `ansible.com/template-source: scm` annotation. Execution environment
templates keep `spec.type: execution-environment`, which Portal uses to filter
them out of the general Templates list.

RBAC conditional policies that match on `spec.type: service` will stop matching
these templates and must be updated to `automation-template`.
