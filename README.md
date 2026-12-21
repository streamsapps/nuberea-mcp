# NuBerea

NuBerea connects Claude to a remote Bible study service. Retrieve biblical
passages, search texts, and compare parallel accounts with source attribution.
Additional original-language and manuscript tools depend on your NuBerea plan.
A NuBerea account is required; authenticate when Claude asks to connect.

This plugin declares only the remote MCP endpoint
https://mcp.nuberea.com/mcp. It does not install or run a local server, scripts,
hooks, or package-manager dependencies. The repository's separate data-connector
registration skill and ChatGPT package are not included.

## Install in Claude Code

```text
/plugin install nuberea --marketplace streamsapps/nuberea-mcp
```

## Try it

- Show me John 1:1-5 in the KJV.
- Search the KJV for "good shepherd" and show up to three matches.
- Find the Gospel parallels for Mark 4:35-41 using the UBS parallel passage index.

## Authentication and troubleshooting

Complete NuBerea sign-in and the permission screen in the browser, then return
to Claude. If the connection needs authentication, open Claude's connector or
MCP settings and reconnect NuBerea. If a tool requires a different plan, review
the tool's message and your account's access rather than repeatedly retrying.
Contact [NuBerea support](https://nuberea.com/support) if the problem persists.

## Privacy and terms

Requests to NuBerea are handled by its remote service under the
[Privacy Policy](https://nuberea.com/privacy) and
[Terms of Service](https://nuberea.com/terms).
See the [documentation](https://nuberea.com/docs/mcp/) for supported workflows.
This plugin is licensed under Apache-2.0.
