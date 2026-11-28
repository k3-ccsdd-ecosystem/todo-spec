# todo-spec

簡易 ToDo アプリの spec リポジトリ。CCSDD エコシステム（Claude Code を前提にしたスペック駆動開発）の段階 1（企画）と段階 2（UX 設計）の成果物と判定記録を置く。[template-spec](https://github.com/k3-ccsdd-ecosystem/template-spec) から作り、[core](https://github.com/k3-ccsdd-ecosystem/core) の配布物（`.ccsdd/`、`.claude/`、`core.lock`）を持つ。

製品の内容は段階 1 の成果物に書く（企画書は `docs/01-planning/concept.md`、制約一覧は `docs/01-planning/constraints.md`）。

この README の構成:

1. 段階の進め方
2. ディレクトリとファイル
3. CI と ruleset
4. core への追従
5. ライセンス

段階の小項目と判定は `.ccsdd/docs/` にある（段階ごとの小項目は `stages/`、判定の流れと完了条件は `gates.md`、ID は `ids.md`）。

## 1. 段階の進め方

段階の小項目は、リポジトリのルートで `run-stage.sh` から skill をヘッドレス起動して進める。前提は git、gh（認証済み）、Node.js 24 以上、Claude Code。

```bash
bash .ccsdd/scripts/run-stage.sh <段階番号> <小項目 ID | skill 名> [プロンプト]
bash .ccsdd/scripts/run-stage.sh 1 1-2 "着想メモ: <メモの本文、またはファイルのパス>"
CCSDD_DRY_RUN=1 bash .ccsdd/scripts/run-stage.sh 1 1-2   # 起動せずにコマンドを表示
```

- 小項目の順序と引数は `.ccsdd/docs/stages/stage-01.md` と `stage-02.md` の 2 節、起動の仕組みと結果 JSON は core の README の「段階の実行」
- skill は作業ブランチ `stage-<段階番号>` に成果物を書き、小項目ごとにコミットする。判定の skill（1-8、2-5）が PR（`GATE-<n>: <判定名>`）を作る
- 判定者は判定記録 `gates/gate-<n>.md` の「人の判定」を書き、CI の合格を確かめてマージする

完了条件は次のコマンドで確かめる。段階の成果物がそろうまでは不合格（終了コード 1）になる。`--no-write` を外すと `gates/gate-<n>.result.json` を書く。

```bash
node .ccsdd/gate-checker/dist/gate-check.mjs --stage 1 --root . --no-write
```

## 2. ディレクトリとファイル

配置の意味は core の README の「製品リポジトリ（spec）の配置」と同じ。この表は変更のしかたを示す。

| パス | 中身 | 変更のしかた |
|---|---|---|
| `docs/01-planning/` | 段階 1 の成果物 | skill が作る |
| `docs/02-ux/`（`stories/` を含む） | 段階 2 の成果物 | skill が作る |
| `gates/` | 判定記録と機械チェックの結果 | skill と判定者 |
| `.ccsdd/` | core の配布物と実行記録（`runs/`） | 手で変えない |
| `.claude/` | AI 設定 | 手で変えない |
| `core.lock` | 配布元の core のコミットとファイルの hash | 手で変えない |
| `.github/workflows/ci.yml` | CI | template-spec に合わせる |
| `.github/rulesets/` | ruleset の定義 | template-spec に合わせる |

- `.ccsdd/`、`.claude/`、`core.lock` は core から配る。CI が手の変更を検出する（3 節）。直したい点は core へ Issue か PR を出す
- `.ccsdd/runs/` は `run-stage.sh` の結果 JSON と判定の PR 本文の置き場で、コミットしない（`.gitignore` に入れてある）
- 各ディレクトリの `.gitkeep` は、空のディレクトリを git に残すための空ファイル

## 3. CI と ruleset

| 名前 | 種類 | 内容 |
|---|---|---|
| `core-lock` | CI の job | 配布物と `core.lock` の一致 |
| `gate-check` | CI の job | 成果物と判定記録の検査 |
| `main` | ruleset | 削除・force push の禁止、PR 必須、必須チェック |
| `stage` | ruleset | `stage-*` の force push の禁止 |

- `core-lock`: `.ccsdd/` と `.claude/` の追跡ファイル（`runs/` を除く）が `core.lock` の files と過不足なく一致し、sha256 が一致することを検査する
- `gate-check`: 判定記録 `gates/gate-<n>.md` がある段階と、PR の作業ブランチが `stage-<n>` ならその段階で、`node .ccsdd/gate-checker/dist/gate-check.mjs --stage <n> --root . --record --no-write` を実行する。どちらも無ければ検査しない
- 判定の PR（`stage-<n>` → main）は、判定者が判定記録の「人の判定」を書くまで `gate-check` が不合格になる
- ruleset `main` の必須チェックは `core-lock` と `gate-check`。承認の件数は 0
- `stage-<n>` はマージ後に GitHub の自動削除（`delete_branch_on_merge`）で消える。ruleset `stage` は削除を禁止しない
- ruleset と `delete_branch_on_merge` は、template-spec の README の「製品リポジトリの作り方」の手順で `.github/rulesets/` の定義から適用した

## 4. core への追従

core を更新したら、このリポジトリに配り直す。template-spec を更新しても、このリポジトリには届かない。

1. 作業ブランチを作る（例: `git switch -c chore/sync-core main`）
2. core のクローンで `scripts/sync-core.sh --target <このリポジトリのパス>` を実行する。オプションと再実行の挙動は core の README の「配布」
3. `.ccsdd/`、`.claude/`、`core.lock` の変更をコミットし、PR を作ってマージする（main は PR 必須）

- sync-core が配るのは `.ccsdd/`、`.claude/`、`core.lock` だけ。`.github/workflows/ci.yml` と `.github/rulesets/` は template-spec の変更を手で写す

## 5. ライセンス

[LICENSE](./LICENSE) は template-spec からコピーした MIT（`Copyright (c) 2026 k3-ccsdd-ecosystem`）のまま。製品のライセンスは未定で、決めたら差し替えるか消す。
