# Organization settings

These rules apply to the GitHub organization. An owner of the organization sets them one time. For the settings of each repository, see [REPOSITORY_SETTINGS.md](REPOSITORY_SETTINGS.md).

## Issue field: Readiness

The organization uses a GitHub [issue field](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields-in-your-organization) to show if an issue is ready for implementation. Issue fields work without GitHub Projects.

Create the field in the organization: **Settings > Planning > Issue fields > New field**.

| Property | Value |
| --- | --- |
| Field name | `Readiness` |
| Field type | Single-select |
| Options | `open-questions`, `well-defined` |
| Field visibility | Public |
| Pinned to | All issue types and "Issues without a type" |

The default visibility is "Restricted". With that value, external contributors cannot see the field. Set it to "Public".

The meaning of each option is in [CONTRIBUTING.md](CONTRIBUTING.md#readiness-and-time).
