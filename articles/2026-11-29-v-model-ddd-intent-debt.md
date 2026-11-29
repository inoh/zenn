---
title: "AI時代こそV字モデル ― 要件は人間とDDDで握り、意図負債はログで防ぐ"
emoji: "🔻"
type: "idea"
topics: ["ai", "ddd", "agile", "claudecode", "設計"]
published: true
---

## はじめに

AI エージェントで開発するようになってから、私は一周回って **V字モデルがしっくりくる** と感じています。

ウォーターフォールの象徴として敬遠されがちな V字モデルですが、「左側で決めたことを、右側の同じ高さで検証する」という構造そのものは、AI にコードを書かせる時代にこそ効いてきます。一方で、従来の V字と同じ配分で人間が全工程を担う必要はもうありません。

この記事では、次の3点を私の考え方として整理します。

1. V字の **中段（基本設計 → 実装 → 結合テスト）は AI の作業領域** になり、人間は手を動かさない。ただし承認ゲートは残す
2. V字の **上段（ユーザー要求・要件定義）は従来以上に人間の仕事** になる。ここは DDD とアジャイルのハイブリッドで回す
3. すべての経緯を **人間が読める形でログに残し、必ずチェックする**。そうしないと「意図負債」が溜まる

主張だけでは説得力がないので、2026年に出た論文・一次ソースで裏付けを取りながら進めます。

## V字モデルのどこが変わるのか

まず全体像です。従来の V字モデルを、AI 時代の役割分担で塗り分けるとこうなります。

```mermaid
flowchart LR
  subgraph L[左: 決める]
    A[ユーザー要求<br/>人間が全力投球] --> B[要件定義<br/>人間 + AI補助]
    B --> C[ドメインモデリング<br/>AIが叩き台・人間がレビュー]
    C --> D[基本設計・詳細設計<br/>AI]
    D --> E[実装<br/>AI]
  end
  subgraph R[右: 確かめる]
    E --> F[単体・結合テスト<br/>AI]
    F --> G[システムテスト<br/>AI実行・人間が判定]
    G --> H[受け入れテスト<br/>人間と顧客]
  end
  A -. 対応 .- H
  B -. 対応 .- G
  D -. 対応 .- F
```

ポイントは「上に行くほど人間の比重が上がり、下に行くほど AI の比重が上がる」ことです。従来は V字の底（実装）に一番人手がかかっていましたが、今はそこが一番安くなりました。そのぶん、**上段で決めた内容の誤りが、AI の速度でそのまま大量のコードに増幅される** リスクが生まれています。

要求や要件定義まで AI に任せてしまうと、整ったドキュメントと動くコードは手に入っても、「顧客が本当に欲しかったものとは違う、とんでもシステム」ができあがりかねません。

## 研究もほぼ同じ方向を向いている

「V字 × AI エージェント」は私だけの思いつきではなく、2026年に入って論文レベルで議論が出てきています。

### Agile V：V字の検証とアジャイルの反復を1つのループに

