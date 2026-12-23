English | [日本語](README.md)

<p align="center">
  <a href="https://github.com/sh-sunfaded">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=680&lines=Freelance+Engineer+%26+OSS+Developer;Shipping+tools+the+community+actually+uses;24%2B+public+repos%2C+countless+experiments%2C+one+coffee" alt="Typing SVG" />
  </a>
</p>

<h3 align="center">Kennedy (sh-sunfaded)</h3>
<p align="center">
  Freelance engineer and CS student in Tokyo. I value design・verification・operation, and am building development and operation systems that assume AI.<br>
  Specialties: language processors and low layers.<br>
  My motto: superior concepts of unknown origin become shackles for ordinary people. I publish technology on Zenn and also active in bug bounties.
</p>

<p align="center">
  <a href="https://zenn.dev/sunfaded"><img src="https://img.shields.io/badge/Zenn-3EA8FF?style=flat&logo=zenn&logoColor=white" alt="Zenn" /></a>
  <a href="https://github.com/sh-sunfaded"><img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://myweb-six-self.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-6C5CE7?style=flat" alt="Portfolio" /></a>
  <a href="https://x.com/SH_mamanaranai"><img src="https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white" alt="X" /></a>
</p>

---

## Recent Developments

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sh-sunfaded&theme=prussian" alt="Most Commit Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sh-sunfaded&theme=prussian" alt="Repos per Language" />
</p>

---

## Open Source Tools

Tools I use myself, published. Built with an emphasis on verification.

| Tool | Overview | Tech |
|:---|:---|:---|
| [rinka](https://github.com/sh-sunfaded/rinka) | Firefox read-only MCP connector. 19 tools, 8 security house rules | TypeScript / WebExtension |
| [hotaru](https://github.com/sh-sunfaded/hotaru) | Request header observation MCP tool (mini version of rinka) | TypeScript |
| [Sekka](https://github.com/sh-sunfaded/Sekka) | Static analysis of x64 PE exception tables (.pdata) to recover function boundaries and exception handlers | Python |
| [izayoi](https://github.com/sh-sunfaded/izayoi) | Compares multi-timestamp memory dumps and classifies static, transient, and encrypted regions | Python |
| [Toka](https://github.com/sh-sunfaded/Toka) | Statically and offline unpacks KONN-format images through self-decoding packer and VM stages | Python |
| [Mikoto](https://github.com/sh-sunfaded/Mikoto) | Linux memory leak one-shot diagnostic CLI. Single native binary, v0.1.0 released | Scala Native |

The Sekka, Izayoi, and Toka tools connect in a memory-forensics workflow: Izayoi identifies changed regions, Toka unpacks them, and Sekka analyzes the resulting function tables.

---

## Projects

Projects I built and operate myself:

Quality inspection: static analysis and Quality Gate operation with SonarCloud (SonarQube Cloud)

| Project | What it is | Status |
|:---|:---|:---|
| [memory_api](https://github.com/sh-sunfaded/memory_api) | Memory REST API for AI agents. With evidence・history・audit | In production (Sakura VPS) |
| [Fluorite](https://github.com/sh-sunfaded/Fluorite) | GPU-rendered terminal emulator (aiming for feature parity with alacritty) | Under Scala Native development |

---

## Try it

You can see the behavior of my representative work with a single command.

```sh
# Mikoto: judge what this environment can do (assumes a nix environment)
nix profile add --no-write-lock-file github:sh-sunfaded/Mikoto#mikoto
mikoto probe
```

---

## Writing & Community
