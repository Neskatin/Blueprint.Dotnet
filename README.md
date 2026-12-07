# Blueprint.Dotnet

Blueprint/Boilerplate for .NET projects.

<!-- blueprint:start -->
## Using This Blueprint

This repository is a GitHub template for .NET projects. It contains the shared project files
(editor/git/docker config, central package management, GitVersion, license checks, Renovate) and
GitHub Actions workflows based on the reusable workflows in
[Neskatin/Workflows](https://github.com/Neskatin/Workflows) (`@v2.0.0`).

1. Create a new repository from this template on GitHub ("Use this template") and clone it.
2. Run the setup script in the repository root:

   ```bash
   ./setup.sh
   ```

   It asks for the project name, repository URL, description, authors, company, and GitHub
   environment (defaults are taken from the folder name, `git remote`, and `git config`). All values
   can also be passed as options; see `./setup.sh --help`.

The script

- replaces `Blueprint.Dotnet` and the template repository URL in all files,
- renames `Blueprint.Dotnet.slnx` to `<ProjectName>.slnx`,
- points the GitHub Packages NuGet source to the repository owner,
- updates the license year and the `Directory.Build.props` metadata,
- enables the workflows (they are skipped in the template repository itself),
- optionally creates the GitHub environment and allows GitHub Actions to create pull requests (Renovate) via `gh`,
- removes this section from the README and finally deletes itself.

Review and commit the changes afterwards.

<!-- blueprint:end -->
## Getting Started

### Prerequisites

- .NET SDK as defined in [`global.json`](global.json)
- Access to GitHub Packages for private `SecureHive.*` packages (see [NuGet.config](NuGet.config)):

  ```bash
  dotnet nuget update source GitHub -u <github-user> -p <PAT with read:packages> --store-password-in-clear-text
  ```

### Build and Test

```bash
dotnet tool restore
dotnet build
dotnet test
dotnet format --verify-no-changes
```

### License Check

```bash
dotnet tool run nuget-license -i Blueprint.Dotnet.slnx --include-transitive --allowed-license-types license-whitelist.json --error-only --ignored-packages license-ignore.json --licenseurl-to-license-mappings license-url-mapping.json --licensefile-to-license-mappings license-file-mapping.json --override-package-information license-overwride.json
```

## CI/CD

The workflows in [`.github/workflows`](.github/workflows) use the reusable workflows from
[Neskatin/Workflows](https://github.com/Neskatin/Workflows).

| Workflow         | Trigger                                    | Purpose                                                                   |
| ---------------- | ------------------------------------------ | ------------------------------------------------------------------------- |
| `pr.yml`         | Pull requests to `main`                    | Lint, license check, test, build, and package (no uploads)                |
| `deployment.yml` | Push to `main` (source changes), manual    | GitVersion, build, publish NuGet to GitHub Packages, tag `v<version>`     |
| `nightly.yml`    | Daily 02:00 UTC, monthly Renovate, manual  | Lint, test, and NuGet audit on `main`; Renovate dependency updates        |

Repository settings:

- Environment `Blueprint.Dotnet` (used by publishing and tagging; add protection rules if needed).
- Optional secret `RENOVATE_TOKEN` (GitHub App token or PAT). Without it Renovate uses `GITHUB_TOKEN`
  and its pull requests do not trigger the PR validation.
- "Allow GitHub Actions to create and approve pull requests" when Renovate runs with `GITHUB_TOKEN`.
- Branch protection on `main` requiring the `PR Validation` checks.

## Versioning

We use [SemVer](http://semver.org/) with [GitVersion](GitVersion.yml). Bump the version with
`+semver: major|minor|patch` in a commit message or the pull request description. For the available
versions, see the [tags on this repository](https://github.com/Neskatin/Blueprint.Dotnet/tags).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
