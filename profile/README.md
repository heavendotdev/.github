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

## SDKs

The [SDK guide](https://heaven.dev/docs/sdks) covers all five.

| Language | Install | Source |
| --- | --- | --- |
| [TypeScript](https://heaven.dev/docs/sdks#typescript) | `npm install @heavendotdev/sdk` | [sdk-typescript](https://github.com/heavendotdev/sdk-typescript) |
| [Python](https://heaven.dev/docs/sdks#python) | `pip install heaven-sdk` | [sdk-python](https://github.com/heavendotdev/sdk-python) |
| [Go](https://heaven.dev/docs/sdks#go) | `go get github.com/heavendotdev/sdk-go` | [sdk-go](https://github.com/heavendotdev/sdk-go) |
| [Ruby](https://heaven.dev/docs/sdks#ruby) | `gem install heaven-sdk` | [sdk-ruby](https://github.com/heavendotdev/sdk-ruby) |
| [Java](https://heaven.dev/docs/sdks#java) | `dev.heaven:heaven-sdk` | [sdk-java](https://github.com/heavendotdev/sdk-java) |

## Tools for agents

Use [MCP](https://heaven.dev/docs/mcp) or the [HTTP API](https://heaven.dev/docs/http-api)
to run commands and retrieve their results.

[Support](mailto:support@heaven.dev) · [X](https://x.com/heavendotdev),
[LinkedIn](https://www.linkedin.com/company/heavendotdev).
