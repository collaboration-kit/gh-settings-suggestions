# Repository settings

These rules apply to all repositories.

## Tools

Use only these tools:

- Git, for the code and its history.
- Tickets on GitHub.com: issues and pull requests (PRs).

Do not use GitHub Discussions, Wikis or Projects. Put documentation in the repository. Put plans and discussions in issues and PRs.

## Required settings

| Setting on GitHub.com | State |
| --- | --- |
| Issues | Enabled |
| Discussions | Disabled |
| Wikis | Disabled |
| Projects | Disabled |
| Allow merge commits | Enabled |
| Allow squash merging | Disabled |
| Allow rebase merging | Disabled |
| Automatically delete head branches | Enabled |

## Apply the settings

A new repository from this template does not get these settings. An administrator must set them.

Use the **Settings > General** page of the repository, or run this command with the [GitHub CLI](https://cli.github.com/):

```sh
gh repo edit OWNER/REPO \
  --enable-issues=true \
  --enable-discussions=false \
  --enable-wiki=false \
  --enable-projects=false \
  --enable-merge-commit=true \
  --enable-squash-merge=false \
  --enable-rebase-merge=false \
  --delete-branch-on-merge=true
```
