English | [日本語](README.md)

<p align="center">
  <a href="https://github.com/sh-sunfaded">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=680&lines=AI-native+Game+Developer;Memory+API+in+Production;Reproducible+Definitions+%26+Multi-layer+Inspection" alt="Typing SVG" />
  </a>
</p>

<h3 align="center">Kency (sh-sunfaded)</h3>
<p align="center">
  Freelance engineer and CS student in Tokyo. I value design, verification, and operation, and am building development and operation systems that assume AI.<br>
  Specialties: language processors and low layers.<br>
  My motto: superior concepts of unknown origin become shackles for ordinary people. I publish technology on Zenn and am also active in bug bounties.
</p>

<p align="center">
  <a href="https://zenn.dev/sunfaded"><img src="https://img.shields.io/badge/Zenn-3EA8FF?style=flat&logo=zenn&logoColor=white" alt="Zenn" /></a>
  <a href="https://github.com/sh-sunfaded"><img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://myweb-six-self.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-6C5CE7?style=flat" alt="Portfolio" /></a>
  <a href="https://x.com/SH_mamanaranai"><img src="https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white" alt="X" /></a>
</p>

---

## Featured — memory_api

A memory REST API for AI agents that stores memories with evidence and history. In production myself.

- **golden evaluation**: 30 verification questions, 0 wrong answers
- **409 threshold 0.85**: Pair distribution measured for validity
- **Production metrics**: rate limit / TTL scavenge
- **Infrastructure**: Sakura VPS + AI Engine

---

## Next — Blindness Touch (AI×RPG)

An RPG where player actions accumulate as multi-dimensional weights. In development with Unity + memory_api integration.

- Initial state is a fully identical "unchanging baseline" with fixed random seed
- Built-in SLM is limited to a closed proposal role, consistency guaranteed by game-side logic
- Ending determination is deterministic via weight space thresholds and clustering
- Two connections with memory_api (development + world memory)

---

## Skills

| Tech | Level | Related Projects |
|:---|:---|:---|
| Unity / C# | In progress | Blindness Touch |
| TypeScript / React | daily | rinka, hotaru, myweb |
| Python | daily | memory_api, analysis tools |
| Scala / Scala Native | strong | UmeLisp, Fluorite, Mikoto, Solfege |
| Scala.js | daily | myweb, safe-memo |
| NixOS | daily | All dev environments |
| GitHub Actions | daily | CI/CD all repos |

---

## Approach

> "Making unstable things work through reproducible definitions (NixOS flake) and multi-layer mechanical inspection"

| Layer | Method |
|:---|:---|
| Reproducible definitions | NixOS flake for environment pinning |
| Change detection | env-check.sh idempotency, md5 ledger |
| Recovery from failure | doctor one-command recovery, generations |
| Artifact round-trip verification | sdist/wheel, npm tarball md5 matching |

---

## Open Source Tools

Tools I use myself, published. Built with an emphasis on verification.

| Tool | Overview |
|:---|:---|
| [rinka](https://github.com/sh-sunfaded/rinka) | Firefox read-only MCP connector |
| [hotaru](https://github.com/sh-sunfaded/hotaru) | Request header observation MCP tool (mini version of rinka) |
| [Mikoto](https://github.com/sh-sunfaded/Mikoto) | Linux memory leak one-shot diagnostic CLI. Single native binary, v0.1.0 released |
| [contrast-css](https://github.com/sh-sunfaded/contrast-css) | A CSS library that expresses everything in monochrome |

---

## Try it

You can see the behavior with a single command.

```sh
# Mikoto: judge what this environment can do (assumes a nix environment)
nix profile add --no-write-lock-file github:sh-sunfaded/Mikoto#mikoto
mikoto probe
```

---

## Writing

I publish technical articles on [Zenn](https://zenn.dev/sunfaded).

---

## Recent Developments

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sh-sunfaded&theme=prussian" alt="Most Commit Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sh-sunfaded&theme=prussian" alt="Repos per Language" />
</p>
