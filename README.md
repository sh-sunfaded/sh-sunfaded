[English](README.en.md) | 日本語

<p align="center">
  <a href="https://github.com/sh-sunfaded">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=680&lines=Freelance+Engineer+%26+OSS+Developer;Shipping+tools+the+community+actually+uses;25%2B+public+repos%2C+countless+experiments%2C+one+coffee" alt="Typing SVG" />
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

## 最近の動向

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sh-sunfaded&theme=prussian" alt="Most Commit Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sh-sunfaded&theme=prussian" alt="Repos per Language" />
</p>

---

## Open Source Tools — 公開ツール群

自分で活用しているツールを公開中。検証を重視して作っています。

| ツール | 概要 | 技術 |
|:---|:---|:---|
| [rinka](https://github.com/sh-sunfaded/rinka) | Firefoxを読み取り専用MCPコネクタ化。19工具、保安家規8箇条 | TypeScript / WebExtension |
| [hotaru](https://github.com/sh-sunfaded/hotaru) | リクエストヘッダー観測MCPツール（rinka小型版） | TypeScript |
| [Sekka](https://github.com/sh-sunfaded/Sekka) | x64 PE の例外メタデータ（.pdata）から関数境界を復元し、unwind 情報を検証する静的解析ツール。対象を実行せずオフラインで動く | Python |
| [izayoi](https://github.com/sh-sunfaded/izayoi) | 同一プロセスの時点違いのメモリダンプを比較し、ページを static / transient / encrypted に分類 | Python |
| [Toka](https://github.com/sh-sunfaded/Toka) | アーカイブ形式イメージの静的アンパック。復号を可逆変換として実装し、往復検証つき | Python |
| [Mikoto](https://github.com/sh-sunfaded/Mikoto) | Linuxメモリリーク ワンショット診断CLI。単一ネイティブバイナリ、v0.1.0リリース済み | Scala Native |
| [contrast-css](https://github.com/sh-sunfaded/contrast-css) | 純白/純黒のコントラストのみで作る依存なしCSSライブラリ。33個の.ct-*クラス | CSS |

---

## Projects — 自分のプロジェクト

自分で作って運用しているプロジェクト：

品質検査: SonarCloud（SonarQube Cloud）で静的解析と Quality Gate を運用

| プロジェクト | 何なのか | 状況 |
|:---|:---|:---|
| [memory_api](https://github.com/sh-sunfaded/memory_api) | AIエージェント向け記憶REST API。根拠・履歴・監査つき | 本番運用中（さくらのVPS） |
| [Fluorite](https://github.com/sh-sunfaded/Fluorite) | GPU描画のターミナルエミュレータ（alacritty との機能パリティを目標） | Scala Native開発中 |
| [ume-lisp](https://github.com/sh-sunfaded/ume-lisp) | S式・双方向型付け・エフェクト検査を備えた自作言語（Scala 3、JSバックエンド付き） | P0+P1実装済み |
| [statute_city](https://github.com/sh-sunfaded/statute_city) | 法を自由に記述すると反映されるシティ建築シミュレーション（Unity、決定論的C#コアとバッチ検査付き） | 開発中 |
| [zuse](https://github.com/sh-sunfaded/zuse) | 正しいドイツ語を1行ずつ解釈・実行する対話型処理系（Scala 3） | Phase 0+1 |

---

## Try it — すぐ触れる

代表作はコマンドを1つ打てば動きを確認できます。

```sh
# Mikoto: この環境で何が使えるかを判定（nix環境を前提とします）
nix profile add --no-write-lock-file github:sh-sunfaded/Mikoto#mikoto
mikoto probe
```

---

## Writing & Community
