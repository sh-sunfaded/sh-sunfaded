English | [日本語](README.md)

<p align="center">
  <a href="https://github.com/sh-sunfaded">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=680&lines=Freelance+Engineer+%26+OSS+Developer;Memory+Forensics+%26+Low-level+Tooling;AI-native+Systems%2C+Verified+and+Operated" alt="Typing SVG" />
  </a>
</p>

<h3 align="center">Kennedy (sh-sunfaded)</h3>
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

## Featured

### Yukigetsuka — three memory-forensics tools

Three tools that connect, statically and offline, from locating changed regions to unpacking to analyzing function tables.

```
izayoi (locate changed regions)  →  Toka (unpack)  →  Sekka (read function tables)
```

| Tool | Overview |
|:---|:---|
| [izayoi](https://github.com/sh-sunfaded/izayoi) | Compares multi-timestamp memory dumps and classifies static, transient, and encrypted regions |
| [Toka](https://github.com/sh-sunfaded/Toka) | Statically and offline unpacks KONN-format images through self-decoding packer and VM stages |
| [Sekka](https://github.com/sh-sunfaded/Sekka) | Static analysis of x64 PE exception tables (.pdata) to recover function boundaries and exception handlers |

### memory_api — in production

[memory_api](https://github.com/sh-sunfaded/memory_api) is a memory REST API for AI agents, with evidence, history, and audit. I run it myself (Sakura VPS).

---

## Try it

You can see the behavior with a single command.

```sh
# Mikoto: judge what this environment can do (assumes a nix environment)
nix profile add --no-write-lock-file github:sh-sunfaded/Mikoto#mikoto
mikoto probe
```

[Mikoto](https://github.com/sh-sunfaded/Mikoto) is a one-shot Linux memory-leak diagnostic CLI. Single native binary built with Scala Native, v0.1.0 released.

---

## Other Tools

Tools I use myself, published. Built with an emphasis on verification.

| Tool | Overview | Tech |
|:---|:---|:---|
| [rinka](https://github.com/sh-sunfaded/rinka) | Firefox read-only MCP connector. 19 tools, 8 security house rules | TypeScript / WebExtension |
| [hotaru](https://github.com/sh-sunfaded/hotaru) | Request header observation MCP tool (mini version of rinka) | TypeScript |
| [contrast-css](https://github.com/sh-sunfaded/contrast-css) | A CSS library that expresses everything in monochrome | CSS |

Quality inspection: static analysis and Quality Gate operation with SonarCloud (SonarQube Cloud)

---

## In Development 🚧

Experimental projects. They are unfinished, so specs and behavior may change.

| Project | What it is | Status |
|:---|:---|:---|
| [Fluorite](https://github.com/sh-sunfaded/Fluorite) | GPU-rendered terminal emulator in Scala Native (aiming for feature parity with alacritty) | 🚧 In development |
| [ume-lisp](https://github.com/sh-sunfaded/ume-lisp) | An AI-native programming language of my own, built on S-expressions and bidirectional typing | 🚧 In development |
| [zuse](https://github.com/sh-sunfaded/zuse) | A language processor that interprets and runs German as a programming language | In development |
| [statute_city](https://github.com/sh-sunfaded/statute_city) | A Unity game where you write laws to build a city | In development |

---

## Recent Developments

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sh-sunfaded&theme=prussian" alt="Most Commit Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sh-sunfaded&theme=prussian" alt="Repos per Language" />
</p>

---

## Writing

I publish technical articles on [Zenn](https://zenn.dev/sunfaded).
