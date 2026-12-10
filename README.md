# Project template

Template for a new OpenShell community project. A project is one repository built around one use case, and can hold several extensions in any mix of languages. The template holds one working Python supervisor middleware that adds the header `x-repo-template: hello` to every request its policy covers, so a repository created from it passes CI from its first commit.

## Starting a new project

1. The sponsor adds the project to the private infra repository. Its apply creates the repository from this template, with the project's name.
2. Replace `repo-template` with the project's name in `extension.toml`, `pyproject.toml`, `middleware.py`, `deploy/`, and `test/`.
3. In `.github/CODEOWNERS`, change the first line to the project's maintainers team, such as `* @pimlock-dev-openshell/<name>-maintainers`. Keep the `/.github/` line: core maintainers review CI changes.
4. Change `middleware.py`, its tests, and `test/compat.sh`.
5. Ask the sponsor to add the project to the [community index](https://github.com/pimlock-dev-openshell/community).

The template is Python. A project in another language, or with several extensions, follows the same [repository contract](https://github.com/pimlock-dev-openshell/workflows#project-repository-contract); [content-guard](https://github.com/pimlock-dev-openshell/content-guard) is a Rust one.

## Layout

| Path | Purpose |
| --- | --- |
| `middleware.py` | What the middleware does to each request. Change this file. |
| `server.py` | The gRPC service, the `Describe` handshake, and the HTTP hook stream. |
| `protos.py` | Loads the stubs that `make protos` generates from `proto/` into `gen/`. |
| `extension.toml` | Metadata the shared workflows read. |
| `.openshell-version` | The OpenShell release the project builds and tests against. |
| `proto/` | Protos copied from that release. Don't edit them. |
| `deploy/` | The gateway registration and a sample policy. |
| `test/compat.sh` | Checks that run against a released gateway in CI. |

## Development

```shell
make check    # lint and unit tests
```

Clone [workflows](https://github.com/pimlock-dev-openshell/workflows) next to this repository to run the compatibility check, which needs Docker:

```shell
../workflows/actions/compat/compat.sh
```

## Releasing

Run the **Release** workflow from the Actions tab. It releases `vX.Y.N`, where `X.Y` is the minor line of `.openshell-version`, and pushes the image to `ghcr.io/pimlock-dev-openshell/<name>:X.Y.N` and `:X.Y`.

## Running it

Run the image, add `deploy/registration.toml` to the gateway configuration with `grpc_endpoint` set to the service address, restart the gateway, and attach the service in a sandbox policy as `deploy/policy.yaml` shows.
