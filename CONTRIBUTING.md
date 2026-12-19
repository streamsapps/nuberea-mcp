# Contributing

This repository publishes NuBerea as:

* an MCP server definition via `server.json`
* a Claude Code marketplace with the NuBerea plugin under `plugins/nuberea`
* a ChatGPT plugin packaged from `chatgpt/`

## Repository layout

Key files and directories:

* `server.json` defines the MCP registry metadata.
* `.claude-plugin/marketplace.json` defines the Claude Code marketplace.
* `plugins/nuberea/.claude-plugin/plugin.json` defines the NuBerea Claude plugin.
* `README.md` is the user-facing overview and installation guide.

## Local validation

Before opening a change, validate the Claude marketplace from the repository root:

```bash
claude plugin validate .
```

If you want to test the marketplace from a local clone, add and install it locally:

```bash
claude plugin marketplace add ./
claude plugin install nuberea@nuberea
```

To refresh a local install after changes:

```bash
claude plugin marketplace update nuberea
claude plugin update nuberea
```

Restart Claude Code after updating so the new plugin version is loaded.

To remove a local test install when you are done:

```bash
claude plugin uninstall nuberea
claude plugin marketplace remove nuberea
```

## Editing guidelines

When changing marketplace or plugin metadata, keep these files aligned:

* `LICENSE` and any `license` fields in Claude manifests
* `server.json` and published registry details in the README
* `.claude-plugin/marketplace.json` and `plugins/nuberea/.claude-plugin/plugin.json`

Use SPDX identifiers in manifest `license` fields. This repository is licensed as `Apache-2.0`.

## ChatGPT submission

Update the version, listing, release notes and test cases in
[`chatgpt/.codex-plugin/plugin.json`](chatgpt/.codex-plugin/plugin.json).
Keep the package name stable. The existing OpenAI app manages OAuth;
[`chatgpt/.mcp.json`](chatgpt/.mcp.json) only declares the production MCP URL.

Commit the changes first. From the repository root, build the ZIP from the
committed files only (requires Git and Node.js):

```bash
version=$(git show HEAD:chatgpt/.codex-plugin/plugin.json | node -p 'JSON.parse(require("fs").readFileSync(0, "utf8")).version')
git -C chatgpt archive --format=zip -o "../../NuBerea-ChatGPT-$version.zip" HEAD \
  .codex-plugin/plugin.json .mcp.json assets/icon.png assets/logo.png
```

The ZIP is written next to the repository. Record the commit with each
submission so the same package can be rebuilt.

1. In OpenAI Platform, open NuBerea → **MCP → Reconnect**. Use **Reviewer sign-in**
   with the dedicated Plus account, never a personal or tenant account.
2. Wait for a fresh scan. OpenAI discovers tools from the connected account,
   not the ZIP. Deleting a draft does not clear the previous scan. Compare
   the tool names with the [public built-in catalog](https://mcp.nuberea.com/tools)
   fetched without authentication. For 1.1.1 the Plus scan matched all 20
   built-ins. Stop on any mismatch or tenant-specific tool.
3. Upload the ZIP under **Metadata & skills**. Recheck the draft's MCP tool
   list and run the five positive and three negative cases before submitting.
   In OpenAI's private review information, use
   `https://auth.nuberea.com/authorize/reviewer` for **Login URL**, not a
   temporary OAuth request link. Reviewers can sign in there, then choose
   **Connect** in ChatGPT in the same browser within 10 minutes and confirm
   **Connect reviewer account**. Enter test credentials only in the private
   form, never in this public repository, the ZIP, or a recording.

## Releasing

NuBerea is published to the MCP Registry as `com.streamsapps/nuberea`.

Publishing is automated via GitHub Actions. To release a new version:

1. Update `server.json` if needed.
2. Validate the Claude marketplace with `claude plugin validate .`.
3. Tag and push the release:

```bash
git tag v1.0.2
git push origin v1.0.2
```

The workflow in `.github/workflows/publish-mcp.yml` will:

* extract the version from the tag
* inject it into `server.json`
* authenticate via GitHub OIDC
* validate and publish to the MCP Registry

Authentication uses DNS verification against `streamsapps.com`. Keep the publish workflow credentials configured in GitHub Actions.

The `server.json` version committed in the repository can remain unchanged between releases because the workflow overwrites it from the git tag at publish time.