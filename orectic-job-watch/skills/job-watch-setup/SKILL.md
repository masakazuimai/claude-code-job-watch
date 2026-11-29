---
name: job-watch-setup
description: Set up completion-report mail and a nightly watchdog for scheduled claude -p jobs.
---

# Set up Job Watch

## Find the tools folder

The tools are not bundled with the plugin. Ask where the user keeps their
copy of the `claude-code-job-watch` repository. The default is
`~/claude-code-job-watch`. Call this the tools folder.

If the user has no copy, point them to the [repository README's Quick start](https://github.com/masakazuimai/claude-code-job-watch#quick-start)
and wait for them to get the tools themselves. Do not download, clone, or
install anything for them.

Before running anything from the tools folder, read `report_mail.py`,
`watch/run.sh`, `watch/watch.py`, and any other files you plan to run.
Tell the user what each does. The reporter formats and sends job reports,
the watchdog checks scheduler state and local report records, and the
watchdog runner applies a timeout, saves a log, and calls the reporter.

Confirm which jobs to monitor and which scheduler they use. Show the paths
you plan to change and ask before writing files outside the project.

## Configure and test mail

Ask the user to copy `mail.conf.example` from the tools folder to
`~/.config/ai-org-kit/mail.conf`, set its permissions to `600`, and fill in
the recipient, SMTP host, SMTP user, and password in their own editor. If
the file already exists, ask them to update it in place. Use
`YOUR_SMTP_PASSWORD` if you need to show a placeholder.

Never ask the user to paste a password into chat. Never open, read, print,
or commit the mail settings file. Never read credentials from environment
variables.

From the tools folder, run a dry run first:

```bash
python3 report_mail.py --dry-run send --job "test" --status 0 --summary "hello" --body "ok"
```

Show the result and ask whether to send a real test message. Only after the
user says yes, repeat the command without `--dry-run` and with
`AIORG_MAIL_DRY_RUN` unset.

## Wrap each job

Append the contents of `prompt-block.txt` from the tools folder to the job's
prompt so Claude writes a completion-report block. Adapt this wrapper to
the job name, timeout, and paths. Set `TOOLS` to the user's tools folder and
`PROMPT` to the absolute path of the job's prompt. Make sure the scheduler
can find `claude`, `perl`, and `python3`.

```bash
#!/usr/bin/env bash
TOOLS="$HOME/claude-code-job-watch"
PROMPT="/absolute/path/to/prompt.md"
LOG="$HOME/logs/morning-check-$(date +%F).log"
STATUS=1
trap 'python3 "$TOOLS/report_mail.py" send --job "Morning check" --status "$STATUS" --log "$LOG"' EXIT

mkdir -p "$(dirname "$LOG")" || exit
# Stop after 30 minutes. Exit code 142 means the job timed out.
perl -e 'alarm 1800; exec @ARGV or exit 127' claude -p "$(cat "$PROMPT")" >"$LOG" 2>&1
STATUS=$?
exit "$STATUS"
```

## Configure and schedule the watchdog

In the tools folder, copy `watch/config.example.json` to `watch/config.json`
if it does not exist. Replace the example entries with the user's jobs.

- On macOS, set `label_prefixes` to match the monitored LaunchAgent labels
  and set `self_label` to the watchdog's own label.
- On Linux or WSL, set `cron_jobs`. Each `name` must match the wrapper's
  `--job` value and each `schedule` must match the five time fields in
  crontab. The watchdog uses the machine's time zone.

From the tools folder, dry-run the watchdog before scheduling it:

```bash
AIORG_MAIL_DRY_RUN=1 bash watch/run.sh
```

This updates local logs and state and prints the report to standard output.
Ask before running `launchctl bootstrap` or editing crontab.

- On macOS, use `templates/watch.plist` from the tools folder. Replace
  `__HOME__` with the absolute home path and adjust the script and log paths
  to match the tools folder. Match the plist label to `self_label`. Save
  the plist in `~/Library/LaunchAgents` and load it with
  `launchctl bootstrap "gui/$(id -u)" "$PLIST"`, where `PLIST` is its absolute path.
- On Linux or WSL, adapt the nightly entry from the tools folder's
  `templates/crontab.example` to use absolute paths to the tools folder.
  Add it to the existing crontab and verify it with `crontab -l`.

## What it sends and where

Reports go only to the SMTP server the user configures. Job reports include
the job name, status, and summary. When a log is supplied, the reporter can
include the log tail or longer log output if it finds a completion-report
block. Keep secrets out of job logs. Failed deliveries are saved in
`unsent/` in the tools folder.

## Troubleshooting

- If SMTP authentication fails, have the user check the SMTP username and
  password in their own editor.
- For a missing email, check `unsent/` in the tools folder for a saved report
  and its delivery error.
- Check whether `AIORG_MAIL_DRY_RUN=1` is set if the report was printed and
  no email arrived.
- On macOS, check an unloaded job with
  `launchctl print "gui/$(id -u)/$LABEL"` using its LaunchAgent label.
- On Linux or WSL, check that the names and schedules in `watch/config.json`
  in the tools folder match the job wrappers and crontab.
