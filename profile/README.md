# Heaven

**Fast, reliable, and cheap sandboxes for coding agents.**

Give each coding agent its own Linux VM. Run tests in parallel, reconnect
to a job after closing your terminal and share a web preview. Keep your
files for a fresh boot or pause a standard sandbox with memory intact.
Pay by the second while it runs.

[Quickstart](https://heaven.dev/docs/getting-started) · [Pricing](https://heaven.dev/docs/spending) · [Benchmarks](https://heaven.dev/benchmarks) · [Connect an agent](https://heaven.dev/docs/agents)

Install the [CLI](https://heaven.dev/docs/cli) with npm or [Homebrew](https://github.com/heavendotdev/homebrew-tap).
Check your workspace credit and project cap before starting a sandbox.

```sh
npm install -g @heavendotdev/cli
hvn auth login
hvn sandbox create small
```

Exiting the shell leaves the sandbox running. [Stop or pause it](https://heaven.dev/docs/saves) when you're done.

## Sandbox examples

- [Run coding agents in parallel](https://heaven.dev/use-cases/coding-agents) from the same commit or [compare two models](https://heaven.dev/use-cases/agent-evaluations) on the same bug.
- [Run generated Python](https://heaven.dev/use-cases/code-execution) on a CSV with outbound access off and return JSON to your app.
- [Resume a development environment](https://heaven.dev/use-cases/development-environments) with your edits intact and [share a private preview](https://heaven.dev/use-cases/app-previews) of your branch.
- [Split a Jest suite across four VMs](https://heaven.dev/use-cases/parallel-tests) or [capture a flaky Playwright test](https://heaven.dev/use-cases/browser-testing) and inspect the trace locally.
- [Estimate GitHub Actions costs](https://heaven.dev/use-cases/github-actions) for your job lengths and runner sizes.

## SDKs

[Run a command with automatic cleanup](https://heaven.dev/developers/sdks) in any of the five languages below.

| Language | Install | Source |
| --- | --- | --- |
| [TypeScript](https://heaven.dev/docs/sdks#typescript) | `npm install @heavendotdev/sdk` | [sdk-typescript](https://github.com/heavendotdev/sdk-typescript) |
| [Python](https://heaven.dev/docs/sdks#python) | `pip install heaven-sdk` | [sdk-python](https://github.com/heavendotdev/sdk-python) |
| [Go](https://heaven.dev/docs/sdks#go) | `go get github.com/heavendotdev/sdk-go` | [sdk-go](https://github.com/heavendotdev/sdk-go) |
| [Ruby](https://heaven.dev/docs/sdks#ruby) | `gem install heaven-sdk` | [sdk-ruby](https://github.com/heavendotdev/sdk-ruby) |
| [Java](https://heaven.dev/docs/sdks#java) | `dev.heaven:heaven-sdk` | [sdk-java](https://github.com/heavendotdev/sdk-java) |

## Connect a tool

| Tool | Try it | Reference |
| --- | --- | --- |
| Terminal | [Reconnect to a running job](https://heaven.dev/developers/cli) | [CLI commands](https://heaven.dev/docs/cli) |
| Agent | [Check project access with a read-only prompt](https://heaven.dev/developers/mcp) | [MCP tools](https://heaven.dev/docs/mcp) |
| App | [List sandboxes with curl](https://heaven.dev/developers/api) | [HTTP API](https://heaven.dev/docs/http-api) |

[Support](mailto:support@heaven.dev) · [X](https://x.com/heavendotdev),
[LinkedIn](https://www.linkedin.com/company/heavendotdev).
