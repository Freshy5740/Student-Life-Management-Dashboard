# 2. Set up with ChatGPT

About 15 minutes. Do [step 1](1-setup-obsidian.md) first.

**You need:** the [ChatGPT desktop app](https://chatgpt.com/download) on the computer with your vault. The website and the phone app can't open a folder on your computer. How many scheduled tasks you get depends on your plan; this uses two.

## Connect your calendar (optional, but it helps a lot)

Open the plugin directory in ChatGPT and install **Google Calendar**. Skip this and the routines still run, just without your schedule.

## Let ChatGPT set up your vault

1. In the desktop app, click **Choose project** under the message box and create one that works in a folder. Pick **Life Dashboard**. (In Codex, open the folder there instead.)
2. When it asks about permissions, let it **edit files inside this folder**. It doesn't need full access to your computer.
3. Copy everything in [`prompts/chatgpt/1-setup.md`](../prompts/chatgpt/1-setup.md) and paste it in.
4. Answer its questions. "Skip" is always fine.

## Turn on the routines

Do this twice, once for each routine, **inside the same Life Dashboard project**:

| | Nightly Check-in | Sunday Paper |
|---|---|---|
| Prompt to paste | [`2-nightly-check-in.md`](../prompts/chatgpt/2-nightly-check-in.md) | [`3-sunday-paper.md`](../prompts/chatgpt/3-sunday-paper.md) |
| Then say | "Run this every day at 9:40 PM" | "Run this every Sunday at 5:40 PM" |

1. Start a new chat in the project, paste the prompt and send it. That's your test run.
2. Look at what changed in Obsidian.
3. If you're happy with it, stay in that chat and tell ChatGPT when to run it again.
4. Check that it shows up under **Scheduled**, and that it's set to run in your Life Dashboard folder with permission to edit files there.

**The computer has to be on and awake, with ChatGPT open, when a routine runs.** Pick a time when it usually is.

Menus change. If something isn't where this says, check [ChatGPT's guide to scheduled tasks](https://learn.chatgpt.com/docs/automations).

Next: [how to use it](3-how-to-use.md)
