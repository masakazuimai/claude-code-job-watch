---
name: job-watch-setup
description: Set up completion-report mail (report_mail.py) and the nightly watchdog (watch/) for Claude Code jobs that run unattended with claude -p from launchd or cron. Use when the user asks to be notified when a scheduled claude -p job fails, times out, or never runs.
---

# Set up Job Watch

## Confirm the setup

Explain that the job wrapper reports how each run ended and the nightly
watchdog checks for missing reports and scheduler problems. Confirm which jobs
to monitor, which scheduler they use, and where to keep the tools.

Ask before writing any file outside the project. Show the intended paths,
including the stable tools folder, the mail settings file, and any job or
scheduler files you plan to create or update.

## Copy the bundled tools

`${CLAUDE_PLUGIN_ROOT}` changes when the plugin updates. Copy the tools to the
stable folder the user chooses. The default is `~/claude-code-job-watch`.
Use that folder in job scripts and the watchdog schedule. Never write state
or configuration inside `${CLAUDE_PLUGIN_ROOT}`.

Copy `${CLAUDE_PLUGIN_ROOT}/report_mail.py`, `${CLAUDE_PLUGIN_ROOT}/watch/`,
`${CLAUDE_PLUGIN_ROOT}/templates/`, and `${CLAUDE_PLUGIN_ROOT}/prompt-block.txt`.
For a new destination, run the following after any required approval. If the
folder already contains a setup, preserve its config and state.

```bash
STABLE="$HOME/claude-code-job-watch"
mkdir -p "$STABLE"
cp -R "${CLAUDE_PLUGIN_ROOT}/report_mail.py" "${CLAUDE_PLUGIN_ROOT}/watch" \
  "${CLAUDE_PLUGIN_ROOT}/templates" "${CLAUDE_PLUGIN_ROOT}/prompt-block.txt" "$STABLE/"
```

## Configure and test mail

If the settings file already exists, keep it and ask the user to update it
in their editor. For new settings, get approval before running:

```bash
mkdir -p "$HOME/.config/ai-org-kit"
cp "${CLAUDE_PLUGIN_ROOT}/mail.conf.example" "$HOME/.config/ai-org-kit/mail.conf"
chmod 600 "$HOME/.config/ai-org-kit/mail.conf"
```

Have the user enter the recipient, SMTP host, user, and password themselves in
their editor. Gmail uses an app password. Never ask the user to paste a
password into chat, print the settings file, or commit it.

From the stable folder, run the README dry-run command first:

```bash
python3 report_mail.py --dry-run send --job "test" --status 0 --summary "hello" --body "ok"
```

Only after the user says yes, repeat the test without `--dry-run` and with
`AIORG_MAIL_DRY_RUN` unset to send a real message.

## Wrap each job

Append the contents of the copied `prompt-block.txt` to the job's prompt so
the log ends with the completion-report block. Adapt the README wrapper below
to the job's name, existing paths, and timeout. Use the chosen stable folder
for `report_mail.py`. Ensure the scheduler can find `claude`, `perl`, and
`python3`, and use an absolute prompt path if its working directory differs.

```bash
#!/usr/bin/env bash
STABLE="$HOME/claude-code-job-watch"
LOG="$HOME/logs/morning-check-$(date +%F).log"
STATUS=1
trap 'python3 "$STABLE/report_mail.py" send --job "Morning check" --status "$STATUS" --log "$LOG"' EXIT

mkdir -p "$(dirname "$LOG")" || exit
# Stop after 30 minutes. Exit code 142 is reported as timed out.
perl -e 'alarm 1800; exec @ARGV or exit 127' claude -p "$(cat prompt.md)" >"$LOG" 2>&1
STATUS=$?
exit "$STATUS"
```

## Configure and schedule the watchdog

Copy the stable folder's `watch/config.example.json` (bundled as
`${CLAUDE_PLUGIN_ROOT}/watch/config.example.json`) to `watch/config.json` if
the latter is absent. Replace the example entries with the user's jobs.

- On macOS, set `label_prefixes` to match the monitored LaunchAgent labels
  and set `self_label` to the watchdog's label.
- On Linux or WSL, set `cron_jobs`. Each `name` must match the wrapper's
  `--job` value and each `schedule` must match the five time fields in crontab.
  The watchdog interprets schedules in the machine's time zone.

Try the watchdog from the stable folder before scheduling it:

```bash
AIORG_MAIL_DRY_RUN=1 bash "$STABLE/watch/run.sh"
```

This writes local logs and state and prints the report to standard output.
Ask before loading a launchd job or editing crontab.

- On macOS, use `${CLAUDE_PLUGIN_ROOT}/templates/watch.plist`. Replace
  `__HOME__` with the absolute home path and adjust the script and log paths
  if the stable folder differs from the default. Match the plist label to
  `self_label`. Save the plist in `~/Library/LaunchAgents`, then load it with
  `launchctl bootstrap "gui/$(id -u)" "$PLIST"`, where `PLIST` is its absolute path.
- On Linux or WSL, adapt the nightly entry from
  `${CLAUDE_PLUGIN_ROOT}/templates/crontab.example` with absolute paths to the
  stable folder, add it to the existing crontab, and verify it with `crontab -l`.

## What it sends and where

The reporter and watchdog connect only to the SMTP server the user configures.
Job reports include the job name, status, summary, and the end of the job log
when a log is supplied. Failed deliveries stay in `unsent/` under the stable
folder. Keep secrets out of job logs.

## Troubleshooting

- If SMTP authentication fails, have the user check their SMTP username and
  password in their editor. For Gmail, check that they entered an app password.
- For a missing email, check the stable folder's `unsent/` for a saved report
  and its delivery error.
- `AIORG_MAIL_DRY_RUN=1` prints the report without sending it. Check whether it
  is set in the job environment if delivery was expected.
- If a macOS job shows as unloaded, check
  `launchctl print "gui/$(id -u)/$LABEL"` with its LaunchAgent label.
- A Mac that the watchdog determines was asleep or powered off at the
  scheduled time is excluded from the missed-report failure count.
