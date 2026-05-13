# Third-Party Skills — Removed from Selenite

Removed during global skill migration (2026-05-13).
These were project-scoped across multiple directories. Reinstall from official sources as needed.

---

## JuliusBrussee/caveman

Source: https://github.com/JuliusBrussee/caveman
Install (all agents): `curl -fsSL https://raw.githubusercontent.com/JuliusBrussee/caveman/main/install.sh | bash`
Install (Claude Code only): `claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman`

Skills:
- caveman
- caveman-commit
- caveman-compress
- caveman-help
- caveman-review
- caveman-stats
- cavecrew
- compress

Project files removed (all caveman-generated):
- caveman.skill (root)
- .caveman-setup.md (root)
- skills-lock.json (root)
- .claude-plugin/ (dir)
- .clinerules/ (dir)
- .gemini-extensions/ (dir)
- .codex/ (dir — contained hooks.json for auto-activation)
- .agents/plugins/caveman-always-on.txt

---

## nextlevelbuilder/ui-ux-pro-max-skill

Source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
Install: see repo README

Skills:
- ckm:banner-design
- ckm:brand
- ckm:design
- ckm:design-system
- ckm:slides
- ckm:ui-styling
- ui-ux-pro-max

---

## Unknown Origin

Source not identified — no lock file entry, no author metadata.
Locate original install source before reinstalling.

Skills:
- frontend-design (has a LICENSE.txt — check original install)
- grill-me

---

## Notes

- Copilot has no global skill mechanism. Skills are always project-level.
- For Codex global install: `npx skills add <skill>` (requires skill to have codex plugin manifest)
- For Gemini global install: `gemini extensions install <source>` (requires gemini-extension.json)
- caveman covers Claude Code, Codex, Gemini, Cline, Copilot, and 30+ other agents via install.sh
