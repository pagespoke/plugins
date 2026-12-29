# Pagespoke plugins

The Pagespoke plugin for Claude Code, Codex, Claude and ChatGPT. Pagespoke
makes one-page websites for small businesses, and this plugin lets your AI make
yours, change it and show you a private preview.

- [`plugins/pagespoke`](plugins/pagespoke) is the plugin for Claude. Its
  [README](plugins/pagespoke/README.md) says what it does, what it runs and
  what data it sends.
- [`openai`](openai) holds ChatGPT's manifest, server settings and icons. Each
  release builds ChatGPT's package from them and the plugin's skill, README and
  licence.

## Install

In Claude Code:

```
/plugin marketplace add pagespoke/plugins
/plugin install pagespoke@pagespoke
```

Then type `/mcp`, choose `pagespoke` and sign in with your Pagespoke account.

In Codex:

```
codex plugin marketplace add pagespoke/plugins
codex plugin add pagespoke@pagespoke
```

In Codex this adds the skill. Add the Pagespoke server once yourself, then sign
in in your browser. This gives your AI access to see your websites:

```
codex mcp add pagespoke --url https://mcp.pagespoke.com/mcp --oauth-client-id pagespoke-codex
codex mcp login pagespoke --scopes read
```

For access to change them too, add `scopes = ["read", "manage"]` under
`[mcp_servers.pagespoke]` in `~/.codex/config.toml`, then run:

```
codex mcp login pagespoke --scopes read,manage
```

Start a new Codex conversation afterwards.

## Evaluations

[`evals`](evals) holds test cases for the skill, in the format
`claude plugin eval` runs. They sit outside the plugin folder, so they don't
ship with the plugin. Each case talks to stand-ins for the Pagespoke tools
under [`evals/mocks`](evals/mocks), never to a real account.

Run them with Claude Code from the repo root. Each case also runs without the
plugin, so the report shows what the plugin adds. Results go to
`evals/results/`.

```
node scripts/eval.mjs --model haiku
```

## Releases

`VERSION` holds the plugin's version. When it changes on `main` and the checks
pass, a tag `v<version>` is made. A maintainer then runs the Release workflow
for that tag, which builds ChatGPT's package and attaches it to the release.
The notes for each version are in the [changelog](CHANGELOG.md).

## Help

- Documentation: https://pagespoke.com/help/agents.md
- Questions and help: our Discord community, https://discord.gg/YQySmNrT2T
- Security reports: contact@pagespoke.com

## Licence

[MIT](LICENSE)
