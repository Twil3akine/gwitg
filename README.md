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
