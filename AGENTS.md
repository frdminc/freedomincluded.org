# AGENTS.md — frdminc/freedomincluded.org

`CLAUDE.md` is a symlink to this file. Human overview: [README.md](README.md).

Static website for [freedomincluded.org](https://freedomincluded.org). Its main job is to link prominently to [fiefd.com](https://fiefd.com); the history section sits at the bottom.

## Rules

1. Public only: no secrets, hostnames, private paths, credentials, email addresses that are not yet live, or private screenshots.
2. Only verified history. Each historical claim on the page needs a public source linked from the page. Do not claim a current legal entity until it has been formed, and keep the corporate form (LLC, B Corp) out of names and headlines. That is why the domain is `.org`: it stays accurate whatever the structure becomes (operator, 2026-12-18).
3. No JavaScript, trackers or third-party embeds. Images live in `site/img/`, optimized and credited.
4. VMs: never say "no VMs". If it comes up, say VMs are optional, and only as a side note.
5. Every new file needs REUSE coverage (`REUSE.toml`); CI runs `reuse lint` and zizmor. Keep workflow actions pinned to 40-hex SHAs with least-privilege `permissions:`.
6. Work in a claimed worktree or branch and open a PR; do not push straight to `main`.
7. Maintain `/unlinked/` (`site/unlinked/index.html`): whenever a page that is not linked from the homepage is added, renamed, or removed under `site/`, update `site/unlinked/index.html` in the same PR so it lists every otherwise-unlinked page. `/unlinked/` itself stays unlinked from the homepage.

## Planned

- A GnuPG-signed statement on the site so visitors can check the owner's identity.
