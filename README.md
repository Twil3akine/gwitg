<p align="center">
  <img src="./assets/gwitg_logo.png" alt="gwitg logo" width="420">
</p>

<p align="center">
  <strong>小さな修正は自分で済ませ、広範な調査は検証までまとめて任せます。</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://github.com/Twil3akine/gwitg/releases"><img src="https://img.shields.io/github/v/release/Twil3akine/gwitg" alt="GitHub release"></a>
</p>

<p align="center">
  <a href="./README.en.md">English</a> | <strong>日本語</strong>
</p>

# gwitg

`$gwitg` とだけ指定すると、今のエージェント（Admin）が自分で作業するか、Worker に任せるかを決めます。Admin のモデルと推論設定はそのままです。判断には手元にある情報を使い、委任するかどうかを決めるためだけにツールや別のモデルを呼び出しません。

| モード | 向いている作業 | 作業と検証の担当 |
| --- | --- | --- |
| Direct | 修正箇所が分かっている作業、短い調べもの、手元の文章の整形 | Admin が自分で作業し、結果を確認します。Worker の起動設定は読みません。 |
| Delegate | 複数のファイルや長いログを調べて不具合の原因を探る作業 | 1人の Worker が調査から修正、テストまでを担当し、判断に必要な根拠を返します。 |
| Orchestrate | 並行して進められる独立した作業、重大な見落としを防ぐための独立検証 | 各 Worker が自分の作業を確認します。独立検証が必要な場合や依頼された場合に限り、別の Worker が対象を絞って確認します。 |

`$gwitg Direct` や `$gwitg Delegate` のように指定することもできます。単独作業、委任、独立検証について明示した指示を優先します。修正の途中で調査範囲が広がった場合、委任を検討するのは残りの作業だけです。

Worker は生ログを作業場所に残します。Admin は進捗を監視せずに完了通知を待ち、報告の根拠を確認して不足があれば追加で調べます。重要な判断では Author に助言を求めることもできます。詳しくは [SKILL.md](SKILL.md) を参照してください。

## 続きの作業を頼むとき

「どのテストが通りましたか？」という質問には、確認済みの報告が今も有効なら Admin がその場で答えます。新しい依頼では改めてモードを選びます。前に Worker が調査した不具合でも、直す箇所が分かっていて1行で済むなら Admin が修正できます。

追加の調査が必要なときは、同じ作業ツリーで対象を調べた Worker のうち、今も有効な根拠を持つ担当者を優先します。作業を終えていて、引き続き権限があり、実行環境が再開に対応していれば、伝えるのは変更点と確認事項だけです。Worker は前回の結果を使う前に変更の有無を確かめます。進行中の作業は重複して依頼しません。

重要な情報が古くなったり失われたりした場合は、残りの目的、制約、対象のパス、確認済みの状態、未確認の項目を新しい Worker に引き継ぎます。独立レビューでは前の担当者の結論を伏せ、確認する論点と根拠を渡します。空きが足りないときは必要な情報をセッションに残し、待機中の Worker のうち、今後の作業との関連が最も薄い担当者から解放します。別のセッションで同じ Worker を再開できるかどうかは実行環境によります。

## 導入

利用するランタイムがAgent Skillsを読み込む場所へ、このディレクトリを配置してください。特定のリポジトリだけで使う場合は、リポジトリ内のスキル用ディレクトリへ配置します。

## ベンチマーク（予備実験）

この実験では実作業を必ず委任する旧版を使いました。モードを自動で選ぶ改訂版の効果はまだ測定していません。

