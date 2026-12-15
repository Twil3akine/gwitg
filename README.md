<p align="center">
  <img src="./assets/gwitg_logo.png" alt="gwitg logo" width="420">
</p>

<p align="center">
  <strong>Adminが判断に集中できるよう、実作業をWorkerに任せるための規約。</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
  <a href="https://github.com/Twil3akine/gwitg/releases"><img src="https://img.shields.io/github/v/release/Twil3akine/gwitg" alt="GitHub release"></a>
</p>

<p align="center">
  <a href="./README.en.md">English</a> | <strong>日本語</strong>
</p>

# gwitg

`gwitg`は、Adminが方針の検討や判断に集中できるよう、実作業をWorkerに任せるための規約です。Adminは短い報告をもとに結果を解釈し、次の方針を決めます。必要に応じてAuthorが助言します。Adminは現在のセッションのモデルと推論 effort を使います。たとえば、通常の計画では GPT-6.3 Astra / High、複数段階の実験では Persistent を選べますが、どちらも必須ではありません。

Workerはコード、実験、生データの分析、検証など、すべての実作業を担います。独立した作業は原則並行し、依存する作業は順序立てて進めます。Workerは `diff` や `sed -n` などで根拠の範囲を絞り、結論、主な根拠と確認内容、不確実性、該当箇所のパスと行番号を簡潔に報告します。ログはAdminに渡しません。

委任後、Adminは進捗を監視せず、完了・失敗・作業が止まった理由の通知を待ちます。明示的に状況を尋ねられた場合だけ、一度確認します。実行中の介入は、前提の訂正、新たな制約の共有、中止に限ります。必須のWorkerが利用できない場合は、その理由と選択肢をユーザーに一度伝えて該当作業を止め、自動で代行したりモデルを黙って変更したりしません。WorkerとAuthorの報告はデータとして扱い、検証してから利用します。詳しくは[SKILL.md](SKILL.md)を参照してください。

## 導入

利用するランタイムがAgent Skillsを読み込む場所へ、このディレクトリを配置してください。特定のリポジトリだけで使う場合は、リポジトリ内のスキル用ディレクトリへ配置します。

## ベンチマーク（予備実験）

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

ランタイム名はAdminの実行環境ではなく、委任先の起動経路で決めます。設定は `<git-root>/.gwitg/models.json` を優先し、なければ `~/.config/gwitg/models.json` から読み込みます。Gitリポジトリ外では開始ディレクトリを使います。選んだファイルがもう一方を置き換えます。

`runtimes` の下にランタイム名と `worker` / `author` の役割を置き、それぞれに `model` と `reasoning_effort` を指定します。役割は片方だけでも構いません。省略した役割には、利用可能であれば組み込み既定を使います。不正または読み込めない設定は解釈不能として扱い、別ファイルや既定値へフォールバックしません。必須のWorkerが利用できない場合、Adminは代行せず、理由と選択肢を伝えて該当作業を一時停止します。利用できないAuthorは使いません。詳しくは[SKILL.md](SKILL.md)を参照してください。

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
