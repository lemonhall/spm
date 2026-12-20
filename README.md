# spm

Skill Package Management / Skill Package Manager.

## Dev

- Run tests: `npm test`
- Run CLI: `node ./src/cli.js --help`
- Backlog: `BACKLOG.md`

## MVP workflow (file registry)

1) Create a skill package (in a directory whose name equals `SKILL.md` frontmatter `name`):

- `spm init`
- `spm pack`

2) Publish to a local registry folder:

- `spm publish --registry E:\skill-registry`

3) Install into a project (creates `.spm/skills/<entry-skill>/deps/...`):

- `spm add @scope/dep-skill@latest --registry E:\skill-registry`
- `spm install --registry E:\skill-registry`

## Host integration

- Host contract doc: `HOST_CONTRACT.md`
- Optional flatten export (if host cannot resolve nested deps): `spm export --out <dir>`

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