[SWE-bench Multilingual](https://www.swebench.com/multilingual) の Rust 6問を、各条件で3回ずつ実行しました。両条件とも18回すべてでテストに合格しました。gwitg と GPT-6 Luna を組み合わせると、**API換算額は41.8%下がり、修正にかかった時間は合計で2.04倍**になりました。

| 指標 | GPT-6.3 Astra 単独 | Astra ＋ gwitg（Luna） |
| --- | ---: | ---: |
| 全テストに合格した試行数 | 18/18 | 18/18 |
| API換算額の合計（USD） | 8.03 | 4.67 |
| Admin の累積トークン数 | 5,572,665 | 3,427,423 |
| Worker を含む総トークン数 | 5,572,665 | 11,600,790 |
| 修正時間の合計 | 29分02秒 | 59分12秒 |

Admin のトークン数は38.5%減りました。Worker を含めると総トークン数は増えましたが、Luna が占めたのは換算額の4.2%でした。この比較では委任先のモデルも変えているため、gwitg 単独の効果は切り分けられません。

<details>
<summary>実験条件と集計方法</summary>

2026年12月16日に Codex CLI 0.177.4 と [gwitg 84ff6f6](https://github.com/Twil3akine/gwitg/commit/84ff6f69f672b33012db429ae48e319d24e36a0f) を使用しました。Admin は両条件とも GPT-6.3 Astra（`persistent`）です。単独条件では委任を禁止し、gwitg 条件では GPT-6 Luna（`high`）に実作業を委任しました。

- 対象は `axum-682`、`axum-691`、`axum-734`、`tokio-4867`、`tokio-6838`、`tokio-7139` です。同じ課題の各回で同じコミットから始め、先に実行する条件を入れ替えました。
- 修正時間には Worker の完了を待つ時間を含め、環境構築と提出後の採点は除きました。各スレッドの累積使用量を一度ずつ集計し、通常入力、キャッシュ済み入力、出力に当日の[標準API単価](https://developers.openai.com/api/docs/pricing/)を適用しました。ChatGPT の週間利用枠の削減率は測定していません。
- `tokio-6838` の初回に、検証担当の Worker が指定範囲外のローカル SDK と Rust 標準ライブラリを参照したと報告しました。表には全試行を含めています。この1組を両条件から除くと、API換算額の削減率は42.8%です。

</details>

## モデル設定

組み込みのWorkerとAuthorの既定は次のとおりです。

| 起動経路 | Worker | Author |
| --- | --- | --- |
| `codex-native` | `gpt-6-luna` / `high` | `gpt-6.2-sol` / `high` |
| `codex-cli`（他ランタイムから `codex exec`） | `gpt-6-luna` / `high` | `gpt-6.2-sol` / `high` |

利用者は任意に `agy-native`（Antigravity subagents）や `agy-cli`（`agy -p`）を定義できます。これらは組み込みではありません。JSONの設定だけでは起動機能は追加されないため、実際に使えるモデル、effort、権限、受動的な完了通知に対応した起動手段が必要です。

## ランタイム別の起動

起動設定が必要なのは委任するときだけです。

ランタイム名はAdminの実行環境ではなく、委任先の起動経路で決めます。設定は `<git-root>/.gwitg/models.json` を優先し、なければ `~/.config/gwitg/models.json` から読み込みます。Gitリポジトリ外では開始ディレクトリを使います。選んだファイルがもう一方を置き換えます。

`runtimes` の下にランタイム名と `worker` / `author` の役割を置き、それぞれに `model` と `reasoning_effort` を指定します。役割は片方だけでも構いません。省略した役割には、利用可能であれば組み込み既定を使います。不正または読み込めない設定は解釈不能として扱い、別ファイルや既定値へフォールバックしません。必須のWorkerが利用できない場合、Adminは代行せず、理由と選択肢を伝えて該当作業を一時停止します。利用できないAuthorは使いません。詳しくは[SKILL.md](SKILL.md)を参照してください。

```json
{
  "runtimes": {
    "codex-native": {
      "worker": {"model": "gpt-6-luna", "reasoning_effort": "high"},
      "author": {"model": "gpt-6.2-sol", "reasoning_effort": "high"}
    }
  }
}
```

## ファイル構成

```text
gwitg/
├── assets/gwitg_logo.png
├── LICENSE
├── README.md
├── README.en.md
└── SKILL.md
```

- [SKILL.md](SKILL.md): 委任規約、モデル設定、ランタイム対応表

## リンク

- [Releases](https://github.com/Twil3akine/gwitg/releases)
- [Issues](https://github.com/Twil3akine/gwitg/issues)
- [Agent Skills specification](https://agentskills.io/)
