[English](README.en.md) | 日本語

<p align="center">
  <a href="https://github.com/sh-sunfaded">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=680&lines=Freelance+Engineer+%26+OSS+Developer;Memory+Forensics+%26+Low-level+Tooling;AI-native+Systems%2C+Verified+and+Operated" alt="Typing SVG" />
  </a>
</p>

<h3 align="center">Kennedy (sh-sunfaded)</h3>
<p align="center">
  東京のフリーランスエンジニア兼CS学生。設計・検証・運用を重視し、AIを前提とした開発と運用の仕組みを開発中。
  専門は言語処理系と低レイヤー。<br>
  座右の銘は、得体の知れない優れた概念は凡人の枷になる。Zennにて技術発信、バグバウンティでも活動中。
</p>

<p align="center">
  <a href="https://zenn.dev/sunfaded"><img src="https://img.shields.io/badge/Zenn-3EA8FF?style=flat&logo=zenn&logoColor=white" alt="Zenn" /></a>
  <a href="https://github.com/sh-sunfaded"><img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://myweb-six-self.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-6C5CE7?style=flat" alt="Portfolio" /></a>
  <a href="https://x.com/SH_mamanaranai"><img src="https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white" alt="X" /></a>
</p>

---

## Featured — 代表作

### 雪月花 — メモリフォレンジック3工具

変化点の特定から、展開、関数表の解析までを、静的・オフラインでつなぐ3つのツールです。

```
izayoi（変化点を特定）  →  Toka（展開）  →  Sekka（関数表を引く）
```

| ツール | 説明 |
|:---|:---|
| [izayoi](https://github.com/sh-sunfaded/izayoi) | 複数時点のメモリダンプを比較し、静的・一時的に書き換わる・暗号化領域を分類 |
| [Toka](https://github.com/sh-sunfaded/Toka) | KONN形式イメージを、自己復号パッカーとVM展開まで静的・オフラインで展開 |
| [Sekka](https://github.com/sh-sunfaded/Sekka) | x64 PEの例外テーブル(.pdata)から関数境界・例外ハンドラを静的解析 |

### memory_api — 運用中

[memory_api](https://github.com/sh-sunfaded/memory_api) は、AIの記憶に信頼をつけて保存するREST APIです。自分で運用しています。

---

## Try it — すぐ触れる

コマンドを1つ打てば動きを確認できます。

```sh
# Mikoto: この環境で何が使えるかを判定（nix環境を前提とします）
nix profile add --no-write-lock-file github:sh-sunfaded/Mikoto#mikoto
mikoto probe
```

[Mikoto](https://github.com/sh-sunfaded/Mikoto) は、Scala Native製のメモリリーク診断ツールです。

---

## Other Tools — その他の公開ツール

自分で活用しているツールを公開中。検証を重視して作っています。

| ツール | 説明 |
|:---|:---|
| [rinka](https://github.com/sh-sunfaded/rinka) | Firefoxを操作する読み取り専用MCPコネクタ |
| [hotaru](https://github.com/sh-sunfaded/hotaru) | Firefoxの通信を記録するrinkaを補助するMCPツール |
| [contrast-css](https://github.com/sh-sunfaded/contrast-css) | モノクロで表現するCSSライブラリ |

品質検査: SonarCloud（SonarQube Cloud）で静的解析と Quality Gate を運用

---

## In Development — 開発中 🚧

実験中のプロジェクトです。未完成のため、仕様や動作は変わる可能性があります。

| プロジェクト | 説明 | 状況 |
|:---|:---|:---|
| [Fluorite](https://github.com/sh-sunfaded/Fluorite) | Scala Native製GPU描画ターミナルエミュレータ | 🚧 開発中 |
| [ume-lisp](https://github.com/sh-sunfaded/ume-lisp) | S式と双方向型付けを採用したAIネイティブな自作プログラミング言語 | 🚧 開発中 |
| [zuse](https://github.com/sh-sunfaded/zuse) | ドイツ語をプログラミング言語として解釈・実行する処理系 | 開発中 |
| [statute_city](https://github.com/sh-sunfaded/statute_city) | Unity製、法律を書いて街づくりするゲーム | 開発中 |

---

## 最近の動向

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sh-sunfaded&theme=prussian" alt="Most Commit Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sh-sunfaded&theme=prussian" alt="Repos per Language" />
</p>

---

## Writing — 技術発信

技術記事は [Zenn](https://zenn.dev/sunfaded) で公開しています。
