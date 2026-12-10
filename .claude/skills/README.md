# Claude Code skills for this site

These skills are loaded automatically by Claude Code when it works in this
repository. They push Claude toward distinctive, accessible, fast UI work on
this Next.js + Vercel portfolio. None of them change site code on their own.

All of them are copied unmodified from well-known open-source repositories
(except folder renames noted below). Their contents were reviewed before
adding: no hidden instructions, no credential access, and no network calls
except the one noted for Impeccable.

| Skill | What it is for | Source (commit) | License |
|---|---|---|---|
| `impeccable` (+ 5 helper agents in `.claude/agents/impeccable-*.md`) | Design direction, critique, audit, polish, typography, color, layout, motion. Run `/impeccable critique <target>` or `/impeccable audit <target>`. | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) @ `06493d7` (skill v4.13.7) | Apache-2.0 |
| `frontend-design` | Anthropic's official skill for distinctive, production-grade frontend design (avoids generic "AI look"). | [anthropics/skills](https://github.com/anthropics/skills) @ `c82f95b` | Apache-2.0 |
| `webapp-testing` | Anthropic's official skill for testing the running site with Playwright (screenshots, console logs, interactions). | [anthropics/skills](https://github.com/anthropics/skills) @ `c82f95b` | Apache-2.0 |
| `web-design-guidelines` | Reviews UI code against Vercel's Web Interface Guidelines (a11y, forms, focus, motion, typography). Rules are bundled, no network fetch. | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) @ `5a37a63` | MIT |
| `vercel-react-best-practices` | Vercel Engineering's React / Next.js performance rules (70 rules). Folder renamed from `react-best-practices` to match the skill's own name. | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) @ `5a37a63` | MIT |
| `accessibility` | WCAG 2.2 audit and fixes. | [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) @ `afa8da9` | MIT |
| `performance` | Loading speed and resource optimization. | same | MIT |
| `core-web-vitals` | LCP, INP, CLS fixes. | same | MIT |
| `seo` | Meta tags, structured data, crawlability. | same | MIT |
| `best-practices` | Security headers, modern APIs, code quality. | same | MIT |
| `web-quality-audit` | Runs a full Lighthouse-style quality audit across the categories above. | same | MIT |

License texts: Apache-2.0 skills ship their `LICENSE` / `LICENSE.txt`
alongside. Addy Osmani's skills each carry a copy of the repo's MIT `LICENSE`.
Vercel's repository declares MIT in its README and in the skill front matter.

## Impeccable notes

- `scripts/impeccable` is a small launcher. On first use it downloads the
  Impeccable engine binary from the project's official GitHub releases and
  verifies it against the SHA-256 digests in `scripts/engine-checksums.txt`.
  The binary goes to `scripts/bin/`, which is git-ignored.
- Impeccable's optional auto-check hooks are **not** enabled here. Turn them on
  later with `/impeccable hooks` if you want design checks after every edit.

## Updating

Update a skill by copying its folder again from the source repository at a
newer commit, then review the diff and update the commit in this table.
Impeccable can also be updated with `npx impeccable install`.
