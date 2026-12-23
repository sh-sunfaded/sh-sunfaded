# English | [日本語](README.md)

<p align="center">
  <a href="https://github.com/sh-sunfaded">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=26&duration=2600&pause=1100&color=58A6FF&center=true&vCenter=true&width=680&lines=AI-native+Game+Developer;Memory+API+in+Production;Reproducible+Definitions+%26+Multi-layer+Inspection" alt="Typing SVG" />
  </a>
</p>

<h3 align="center">米山賢伸 (sh-sunfaded)</h3>
<p align="center">
  東京のフリーランスエンジニア兼CS学生。設計・検証・運用を重視し、AIを前提とした開発と運用の仕組みを開発中。<br>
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

## Featured — memory_api

AIエージェントの記憶に「根拠と履歴」を付けて保存するREST API。自分で本番運用しています。

- **golden評価**: 検証30問・誤答0
- **409閾値0.85**: 全ペア分布実測による妥当性確認
- **本番実測**: rate limit / TTL scavenge
- **インフラ**: Saura VPS + AI Engine

---

## Next — Blindness Touch (AI×RPG)

プレイヤーの行動が多次元の重みとして蓄積されるRPG。Unity + memory_api 連携で開発中。

- 初期状態は乱数シード固定で完全同一の「変わらない基準点」
- 組み込みSLMは閉じた提案役に限定、整合性はゲーム側ロジックが担保
- エンディング判定は重み空間の閾値とクラスタリングで決定論的
- memory_api との2接続（開発面 + 世界記憶）

---

## Skills

| 技術 | レベル | 関連プロジェクト |
|:---|:---|:---|
| Unity / C# | 製作中 | Blindness Touch |
| TypeScript / React | daily | rinka, hotaru, myweb |
| Python | daily | memory_api, 解析ツール |
| Scala / Scala Native | strong | UmeLisp, Fluorite, Mikoto, Solfege |
| Scala.js | daily | myweb, safe-memo |
| NixOS | daily | 全開発環境 |
| GitHub Actions | daily | CI/CD 全 repo |

---

## Approach

> 「安定性の低いものを、再現性のある定義(NixOS flake)と多層の機械検査で成り立たせる」

| 層 | 手法 |
|:---|:---|
| 定義の再現性 | NixOS flake で環境を固定 |
| 変化の検知 | env-check.sh イディポテンシー、md5 台帳 |
| 障害からの復帰 | doctor の1コマンド復帰・世代管理 |
| 成果物の往復検証 | sdist/wheel・npm tarball の md5 照合 |

---

## Open Source Tools

自分で活用しているツールを公開中。検証を重視して作っています。

| ツール | 説明 |
|:---|:---|
| [rinka](https://github.com/sh-sunfaded/rinka) | Firefoxを操作する読み取り専用MCPコネクタ |
| [hotaru](https://github.com/sh-sunfaded/hotaru) | Firefoxの通信を記録するrinkaを補助するMCPツール |
| [Mikoto](https://github.com/sh-sunfaded/Mikoto) | Scala Native製、メモリリーク診断ツール |
| [contrast-css](https://github.com/sh-sunfaded/contrast-css) | モノクロで表現するCSSライブラリ |

---

## Try it — すぐ触れる

コマンドを1つ打てば動きを確認できます。

```sh
# Mikoto: この環境で何が使えるかを判定（nix環境を前提とします）
nix profile add --no-write-lock-file github:sh-sunfaded/Mikoto#mikoto
mikoto probe
```

---

## Writing — 技術発信

技術記事は [Zenn](https://zenn.dev/sunfaded) で公開しています。

---

## Recent Developments

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=sh-sunfaded&theme=prussian" alt="Most Commit Language" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sh-sunfaded&theme=prussian" alt="Repos per Language" />
</p>
