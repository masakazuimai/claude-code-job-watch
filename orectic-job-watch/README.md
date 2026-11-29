# Orectic Job Watch

Orectic Job Watch is a Claude Code plugin with one skill, `job-watch-setup`.
The skill guides Claude through setting up completion-report mail and a nightly
watchdog for `claude -p` jobs run from launchd or cron. The reports show how jobs
ended, and the watchdog checks for missing reports and scheduler problems.

The tools live at the root of the project repository. Follow the [repository
README's Quick start](https://github.com/masakazuimai/claude-code-job-watch#quick-start)
to get your own copy, then tell Claude where you keep it. The plugin contains no
scripts, hooks, or MCP servers. Nothing runs when you install it.

Reports are sent only to the SMTP server you configure. A job report includes the
job name, status, summary, and the end of the job log when available. The reporter
can include more of the log when it finds a completion-report block.

## Install

```bash
claude plugin marketplace add masakazuimai/claude-code-job-watch
claude plugin install orectic-job-watch@orectic
```

## Example prompts

- “Set up completion-report mail for my launchd job that runs `claude -p` every morning.”
- “Add the nightly watchdog for my scheduled `claude -p` cron jobs on WSL.”
- “My scheduled `claude -p` job stopped sending reports. Check the unsent folder and the watchdog.”

## Troubleshooting and support

For setup and mail delivery help, see the [repository README](https://github.com/masakazuimai/claude-code-job-watch#readme).
For scheduler setup and watchdog status descriptions, see [watch/README.md](https://github.com/masakazuimai/claude-code-job-watch/blob/HEAD/watch/README.md).
For support, [open a GitHub issue](https://github.com/masakazuimai/claude-code-job-watch/issues).

## License

[MIT](LICENSE).

Not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.
