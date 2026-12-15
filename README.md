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
- optionally creates the GitHub environment and restricts the default Actions token to read-only via `gh`,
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

### Make Targets

Common commands are available via `make` (run `make help` for the full list):

| Target          | Description                                              |
| --------------- | -------------------------------------------------------- |
| `make restore`  | Restore local tools and NuGet packages                   |
| `make build`    | Build the solution (`CONFIGURATION=Release` to override) |
| `make test`     | Run all tests                                            |
| `make coverage` | Run tests with coverage and generate an HTML report      |
| `make format`   | Apply code formatting                                    |
| `make lint`     | Verify formatting without changing files                 |
| `make license`  | Check NuGet package licenses                             |
| `make outdated` | List outdated NuGet packages                             |
| `make version`  | Show the GitVersion-calculated version                   |
| `make clean`    | Clean build output and test results                      |
| `make check`    | Run all pre-PR checks: build, test, lint, license       |

### Build and Test

```bash
dotnet tool restore
dotnet build
dotnet test
dotnet format --verify-no-changes
```

### License Check

```bash
dotnet tool run nuget-license -i Blueprint.Dotnet.slnx --include-transitive --allowed-license-types nuget-allowed-types.json --error-only --ignored-packages nuget-ignored-packages.json --licenseurl-to-license-mappings nuget-url-mappings.json --licensefile-to-license-mappings nuget-file-mappings.json --override-package-information nuget-package-overrides.json
```

## CI/CD

The workflows in [`.github/workflows`](.github/workflows) use the reusable workflows from
[Neskatin/Workflows](https://github.com/Neskatin/Workflows).

| Workflow         | Trigger                                    | Purpose                                                                   |
| ---------------- | ------------------------------------------ | ------------------------------------------------------------------------- |
| `pr.yml`         | Pull requests to `main`                    | Lint, license check, test, build, and package (no uploads)                |
| `deployment.yml` | Push to `main` (source changes), manual    | GitVersion, build, publish NuGet to GitHub Packages, tag `v<version>`     |
| `nightly.yml`    | Daily 02:00 UTC, manual                    | Lint, test, and NuGet audit on `main`                                     |

Repository settings:

- Environment `Blueprint.Dotnet` (used by publishing and tagging; add protection rules if needed).
- Branch protection on `main` requiring the `PR Validation` checks.

## Dependency Updates

Dependencies are updated by the [Mend Renovate GitHub App](https://github.com/apps/renovate) using
[`renovate.json5`](renovate.json5): monthly on the first day of the month, security updates
immediately. No workflow or `RENOVATE_TOKEN` secret is needed.

1. Install the Renovate app for this repository. It skips onboarding because `renovate.json5` exists.
2. In the [Mend developer portal](https://developer.mend.io), add the secret `GITHUB_PACKAGES_TOKEN`
   (organization or repository level): a classic PAT with `read:packages`. Renovate uses it to read the
   private GitHub Packages NuGet feed from [`NuGet.config`](NuGet.config).
3. Optional: enable Dependabot alerts so Renovate can open security PRs (`vulnerabilityAlerts`).

Because the app opens the pull requests, they trigger the `PR Validation` workflow. The app can
also update `.github/workflows`.

## Versioning

We use [SemVer](http://semver.org/) with [GitVersion](GitVersion.yml). Bump the version with
`+semver: major|minor|patch` in a commit message or the pull request description. For the available
versions, see the [tags on this repository](https://github.com/Neskatin/Blueprint.Dotnet/tags).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
