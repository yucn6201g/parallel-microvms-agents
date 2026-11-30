# 開発者向けガイド

このリポジトリ自体を変更する人向けのページです。構成、テストの動かし方、変更するときの注意をまとめます。設計の背景は [architecture.md](architecture.md) を参照してください。
Claude Code / Codex などのコーディングエージェントで変更するときのルールは、リポジトリ直下の [AGENTS.md](../AGENTS.md) にまとめています (Claude Code は `CLAUDE.md` から読み込みます)。

## 構成

| 場所 | 動く場所 | 役割 |
|---|---|---|
| `bin/mvm.py` | 手元 PC (Windows / macOS / Linux) | CLI 本体。AWS CLI を呼び出し、WebSocket クライアントと SSH の中継を内蔵する |
| `bin/mvm`、`bin/mvm.cmd` | 手元 PC | 起動スクリプト (macOS / Linux 用、Windows 用) |
| `scripts/install.sh`、`scripts/install.ps1` | 手元 PC | セットアップ (ツールの確認、`config.env`、エイリアス) |
| `scripts/estimate_cost.py` | 手元 PC | `mvm cost` の試算 |
| `scripts/orchestrator_guard.py` | 手元 PC | 司令塔の Claude Code で重い処理を止めるフック (`mvm orchestrator install claude --dir`) |
| `skills/mvm-orchestrator/SKILL.md` | 手元 PC | 司令塔のエージェントに入れる skill の元。`{{MVM}}` を mvm の呼び方に置き換えて配る |
| `image/Dockerfile` | AWS (イメージのビルド) | MicroVM のイメージ。Claude Code / Codex の版はここで固定する |
| `image/supervisor.py` | MicroVM | ライフサイクルフック (:9000)、状態・操作 API (:8080)、作業の判定 |
| `image/bootstrap.sh` | MicroVM | 起動直後の初期化 (認証情報、clone、SSH、tmux) |
| `image/snapshot.sh`、`image/notify.sh`、`image/agent-attach` | MicroVM | 保存、通知、tmux への接続 |
| `infra/cloudformation.yaml` | AWS | S3、IAM ロール、操作用ポリシー、キープアライブと毎晩の停止の Lambda (コードはテンプレートに直接書いている)、予算アラート |
| `infra/cloudformation-minimal.yaml` | AWS | 最小構成。上のうち、動かすのに必要なリソースだけ (`INFRA_TEMPLATE=minimal`) |
| `tests/` | 手元 / CI | 自動テスト |
| `.github/workflows/` | GitHub Actions | CI (`ci.yml`)、イメージのビルドと試験 (`image.yml`)、版の確認 (`agent-versions.yml`) |

## 守っている方針

- **手元の CLI は Python 標準ライブラリだけで書く**: Windows / macOS で、Python と AWS CLI を入れるだけで動くようにするため。外部パッケージを足さない
- **Python 3.9 で動くようにする**: macOS 標準の Python が 3.9 のため。3.10 以降の構文 (`match`、`X | Y` の型表記など) は使わない
- **VM 内のスクリプトは改行を LF にする**: `.gitattributes` で固定しているが、Windows で新しいファイルを作るときは注意する。`mvm image build` も zip にするときに LF へ変換する
- **認証情報をイメージ、ログ、コマンドライン引数、スナップショットに入れない**
- **メッセージとドキュメントは日本語**: エラーメッセージには、次に何をすればよいかを書く

## テスト

```bash
python -m unittest discover -s tests -v
```

