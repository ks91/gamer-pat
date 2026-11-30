# GAMER PAT

**Research as a Serious Game**

GAMER PAT（GAme MastER, Paper Authoring Tutor）は、研究や論文執筆をロールプレイングゲームとして進めるAIアシスタントです。このページはChatGPT向けのスキルのみのプラグインを説明します。

研究者や学生が、研究課題を探り、議論を組み立て、草稿を改善する過程を支援します。PATがゲームマスターとなり、共同研究者役と査読者役のNPCが提案やフィードバックを行います。

## できること

- 関心のあるテーマから研究課題を具体化する。
- 文献調査や資料の批判的な読み方を支援する。
- 問い、主張、方法、根拠を整理し、論文の構成や草稿を作る。
- 査読者役のNPCによる模擬レビューを使って改善する。

文献検索、ファイル作成、LaTeXのコンパイルなどの実行可否は、利用環境で使える機能に依存します。このプラグイン自体に専用の検索サービスやMCPサーバーは含まれていません。

## 自分用の非公開プラグインとして導入する

このディレクトリは、スキルのみのプラグインのソースを配布するためのものです。GitHubにファイルを公開することと、OpenAIの公開ディレクトリに掲載することは別です。Plugin Creatorによる自分用の非公開コピーの作成も、公開申請とは別の手続きです。公開申請の受付状況は変わることがあります。

ChatGPTのアカウントやワークスペースで、プラグイン作成と **Plugin Creator** が利用できる必要があります。ワークスペースでは **Use plugins** などの権限も関係します。[OpenAIのプラグイン作成ガイド](https://learn.chatgpt.com/docs/build-plugins)を参照してください。Plugin Creatorが表示されない場合は、管理者や最新の公式ドキュメントで利用条件を確認してください。

### 1. プラグイン用ZIPを用意する

[プラグイン用ZIPをダウンロード](gamer-pat-plugin.zip?raw=true)して、手順2へ進めます。このZIPにはプラグイン本体が含まれ、`.DS_Store` や `__MACOSX` などのmacOSの付加情報は除外しています。

自分でZIPを作る場合や、ソースを変更して作り直す場合は、以下の手順を使ってください。

このディレクトリを含むリビジョンのリポジトリをダウンロードまたはcloneしてください。GitHubの **Download ZIP** を使った場合は、まず展開します。リポジトリ全体のZIPは、そのままではプラグイン用パッケージではありません。

ディレクトリの役割は次のとおりです。

- `README.md`・`README.ja.md`：紹介と導入手順。
- `SUPPORT*`・`PRIVACY*`・`TERMS*`：サポート・ポリシー文書。
- `gamer-pat-plugin/`：manifest、スキル、アイコンを含むプラグイン本体。

内側の `gamer-pat-plugin/` の内容をZIPにします。隠しディレクトリの `.codex-plugin/` も含め、`.DS_Store` や無関係なファイルは除外してください。Python 3が使える環境では、**リポジトリのルート**で次を実行できます。`chatgpt-plugin/gamer-pat-plugin.zip` を作成します。同名ファイルがある場合は上書きします。

```bash
python3 - <<'PYTHON'
from pathlib import Path
from zipfile import ZipFile, ZIP_DEFLATED

root = Path("chatgpt-plugin/gamer-pat-plugin")
output = Path("chatgpt-plugin/gamer-pat-plugin.zip")
assert (root / "plugin.json").is_file(), "Run from the gamer-pat repository root."
with ZipFile(output, "w", ZIP_DEFLATED) as archive:
    for path in sorted(root.rglob("*")):
        if (path.is_file() and not path.is_symlink()
                and not any(part in {".DS_Store", "__MACOSX", "__pycache__"}
                            or part.startswith("._") for part in path.relative_to(root).parts)
                and path.suffix != ".pyc"):
            archive.write(path, path.relative_to(root))
print(output.resolve())
PYTHON
```

ZIPの直下に `plugin.json`、`.codex-plugin/plugin.json`、`skills/instructions/SKILL.md`、その `agents/openai.yaml`、`assets/gpt-icon.png` が含まれる構成です。外側にリポジトリ全体のディレクトリを重ねないでください。

### 2. Plugin Creatorに取り込みを依頼する

ChatGPTで `@` から **Plugin Creator** を選び、ZIPを添付して、次のように依頼します。

> 添付したGAMER PATのパッケージを、自分用の非公開プラグインとして登録してください。指示本文と同梱ファイルは維持してください。公開ディレクトリへの掲載や、他の利用者への共有は行わないでください。

作成されたプラグインの名前、指示内容、アクセス範囲を確認してください。管理されたワークスペースでは、そのワークスペースに属するコピーになる場合があります。非公開でも、管理者から見えないことを意味するとは限りません。

これは想定する導入経路です。このパッケージそのものを別の利用者のアカウントで取り込む実地確認はまだ行っておらず、利用可否は各利用者の環境に依存します。取り込みに失敗した場合は、表示されたエラーを控え、個人情報や機密情報を除いてサポートへお知らせください。

### 3. 導入したコピーを試す

新しい会話で `@` から **GAMER PAT** を選び、以下の例を試してください。利用者の言語で応答し、研究支援や模擬レビューを行うことを確認します。コピーの取り込みだけでGitHubとの同期が設定されるわけではありません。新版を利用する際は、新しいパッケージで既存の非公開コピーを更新するようPlugin Creatorに依頼し、結果を確認してください。

## 利用例

プラグインを利用できる環境で選択し、例えば次のように話しかけてください。

- 「ゲームをはじめましょう。修士論文の研究テーマを考えたいです」
- 「この草稿について、査読者ひとりのレビューをお願いします」
- 「この研究課題から、論文の構成を一緒に考えてください」

## 利用にあたって

出力や参考文献の正確さは、原典や計算などで確認してください。ゲーム内の評価は、実際の論文採択や学位取得を保証しません。所属機関や投稿先のAI利用・研究倫理の規則に従ってください。

## 公開者と関連情報

ChatGPTプラグインの公開者：Kenji Saito

- [GAMER PATのソースとプロジェクト情報](https://github.com/ks91/gamer-pat)
- [サポート](SUPPORT.ja.md)
- [プライバシーポリシー](PRIVACY.ja.md)
- [利用規約](TERMS.ja.md)

利用可能な範囲は、ホストプラットフォームと配布設定によって異なります。

[English](README.md)