Koch と Wellbrock による [Agile V（arXiv:2602.20684, 2026年2月）](https://arxiv.org/abs/2602.20684) は、アジャイルの反復と V-Model の検証を連続したループにまとめ、要件・設計・実装・テスト・コンプライアンスをそれぞれ専門の AI エージェントに担当させるフレームワークです。その全体が、論文の言葉では

> governed by mandatory human approval gates

とされています。AI が全工程を担当しても、**人間の承認ゲートは必須** という設計です。

ただし評価は、約500行・要件8件の HIL（Hardware-in-the-Loop）システム1件のフィージビリティ検証にとどまります。著者自身も第三者による再現を求めているので、数値よりも「構造の提案」として読むのがよいと思います。

### Agentic Agile-V：AI は規律を不要にしない

同じ著者による続編 [Agentic Agile-V（arXiv:2605.20456, 2026年5月）](https://arxiv.org/abs/2605.20456) は、実証ではなく既存研究の整理と提案の論文です。主張ははっきりしていて、エージェント型 AI はエンジニアリングの規律を不要にするのではなく、

> it increases the value of requirements, constraints, traceability, independent verification, and human approval.

と述べています。さらに、問題の中心はもはやプロンプトエンジニアリングではなく「エンジニアリングのプロセス管理」だとしています。

この論文で私が注目しているのは、**conversation-to-contract gate**（会話を契約に変換するゲート）という考え方です。顧客との会話を、検証可能な要件という「契約」に落とす段階にゲートを置く。これはまさに、V字の上段を人間が握るべき理由そのものです。

## 中段は「作業不要・ゲートは残す」

ここで、冒頭の1点目を正確に書いておきます。

私は当初「基本設計 → プログラミング → 結合テストのラインは AI がやるので実質不要」と考えていました。ただ、調べてみると **「人間が手を動かさなくてよい」と「人間が検証しなくてよい」は別物** だと分かりました。根拠は次の章の DDD 自動化の実証研究です。

結論としては、こう分けて考えています。

| 工程 | 作業 | 人間の関わり方 |
| --- | --- | --- |
| 基本設計・詳細設計 | AI | 上段の要件・ドメインモデルと矛盾していないかをゲートで承認 |
| 実装 | AI | 原則読まない。テスト結果と差分の要約で判断する |
| 単体・結合テスト | AI | テストが要件に対応しているか（トレーサビリティ）だけ確認 |

中段は「AI に作らせて、人間は通すか止めるかだけを決める」層です。ゲートを外すのではなく、**ゲートで見るものを要件との対応関係に絞る** ことで人間の負荷を下げます。

## 上段は DDD × アジャイルで人間が握る

### ユーザー要求：会話と図示に全力投球

ユーザー要求の段階で人間がやるべきことは、**顧客と会話し、図にして、人間同士が同じものを理解している状態を作ること** です。ここは AI に代行させません。

AI に任せるのは、その周辺作業です。

- 打ち合わせの録音・メモからの議事録まとめ
- 論点の抜き出し、前回からの差分整理
- 業界・競合・法規制などのリサーチ

つまり「会話そのもの」と「合意の判断」は人間、「会話の記録と下調べ」は AI です。アジャイルの短い反復で、この会話 → 図示 → 合意を何度も回します。

### 要件定義とドメインモデリング：AI が叩き台、人間がレビュー

実装に入る前に、**コンテキストマップとドメインモデルを AI に作らせ、人間がレビューして、最終的なサービス構成を人間が理解する**。これが私の考える上段と中段の境目です。

ここで参考になるのが、TU Munich の Eisenreich・Jusic・Wagner による [Automating Domain-Driven Design: Experience with a Prompting Framework（arXiv:2603.26244, 2026年3月）](https://arxiv.org/abs/2603.26244) です。

この研究では、DDD を次の5ステップに分け、Claude Opus 4.1・Gemini 2.5 Pro・GPT 5.0 にプロンプトで順に実行させています。評価は実在のソフトウェア企業での事例研究と、アーキテクト3名へのインタビューです。

1. ユビキタス言語（用語集）
2. イベントストーミング
3. 境界づけられたコンテキスト
4. 集約
5. 技術アーキテクチャへの対応付け（ポート・アダプター・腐敗防止層・API）

結果は、前半と後半ではっきり分かれました。

- **ステップ1〜3はうまくいった**：用語集は「非常に価値がある」と評価され、境界づけられたコンテキストではアーキテクトが考えていなかった視点も出てきた
- **ステップ4〜5は実用にならなかった**：前段の小さな誤りが蓄積し、提案された集約は現実の集約と合わず、アーキテクチャの対応付けも浅かった

論文の結論はこうです。

> Overall, the framework excels as a collaborative sparring partner for building actionable documentation, such as glossaries and context maps, but not for full automation.

用語集やコンテキストマップ作りの「壁打ち相手」としては優秀だが、完全自動化には向かない、ということです。

この結果は、私の分担の考え方をそのまま裏付けています。

- **ユビキタス言語・コンテキストマップ（抽象度が高い層）**：AI に叩き台を作らせる価値が大きい。人間はレビューしてサービス構成を理解する
- **集約・アーキテクチャ詳細（実装寄りの層）**：AI だけに任せると崩れる。上段で人間が合意したモデルを入力として与え、ゲートで確認する

もう1点、論文は前提条件として **システム要件がテキストで用意されていること** を挙げています。AI に DDD を手伝わせるには、その前に人間が顧客との会話を要件として書き起こしておく必要がある。上段を人間が握る理由がここにもあります。

## 意図負債：すべての経緯を人間が読めるログに残す

### 3つ目の負債

Margaret-Anne Storey は、[From Technical Debt to Cognitive and Intent Debt（arXiv:2603.22106, 2026年3月）](https://arxiv.org/abs/2603.22106) で、ソフトウェアの健全性を3種類の負債で捉える **Triple Debt Model** を提案しています。

| 負債 | どこに溜まるか | 中身 |
| --- | --- | --- |
| 技術負債 | コード | 後から変更しにくくする実装上の選択の蓄積 |
| 認知負債 | 人 | チームの共通理解が失われていくこと |
| 意図負債 | 外部化された知識 | 判断の根拠・目的・制約が明文化されていない、または失われていくこと |

意図負債の定義は、論文の abstract では

> Intent debt refers to the absence or erosion of explicit rationale, goals, and constraints that guide how humans and agents evolve the system.

と書かれています。「人間と **エージェント** がシステムを進化させる際に拠り所とする」根拠・目的・制約、という点が重要です。AI エージェントは毎回まっさらな状態でセッションを始めるので、意図が書かれていなければ、意図に沿って動きようがありません。

### Addy Osmani の4つの処方箋

Addy Osmani は [The Intent Debt（2026年6月）](https://addyosmani.com/blog/intent-debt/) で Storey のモデルを実務に当てはめ、次の4つを挙げています。

- **Write the spec for the intent, not the implementation.**（実装ではなく意図の仕様を書く）
- **Treat AGENTS.md as your intent ledger, not your config.**（AGENTS.md を設定ファイルではなく意図の台帳として扱う）
- **Capture decisions where they happen.**（決定はその場で記録する。ADR などの軽量な決定ログ）
- **Make the learning loop write intent back down.**（学んだことを意図として書き戻すループを作る）

### 私の運用：V字の各段にログを置く

これらを V字モデルに重ねると、各段で残すべきログが決まります。

| V字の段 | 残すログ | 書く人 | チェック |
| --- | --- | --- | --- |
| ユーザー要求 | 議事録・図（ユースケース図、業務フロー） | AI がまとめ、人間が修正 | 顧客と人間が合意 |
| 要件定義 | 要件一覧と受け入れ条件 | 人間 | 人間がレビュー |
| ドメインモデリング | ユビキタス言語・コンテキストマップ・決定ログ | AI が叩き台、人間が確定 | 人間がレビューしサービス構成を説明できる状態にする |
| 中段（設計〜テスト） | 設計判断の ADR・要件とテストの対応表 | AI | ゲートで人間が承認 |

決定ログは、たとえば次のような形で `docs/decisions/` に置いています。

```markdown
# 0007 予約と決済を別コンテキストに分ける

- 日付: 2026-11-20
- 状態: 承認済み
- 決めた人: 担当エンジニア（レビュー: 顧客の業務担当者）
- 元になった会話: docs/minutes/2026-11-18-kickoff.md

## 背景
顧客との打ち合わせで「予約は確定したが決済は後日」という運用があると判明した。

## 決定
予約コンテキストと決済コンテキストを分け、予約確定イベントで連携する。

## 却下した案
- 予約と決済を1つの集約にする: 後日決済の運用を表現できない

## この決定が守るべき制約
- 決済が失敗しても予約は消さない（顧客要望）
```

そして、AI エージェントが毎回読む `CLAUDE.md`（または `AGENTS.md`）には、設定ではなく「意図の入口」を書きます。

```markdown
## このシステムの意図
- 目的と前提は docs/requirements.md を正とする
- ドメインの用語は docs/domain/glossary.md の定義に従う。勝手に新しい用語を作らない
- 設計判断の根拠は docs/decisions/ にある。既存の決定と矛盾する変更をするときは、実装する前に新しい決定ログ案を作って人間に確認を求める
```

大事なのは、ログを **人間が読める形** にすることと、**必ず人間がチェックする** ことです。AI が書いた議事録や決定ログを誰も読まなければ、それは外部化された意図ではなく、意図負債を見えにくくしただけになります。

## 仕様駆動開発ツールとの関係

GitHub の [Spec Kit](https://github.github.com/spec-kit/) や [Kiro の Specs](https://kiro.dev/docs/specs/) など、仕様駆動開発（SDD）のツールも広がっています。Spec Kit は Specify → Plan → Tasks → Implement の流れで、Kiro は `requirements.md` / `design.md` / `tasks.md` の3ファイルを作ります。

Spec Kit の紹介記事（[GitHub Blog, 2025年9月](https://github.blog/ai-and-ml/github-copilot/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)）には、

> We're moving from "code is the source of truth" to "intent is the source of truth."

という一文があります。方向性はこの記事と同じです。

ただし注意したいのは、これらのツールは **要件を書く工程も AI で回せてしまう** ことです。ツールが整った `requirements.md` を出してくれても、その中身が顧客との合意に基づいているかどうかはツールの外の話です。SDD ツールは V字の中段を効率化する道具として使い、上段の「会話 → 合意 → 要件」は人間が担う、という線引きをおすすめします。

## まとめ

- AI 時代の V字モデルは、**上段ほど人間、下段ほど AI** に塗り分けられます
- 中段（基本設計 → 実装 → 結合テスト）は AI の作業領域です。ただし人間の承認ゲートは残し、見るものを「要件との対応関係」に絞ります
- 上段は DDD × アジャイルで人間が握ります。顧客との会話と図示に全力投球し、議事録やリサーチは AI に任せます
- コンテキストマップやユビキタス言語は AI に叩き台を作らせる価値が大きい一方、集約やアーキテクチャ詳細は AI だけでは崩れることが実証研究で示されています
- すべての経緯を人間が読めるログに残し、必ずチェックすることで、技術負債・認知負債に続く3つ目の負債「意図負債」を防ぎます

AI がコードを書く速度が上がるほど、「何を、なぜ作るのか」を決めて残す人間の仕事の価値は上がっていきます。V字モデルは、その仕事をどこに置くかを示す地図として、もう一度使ってみる価値があると思います。

## 参考

- [Agile V: A Compliance-Ready Framework for AI-Augmented Engineering（arXiv:2602.20684）](https://arxiv.org/abs/2602.20684)
- [Agentic Agile-V: From Vibe Coding to Verified Engineering in Software and Hardware Development（arXiv:2605.20456）](https://arxiv.org/abs/2605.20456)
- [Automating Domain-Driven Design: Experience with a Prompting Framework（arXiv:2603.26244）](https://arxiv.org/abs/2603.26244)
- [From Technical Debt to Cognitive and Intent Debt: Rethinking Software Health in the Age of AI（arXiv:2603.22106）](https://arxiv.org/abs/2603.22106)
- [The Intent Debt - Addy Osmani](https://addyosmani.com/blog/intent-debt/)
- [GitHub Spec Kit](https://github.github.com/spec-kit/)
- [Spec-driven development with AI: Get started with a new open source toolkit - GitHub Blog](https://github.blog/ai-and-ml/github-copilot/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- [Specs - Kiro](https://kiro.dev/docs/specs/)
