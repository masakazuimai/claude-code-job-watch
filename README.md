# claude-code-job-watch

Know when your scheduled Claude Code jobs fail silently.

When you run `claude -p` from launchd or cron, a crash, a timeout or a job that was never loaded
usually means… nothing happens. No mail, no error, you just notice days later.
This repo has two small tools for that:

- **`report_mail.py`** — sends a completion report by SMTP **from the job's shell script**, not from Claude.
  So you still get a mail marked "failed" or "timed out" when `claude -p` crashes or is killed.
  Mails that could not be sent are kept in `unsent/`. Optional one-mail-a-day digest for frequent jobs.
- **`watch/`** — a nightly watchdog. It flags jobs that are not loaded, daemons that died,
  and runs whose report never arrived — and it tells "the Mac was asleep / powered off" apart from a real failure.
  Works with **macOS launchd** and **Linux / WSL cron**.

Python 3 standard library only. No API key, no extra install.
Code comments and mail text are in Japanese.

> Not affiliated with Anthropic. "Claude" and "Claude Code" are trademarks of Anthropic.

## Quick start

```bash
git clone <this repo> ~/claude-code-job-watch
cd ~/claude-code-job-watch

# 1. Mail settings (never commit the real file)
mkdir -p ~/.config/ai-org-kit
cp mail.conf.example ~/.config/ai-org-kit/mail.conf
chmod 600 ~/.config/ai-org-kit/mail.conf   # then fill in your SMTP (Gmail: app password)

# 2. Dry run — prints the mail instead of sending it
python3 report_mail.py --dry-run send --job "test" --status 0 --summary "hello" --body "ok"
```

Settings can also come from environment variables (`AIORG_MAIL_TO`, `AIORG_SMTP_HOST`, … — see the top of `report_mail.py`).

## Calling it from a job

A minimal job script. The report is sent whatever happens, because it runs from `trap … EXIT`:

```bash
#!/usr/bin/env bash
LOG="$HOME/logs/morning-check-$(date +%F).log"
STATUS=1
trap 'python3 ~/claude-code-job-watch/report_mail.py send --job "Morning check" --status "$STATUS" --log "$LOG"' EXIT

# stop after 30 minutes (exit code 142 is reported as "timed out")
perl -e 'alarm 1800; exec @ARGV' claude -p "$(cat prompt.md)" >"$LOG" 2>&1
STATUS=$?
```

Add `prompt-block.txt` to the end of your prompt. Claude then ends its output with a `=== 完了報告 ===` block,
and `report_mail.py` turns it into the subject (summary) and body. Without the block, the end of the log is used.

## Watchdog

```bash
cp watch/config.example.json watch/config.json   # set your job label prefix (macOS) or cron_jobs (Linux/WSL)
AIORG_MAIL_DRY_RUN=1 bash watch/run.sh            # try it once
```

Run it nightly with `templates/watch.plist` (macOS: replace `__HOME__`, copy to `~/Library/LaunchAgents`,
`launchctl bootstrap gui/$(id -u) <plist>`) or `templates/crontab.example` (Linux/WSL).
Details: [`watch/README.md`](watch/README.md).

## Use as a Claude Code plugin

```bash
claude plugin marketplace add masakazuimai/claude-code-job-watch
claude plugin install orectic-job-watch@orectic
```

From a Claude Code session, add the marketplace with `/plugin marketplace add masakazuimai/claude-code-job-watch`.

The plugin adds one skill, `job-watch-setup`, that walks Claude through the mail and watchdog setup described in this README, with no hooks or MCP servers and nothing running on install.

The plugin folder `orectic-job-watch/` contains only the setup skill, and the tools run from your copy of this repository.

Example prompts

- “Set up completion-report mail for my launchd job that runs `claude -p` every morning.”
- “Add the nightly watchdog for my scheduled `claude -p` cron jobs on WSL.”
- “My scheduled `claude -p` job stopped sending reports. Check the unsent folder and the watchdog.”