| ファイル | 内容 | 動く OS |
|---|---|---|
| `tests/test_mvm.py` | CLI の各コマンド、WebSocket クライアント (TLS、プロキシ、送受信の詰まり)、インストールスクリプト | すべて (PowerShell が無ければ `install.ps1` のテストは飛ばす) |
| `tests/test_supervisor.py` | `supervisor.py` と `bootstrap.sh` などを、パスとポートを差し替えてローカルで動かす結合テスト (認証方式ごとの初期化、送信、作業の判定、通知、保存の中身) | Linux で `tmux` と `jq` があるときだけ |
| `tests/test_templates.py` | 標準と最小構成のテンプレートで、共通のリソース・出力・パラメータが同じ内容か | すべて |
| `tests/test_keepalive.py` | テンプレートに書いた Lambda (キープアライブ、毎晩の停止) のコードを取り出し、模擬 API で動かす | すべて |
| `tests/test_local_vm.py` | Lambda MicroVMs の代わりに、本物のイメージを手元の Docker で動かし、`mvm` のコマンド (`up` / `wait` / `result` / `follow` / `peek` / `top` / `send` / `ssh` / `forward` / `login` / `save` / `suspend` / `resume` / `stop`、保存からの復元) を通しで動かす。受け口の代わり (トークンを確かめてコンテナのポートにつなぐ) と、Docker を使う `lambda-microvms` の代わりは `tests/local_microvms.py` | Docker と ssh があり、ビルドしたイメージを `PMVA_TEST_IMAGE` で指定したときだけ (CI の `image` ワークフロー) |
| `tests/test_image.py` | `image/Dockerfile` で作った本物のイメージを Docker で動かす (ツール、headless の Chromium と日本語フォント、uv / pmva-node、起動時の初期化と `.pmva/setup.sh`)。MicroVM と同じ起動の流れで、イメージに入っている本物の Claude Code / Codex を LLM API の代わりにつないで動かし、状態・結果・会話記録の API、`/send`、作業内容の保存と復元までを通す (AWS の応答は `aws` の代わりのスクリプトが返す) | Docker があり、ビルドしたイメージを `PMVA_TEST_IMAGE` で指定したときだけ (CI の `image` ワークフロー) |
| `tests/test_tmux_conf.py` | `image/tmux.conf` で、tmux がアタッチのときに代替画面へ切り替えないこと (Windows の端末で、端末の種類の問い合わせへの応答がシェルに流れ込むのを防ぐ) | Linux で `tmux` があるとき |
| `tests/test_pmva_node.py` | `pmva-node` の版の選び方とチェックサムの確認 (nodejs.org の代わりにローカルのサーバー) | Linux で `jq` があるとき |
| `tests/test_agents_e2e.py` | 本物の Claude Code / Codex を LLM API の代わり (`tests/mock_llm.py`) につないで動かし、フックによる状態の記録と、会話の記録の読み取りを確かめる | Linux で、エージェントの実行ファイルを `PMVA_E2E_CLAUDE` / `PMVA_E2E_CODEX` で指定したときだけ (CI の `agents-e2e`) |
| `tests/test_orchestrator_guard.py` | 重い処理を止めるフックが、止めるべきコマンドだけを止めること | すべて |
| `tests/fixtures/` | 本物のエージェントが書いた会話の記録 (個人情報を除いたもの)。`mvm follow` / `result` の読み取りのテストに使う | — |
| `tests/aws_stub.py` | AWS CLI の代わり。テストが `PATH` の先頭に置き、呼び出しを `calls.jsonl` に記録して決まった応答を返す | — |

AWS には一切つながりません。AWS の応答を変えたいテストは、環境変数でスタブの動きを切り替えます (例: `PMVA_STUB_QUOTA_GB`、`PMVA_STUB_IAM=admin`、`PMVA_STUB_UNDELETABLE`。一覧は `tests/aws_stub.py` の冒頭とコード)。

Linux で `test_supervisor.py` を動かすには:

```bash
sudo apt-get install -y tmux jq   # Debian / Ubuntu
```

`test_agents_e2e.py` を手元で動かすには、`image/Dockerfile` で固定した版のエージェントを入れて、場所を指定します (LLM の API にはつながず、認証情報も要りません)。

```bash
npm install --prefix /tmp/agents @anthropic-ai/claude-code@<版> @openai/codex@<版>
PMVA_E2E_CLAUDE=/tmp/agents/node_modules/.bin/claude PMVA_E2E_CODEX=/tmp/agents/node_modules/.bin/codex \
  python -m unittest tests.test_agents_e2e -v
```

## lint

CI と同じものを手元で実行できます。

```bash
shellcheck -S warning bin/mvm scripts/install.sh image/bootstrap.sh image/snapshot.sh image/notify.sh image/agent-attach image/pmva-node
pip install cfn-lint && cfn-lint infra/cloudformation.yaml infra/cloudformation-minimal.yaml
python -m py_compile bin/mvm.py image/supervisor.py image/memsync.py scripts/estimate_cost.py scripts/orchestrator_guard.py tests/*.py
```

ワークフローを変えたときは `actionlint` (`pip install actionlint-py`) も通しておくと安心です。

## CI

`.github/workflows/ci.yml` が、プルリクエストと main への push で次を実行します。テストと agents-e2e は 15 分、lint は 10 分で打ち切ります。

- テスト: Windows / macOS (Python 3.9 と 3.13)、Linux (3.13)
- lint: shellcheck、cfn-lint、Python の構文チェック
- agents-e2e: `image/Dockerfile` で固定した版の Claude Code / Codex を入れて `tests/test_agents_e2e.py` を動かす。`mvm image update-versions` で版を上げたときに、フックや会話の記録の形式が変わっていないかが分かる

`.github/workflows/image.yml` は、`image/` や `bin/mvm.py` などを変えたときに、ARM64 のランナーで本物のイメージをビルドして `tests/test_image.py` と `tests/test_local_vm.py` を動かします (数分。45 分で打ち切ります)。Lambda MicroVMs のベースイメージは公開されているので、AWS は使いません。手元で動かすには:

```bash
docker build -t pmva-agent:test image/
PMVA_TEST_IMAGE=pmva-agent:test python -m unittest tests.test_image -v
```

