---
tags: [meta, agents, governance]
---

# AGENTS.md — Governance Rules for AI Agents

This repository contains **bilingual resumes in PT and EN** (tech/product/data, product architecture, product & technical support, data & business, data & analytics, communication & public relations, socio-environmental tech and socio-environmental institutional), a **narrative README**, and validation integrated with **StenioSentinel**.

When modifying any file in this repository, follow these rules without exception:

## 🔄 Consistency Between Files

1. **Review README.md** — every new experience, event or achievement added to any CV must be reflected in the README section "Narrativa" (PT and EN). If it is not, the README is out of date.

2. **Review ALL relevant versions** — a change in `02-socioambiental` may be relevant to `01-tech`. Example: adding a CNPCT event report to 02-socioambiental means 01-tech must mention it too if it is relevant to that profile.

3. **Keep PT and EN in sync** — if you added content in Portuguese, create the English version in the corresponding file in `en-us/`. Review the translation: technical terms and names of Brazilian institutions may stay in Portuguese with an English explanation on first occurrence.

4. **Specific sub-versions** — the files `02-socioambiental-nichado-br.md` (PT) and `02-socioenvironmental-niche-en.md` (EN) are sub-versions for institutional contexts. Changes in `02-socioambiental-tech-br.md` / `02-socioenvironmental-tech-en.md` that are relevant to this profile (government event reports, liaison with public bodies, experience with traditional communities) must be replicated in the corresponding sub-version.

5. **README narrative** — the section "O Fio da Meada" / "The Thread" tells the author's path as a story. New experiences do not need a whole paragraph, but must be mentioned if they are a career milestone.

## ✅ Mandatory Verification

6. **Run `./scripts/stenio_check` before every commit** — the check covers structure, links, tags and integrity. Validation is done by the unified **StenioSentinel** (`stenio --scope vault`). Never commit without running it.

7. **Integrated governance through StenioSentinel** — the Rust system is available as `stenio` (installed on PATH). Use `./scripts/stenio_check` or call `stenio` directly. General rules follow the universal governance conventions of the ecosystem.

8. **README as the narrative source of truth** — the section "Narrativa" is the only place where the story is told continuously. The CVs are cuts for specific audiences. If new information is added to a CV, check whether it deserves a place in the README narrative.

## 🤖 CI and Deploy Key

9. **CI runs the same unified kernel** — the workflow `.github/workflows/ci.yml` checks out SUMAENIMA-HUB (the private StênioKernel repository) through an SSH deploy key and runs `steniocheck --tag resume --scope static --format github`. Agents must **never** modify, remove or work around the CI checks.

10. **The secret `STENIOCHECK_SSH_KEY` is untouchable** — the private SSH key is stored as a GitHub Actions secret and is used only by `actions/checkout` to access SUMAENIMA-HUB. Agents must **not** read, change, remove or expose this secret in any way. The matching public key is registered as a read-only deploy key on SUMAENIMA-HUB.
