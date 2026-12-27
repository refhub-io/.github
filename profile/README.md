<div align="center">

<a href="https://refhub.io"><img src="./refhub.png" alt="refhub.io — your research, organized. Bibbi reads a paper." width="100%" /></a>

[open refhub](https://refhub.io) · [watch the demo](https://refhub.io/about) · [explore the codex](https://refhub.io/codex)

</div>

# // refhub.io

collect papers in vaults, connect them with notes and citations, and share them with the people you work with. use it in the browser, from the terminal, through an agent, or in claude and chatgpt. free, and open source.

meet **Bibbi**, the refhub octopus. look for Bibbi in the app, [in your terminal](https://github.com/refhub-io/refhub-ascii) and [in a vault qr code](https://github.com/refhub-io/refhub-qr).

---

## // get_it

| where | how |
|---|---|
| browser | [refhub.io](https://refhub.io), on a computer or a phone |
| browser extension | [chrome and edge](https://chromewebstore.google.com/detail/refhub/ggoophlbadcgkmcpnbnfjacknccpkmgc) · [firefox](https://addons.mozilla.org/en-US/firefox/addon/refhub/) |
| terminal | `npm install -g @refhub/cli` |
| agents | [`refhub-skill`](https://github.com/refhub-io/refhub-skill), see [agents](#-agents) |
| claude and chatgpt | add `https://refhub-api.netlify.app/mcp` as a connector and approve it on refhub, see [the guide](https://refhub.io/guides/chat-apps/) |
| your own code | [api documentation](https://github.com/refhub-io/.netlify/blob/main/docs/API_USAGE.md) |

---

## // what_it_does

- **vaults** hold papers on one topic: private, shared with chosen people as viewers or editors, or public
- **adding papers** by doi, title, bibtex, or from the page you're reading. the inbox keeps the ones you haven't filed yet
- **structure:** nested tags, markdown notes, reading states, and relations such as `cites`, `extends` and `contradicts`
- **overview:** a citation graph, a tag map and a timeline for each vault
- **finding more:** relations suggested from citations, references and recommendations for a paper, and duplicates caught before they pile up
- **the codex,** where public vaults can be browsed, cited and forked
- **your files stay yours:** pdfs go to your own google drive, and vaults export to bibtex, json and csv
- **keyboard first:** press `?` in the app for every shortcut

---

## // where_it_is_going

not promises, and not in order. the links go to the discussions.

- **Bibbi as a research agent** that finds papers, drafts sections and runs the cli, with your own model key. [try the preview](https://refhub.io/bibbi)
- **relations beyond citations:** papers suggested because they're about the same thing, in a vault ([#307](https://github.com/refhub-io/refhub.io/issues/307)) and across the codex ([#201](https://github.com/refhub-io/refhub.io/issues/201))
- **from papers to an outline:** group a set of papers into a related-work structure ([#97](https://github.com/refhub-io/refhub.io/issues/97))
- **working together:** vault activity in the inbox ([#224](https://github.com/refhub-io/refhub.io/issues/224)), better notifications ([#188](https://github.com/refhub-io/refhub.io/issues/188)), and forks that can take in changes from their original ([#297](https://github.com/refhub-io/refhub.io/issues/297))
- **clearer vault analytics** ([#213](https://github.com/refhub-io/refhub.io/issues/213))

missing something? [open an issue](https://github.com/refhub-io/refhub.io/issues).

---

## // repo_map

| repo | what it is |
|---|---|
| [`refhub.io`](https://github.com/refhub-io/refhub.io) | the web app. start here for issues and ideas |
| [`.netlify`](https://github.com/refhub-io/.netlify) | the api: `/api/v1`, scoped keys, imports, search, sync, pdfs and request logs, and the mcp server for claude, chatgpt and other ai apps |
| [`refhub-extensions`](https://github.com/refhub-io/refhub-extensions) | the browser extension for chrome and firefox |
| [`refhub-cli`](https://github.com/refhub-io/refhub-cli) | the command line, for people, scripts and agents |
| [`refhub-skill`](https://github.com/refhub-io/refhub-skill) | teaches agents to work with refhub |
| [`refhub-paper-drafter`](https://github.com/refhub-io/refhub-paper-drafter) | an agent skill that drafts hci and visualization papers from a vault, every claim tied to a source |
| [`refhub-ascii`](https://github.com/refhub-io/refhub-ascii) | Bibbi for light and dark terminals |
| [`refhub-qr`](https://github.com/refhub-io/refhub-qr) | vault qr codes |
| [`refhub-mcp`](https://github.com/refhub-io/refhub-mcp) | an early mcp experiment, not maintained. replaced by the mcp server in `.netlify` |

---

## // agents

`refhub-skill` lets an agent search, add, tag, relate and export papers. `refhub-paper-drafter` writes from a vault. each repo installs on its own. once installed, `/refhub <what to do>` runs a refhub task and `/refhub paper <what to do>` runs the drafter (in codex: `$refhub …`).

in claude.ai, chatgpt or another chat app, there's nothing to install: connect refhub as a connector ([the guide](https://refhub.io/guides/chat-apps/)) and the app gets its own key with the access you approve.

for coding agents, give the agent its own api key, from `account_settings → api_keys`. a key can be limited to chosen vaults and to reading, adding papers, exporting, or managing vaults. the same page lists the requests it made.

**claude code**
```sh
claude plugin marketplace add https://github.com/refhub-io/refhub-skill
claude plugin install refhub-skill@refhub-skill

claude plugin marketplace add https://github.com/refhub-io/refhub-paper-drafter
claude plugin install refhub-paper-drafter@refhub-paper-drafter
```

<details>
<summary>codex, pi, opencode and other harnesses</summary>

**codex**

add to your Codex plugin marketplace configuration (`~/.agents/plugins/marketplace.json` or project-local), and the same for `refhub-paper-drafter`:
```json
{
  "name": "refhub-skill",
  "source": { "source": "github", "repo": "refhub-io/refhub-skill" },
  "policy": { "installation": "AVAILABLE", "authentication": "ON_INSTALL" },
  "category": "Productivity"
}
```
then `$refhub <what to do>`. each repo also ships its own `.agents/plugins/marketplace.json`, so cloning locally and pointing Codex at the clone works too.

**pi**
```sh
pi install git:github.com/refhub-io/refhub-skill
pi install git:github.com/refhub-io/refhub-paper-drafter
```

**opencode**
```sh
mkdir -p ~/.config/opencode/skills/refhub-skill ~/.config/opencode/commands
curl -o ~/.config/opencode/skills/refhub-skill/SKILL.md \
  https://raw.githubusercontent.com/refhub-io/refhub-skill/main/skills/refhub-skill/SKILL.md
curl -o ~/.config/opencode/commands/refhub.md \
  https://raw.githubusercontent.com/refhub-io/refhub-skill/main/opencode/commands/refhub.md
```
the drafter: copy its `skills/refhub-paper-drafter/` into `~/.config/opencode/skills/` (see its README).

**other harnesses**

anything else (cursor, windsurf, copilot, gemini, …) gets the generic setup: each skill repo's `AGENTS.md` is a full standalone copy of its instructions, and its `skills/*/SKILL.md` folder works in agents that read [agent skills](https://agentskills.io).
```sh
curl -O https://raw.githubusercontent.com/refhub-io/refhub-skill/main/AGENTS.md
```
using a harness you'd like supported properly? open a pull request on the skill's repo.

</details>

---

## // principles

- **structure is explicit.** tags, relations, roles and scopes are real records in the app and the api, not hidden conventions
- **automation stays narrow.** scoped keys, dry runs for imports, bulk writes that are safe to repeat, and a log of every request
- **people and programs sign in differently.** accounts are for people, api keys for scripts and agents
- **the tool gets out of the way.** dense where it helps, quiet everywhere else

---

## // contributing

issues and pull requests are welcome in the repo they belong to. each has a `CONTRIBUTING.md`. good first stops: a site the [extension](https://github.com/refhub-io/refhub-extensions) doesn't read well, or a step in the app that took you longer than it should.

---

free software, [licensed under GPLv3](../LICENSE.md)