`.github/workflows/agent-versions.yml` は毎週月曜に Claude Code / Codex の新しい版を確認し、あれば Issue を立てます。固定した版が最新に追いつくと、その Issue を閉じます (Actions タブから手動でも実行できます)。
`.github/dependabot.yml` は、CI で使う GitHub Actions の部品 (`actions/checkout` など) に新しい版が出ると、更新のプルリクエストを作ります。

## 変更するときの注意

**`image/` のファイルを足したとき**: 実行権限が必要なファイルは、`bin/mvm.py` の `build_artifact_zip` の `executables` と `image/Dockerfile` の `chmod` の両方に名前を足します (zip にするときに権限を付けるため)。

**MicroVM 内の動きを変えたとき**: 自動テストでは AWS の実際の動作 (フックの呼ばれ方、サスペンド、プロキシ) までは確かめられません。`mvm image build` で新しいイメージを作り、`mvm up <name> --agent none` などで実際に起動して確認してから main に入れます。確認した項目は [poc-checklist.md](poc-checklist.md) に記録します (実機での検証の記録で、利用者向けの手順ではありません)。

**テンプレートの共通部分を変えたとき**: S3、IAM ロール、操作用ポリシーなどは 2 つのテンプレートに同じ内容で書いています。両方を同じように直してください (`tests/test_templates.py` が、ずれていないかを確かめます)。

**Lambda のコードを変えたとき**: キープアライブと毎晩の停止の Lambda は `infra/cloudformation.yaml` に直接書いています。CloudFormation の制限で 4096 バイトまでなので、`tests/test_keepalive.py` が大きさも確かめます。

**IAM の権限を変えたとき**: 実行ロールはエージェントの組み合わせごとに 4 つあり、読めるシークレットを名前の接頭辞で分けています。`mvm` 側の `SECRET_NAME_PREFIXES` と、テンプレートの各ロールの `Resource` をそろえてください。操作用ポリシー (`OperatorPolicy`) に足すときは、`mvm` のどのコマンドで使うかをコメントに書きます。

**設定項目を足したとき**: `bin/mvm.py` の `DEFAULTS`、`config.example.env`、[config.md](config.md) の 3 か所に書きます。

**利用者向けドキュメントを変えたとき**: 話題ごとに正本を 1 つに決めています。正本以外の文書には要点を 1 行と正本へのリンクだけを書き、同じ説明を複製しません。

| 話題 | 正本 |
|---|---|
| 費用 (単価、月額、固定費) | [cost.md](cost.md) |
| Claude / GitHub のトークンの作り方と権限 | [auth.md](auth.md) |
| 操作用の IAM ユーザーと SSO の権限セット (`pmva-operator`) | [setup.md](setup.md#操作用の-iam-ユーザー) |
| クォータ (台数の上限と引き上げの申請) | [setup.md](setup.md#前提の確認とクォータ) |
| 8 時間の寿命と `renew` | [usage.md](usage.md#8-時間を超えて続ける) |
| うまくいかないとき (AccessDenied、SSO の期限切れなど) | [troubleshooting.md](troubleshooting.md) |

## GitHub リポジトリの設定

このリポジトリを自分の GitHub で管理する場合は、次の設定をおすすめします。

1. **既定ブランチを `main` にする**: Settings → General → Default branch
2. **`main` を保護する**: Settings → Branches → Add branch ruleset で `main` を対象にし、「Require status checks to pass」に次の CI ジョブを足す
   - `lint`
   - `test (ubuntu-latest, Python 3.13)`
   - `test (windows-latest, Python 3.9)`、`test (windows-latest, Python 3.13)`
   - `test (macos-latest, Python 3.9)`、`test (macos-latest, Python 3.13)`
3. ひとりで使う場合は、「Require a pull request before merging」のレビュー必須は付けない (自分のプルリクエストをマージできなくなる)

非公開リポジトリのブランチ保護は、GitHub の有料プランが必要な場合があります。

## 変更の流れ

1. ブランチを作って変更する
2. テストと lint を手元で通す
3. 利用者に見える変更なら `CHANGELOG.md` の「未リリース」に書く
4. プルリクエストを作る。CI がすべて通ったら main にマージする
5. MicroVM 内の動きを変えた場合は、マージの前に実機で確認する

## リリース

バージョンは [セマンティック バージョニング](https://semver.org/lang/ja/) で付けます (互換性のない変更で 1 つ目、機能の追加で 2 つ目、修正だけなら 3 つ目の数字を上げる)。

1. `CHANGELOG.md` の「未リリース」の内容を、新しいバージョンの見出し (`## [0.3.0] - 日付` のように) の下に移す
2. その変更を main にマージする
3. main の最新のコミットにタグを付けて push する

```bash
git checkout main && git pull
git tag -a v0.3.0 -m "v0.3.0"   # 新しいバージョン
git push origin v0.3.0
```

GitHub の「Releases」で、そのタグからリリースを作り、`CHANGELOG.md` の該当部分を貼り付けると、変更点が一覧で見えるようになります。
