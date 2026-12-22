# 2. Set up with Claude

About 15 minutes. Do [step 1](1-setup-obsidian.md) first.

**You need:** the [Claude desktop app](https://claude.com/download) on the computer with your vault, and a paid plan for the scheduled routines.

## Connect your calendar (optional, but it helps a lot)

In Claude's settings, open the connectors page and connect **Google Calendar**. Skip this and the routines still run, just without your schedule.

## Let Claude set up your vault

1. In the desktop app, start a new chat and add your **Life Dashboard** folder from the **+** menu.
2. Copy everything in [`prompts/claude/1-setup.md`](../prompts/claude/1-setup.md) and paste it in.
3. Answer its questions. "Skip" is always fine.

## Turn on the routines

Do this twice, once for each routine:

| | Nightly Check-in | Sunday Paper |
|---|---|---|
| Prompt to paste | [`2-nightly-check-in.md`](../prompts/claude/2-nightly-check-in.md) | [`3-sunday-paper.md`](../prompts/claude/3-sunday-paper.md) |
| How often | Daily, in the evening | Weekly, Sunday late afternoon |

1. In the sidebar, open **Scheduled**, then **New task → Set up manually**.
2. Give it a name and paste the prompt.
3. Set how often it runs.
4. Pick your **Life Dashboard** folder. **Require this computer** turns on by itself.
5. Choose the approval mode. **Auto** lets it finish without you. **Manual** asks first, so a run waits if you're not there. Starting on Manual for a day or two is a good way to see what it does.
6. Save, then run it once by hand from the Scheduled page and look at what changed.

**The computer has to be on and awake, with Claude open, when a routine runs.** Pick a time when it usually is.

Menus change. If something isn't where this says, check [Claude's guide to scheduled tasks](https://claude.com/docs/cowork/scheduled-tasks).

Next: [how to use it](3-how-to-use.md)
