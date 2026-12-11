# ECC: the Claude Code setup with 300,000+ stars

You commented "ECC," so here's the setup.

**The repo:** [github.com/affaan-m/ECC](https://github.com/affaan-m/ECC) (free, MIT licensed)

ECC turns Claude Code into a whole dev team: 71 agents and 314 skills, plus hooks, memory and security scanning. It was built at the Claude Code Hackathon (Cerebral Valley x Anthropic).

## What's inside

| Part | What it does |
|---|---|
| **Agents** | Planning, code review, fixing broken builds, security |
| **Skills** | Testing, research, docs, frontend and more |
| **Hooks + memory** | Run checks automatically and keep context between sessions |
| **AgentShield** | Security scanning for your agent setup |
| **Adapters** | Also works with Codex, Cursor, OpenCode, Gemini and Antigravity |

## What you need

- Node.js 18 or newer
- Git
- Claude Code 2.1 or newer

## Setup

Run the guided setup in your terminal:

```
npx ecc-universal@2.2.3 setup
```

It walks you through installing the `ecc@ecc` plugin for Claude Code. Pick **one** install method, and don't stack a manual install on top of the plugin.

**Want it lighter?** This installs the rules, agents and core workflows without the hooks:

```
npx ecc-universal@2.2.3 install --profile minimal --target claude
```

The version number changes often. Check the [repo's install section](https://github.com/affaan-m/ECC#install-ecc) for the latest one.

## Good to know

- **Install only from official sources:** the GitHub repo, the npm packages `ecc-universal` and `ecc-agentshield`, or [ecc.tools](https://ecc.tools). The README warns that unofficial copies may contain malware.
- 314 skills is a lot. If you only want a few things, start with the minimal profile and add more later.

---

Made by [@shubham_gunjal_ai](https://instagram.com/shubham_gunjal_ai). I'm not affiliated with ECC. All credit to its creator, affaan-m.