Reports go only to the SMTP server you configure. For support, [open a GitHub issue](https://github.com/masakazuimai/claude-code-job-watch/issues).

## Feedback / Feature requests

[Send feedback or feature requests](mailto:feedback@orecticdesign.com?subject=%5BAI%E7%B5%84%E7%B9%94%E3%82%AD%E3%83%83%E3%83%88%5D%20Feedback&body=Where%20you%20were%20using%20it%3A%0AWhat%20went%20wrong%20%2F%20what%20you%20would%20like%3A) for this sample and the AI Org Kit.

We use your feedback to improve the kit. We may not be able to reply to every message.

## License

MIT — see [LICENSE](LICENSE).

## Want the rest?

These two tools are a small part of **AI Org Kit for Claude Code**: job templates for `claude -p`
(no double runs, timeouts, permission modes), sub-agent definitions, hooks, skills and a learning ledger,
taken from a one-person setup that runs dozens of scheduled jobs every day.
One-time purchase, $24 on Gumroad. → https://kit.orecticdesign.com/gh-en

---

## 日本語

Claude Code の定期実行（`claude -p` を launchd・cron で動かす）が、黙って止まったのに気づくための2つの道具です。

- **`report_mail.py`**：Claude ではなく、ジョブのシェルから SMTP で完了報告を送ります。Claude が落ちた回・時間切れの回も「失敗」「打ち切り」で届きます。送れなかった分は `unsent/` に残ります
- **`watch/`**：毎晩の見張り役。読み込まれていない・常駐が落ちた・報告が来ない、を見つけます。Mac が眠っていた・電源が切れていた回は異常に数えません。macOS（launchd）と Linux・WSL（cron）で使えます

Python 3 の標準ライブラリだけで動きます。API キーも、ほかのインストールも要りません。
コードのコメントとメールの文は日本語です。

### はじめ方

```bash
git clone <このリポジトリ> ~/claude-code-job-watch
cd ~/claude-code-job-watch

# 1. メールの設定（本物のファイルはコミットしない）
mkdir -p ~/.config/ai-org-kit
cp mail.conf.example ~/.config/ai-org-kit/mail.conf
chmod 600 ~/.config/ai-org-kit/mail.conf   # そのあと SMTP を書き込む（Gmail ならアプリパスワード）

# 2. 送らずに試す（メールを送らず、画面に出す）
python3 report_mail.py --dry-run send --job "test" --status 0 --summary "hello" --body "ok"
```

設定は環境変数（`AIORG_MAIL_TO`・`AIORG_SMTP_HOST` など。`report_mail.py` の先頭を見てください）からも渡せます。

### ジョブから呼ぶ

いちばん小さいジョブのシェルの例です。`trap … EXIT` から送るので、何が起きても報告が届きます。

```bash
#!/usr/bin/env bash
LOG="$HOME/logs/morning-check-$(date +%F).log"
STATUS=1
trap 'python3 ~/claude-code-job-watch/report_mail.py send --job "Morning check" --status "$STATUS" --log "$LOG"' EXIT

# 30分で止める（終了コード 142 は「打ち切り」として報告される）
perl -e 'alarm 1800; exec @ARGV' claude -p "$(cat prompt.md)" >"$LOG" 2>&1
STATUS=$?
```

手順書（プロンプト）の最後に `prompt-block.txt` を足してください。Claude が出力の最後に `=== 完了報告 ===` の囲みを書き、
`report_mail.py` がそれを件名（要旨）と本文にします。囲みが無いときは、ログの終わりを使います。

### 見張り役

```bash
cp watch/config.example.json watch/config.json   # ジョブの名前の頭（macOS）か cron_jobs（Linux・WSL）を書く
AIORG_MAIL_DRY_RUN=1 bash watch/run.sh            # 1回試す
```

毎晩動かすには、`templates/watch.plist`（macOS：`__HOME__` を置き換えて `~/Library/LaunchAgents` に写し、
`launchctl bootstrap gui/$(id -u) <plist>`）か、`templates/crontab.example`（Linux・WSL）を使います。
くわしくは [`watch/README.md`](watch/README.md) を見てください。

### Claude Code のプラグインとして使う

```bash
claude plugin marketplace add masakazuimai/claude-code-job-watch
claude plugin install orectic-job-watch@orectic
```

Claude Code のセッション内では、`/plugin marketplace add masakazuimai/claude-code-job-watch` でマーケットプレイスを追加できます。

このプラグインが追加するのは、README にあるメールと見張り役の設定を Claude に案内するスキル `job-watch-setup` ひとつで、フックや MCP サーバーはなく、インストール時に実行される処理もありません。

プラグインフォルダー `orectic-job-watch/` に含まれるのは設定用のスキルだけで、ツールは手元にあるこのリポジトリのコピーから使います。

プロンプトの例

- 「毎朝 `claude -p` を実行する launchd ジョブに完了報告メールを設定して」
- 「WSL の cron で定期実行している `claude -p` ジョブに、毎晩の見張り役を追加して」
- 「定期実行している `claude -p` ジョブの報告が届かなくなったので、`unsent/` と見張り役を確認して」

報告は設定した SMTP サーバーだけに送信されます。サポートが必要な場合は [GitHub で Issue を作成してください](https://github.com/masakazuimai/claude-code-job-watch/issues)。

### ご意見・ご要望

このサンプルとAI組織キットへの[ご意見・ご要望をメールで送る](mailto:feedback@orecticdesign.com?subject=%5BAI%E7%B5%84%E7%B9%94%E3%82%AD%E3%83%83%E3%83%88%5D%20%E3%81%94%E6%84%8F%E8%A6%8B%E3%83%BB%E3%81%94%E8%A6%81%E6%9C%9B&body=%E4%BD%BF%E3%81%A3%E3%81%A6%E3%81%84%E3%82%8B%E7%94%BB%E9%9D%A2%EF%BC%9A%0A%E5%9B%B0%E3%81%A3%E3%81%9F%E3%81%93%E3%81%A8%E3%83%BB%E6%AC%B2%E3%81%97%E3%81%84%E6%A9%9F%E8%83%BD%EF%BC%9A)。

いただいた声は次の改善に使います。すべてに返事ができないことがあります。

### ライセンス

MIT です。[LICENSE](LICENSE) を見てください。

### ほかの部分

この2つは「AI組織キット for Claude Code」（2,980円・買い切り）の一部です。定期実行の雛形（重ねて動かさない・打ち切り・権限の渡し方）・部署（サブエージェント）の定義・フック・スキル・学びの台帳はキットにあります → https://kit.orecticdesign.com/gh

Anthropic の公式ではありません。「Claude」「Claude Code」は Anthropic の商標です。
