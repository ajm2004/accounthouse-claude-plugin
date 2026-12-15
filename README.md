# AccountHouse for Claude

The [AccountHouse](https://www.theaccounthouse.com) plugin for Claude. AccountHouse is a household money app for
families and shared homes; this plugin lets Claude understand and manage your household money in plain words, with
your own AccountHouse account.

This repository holds only the plugin: a manifest, the address of the AccountHouse server, a set of skills
(playbooks for jobs such as a monthly review, planning a budget, reviewing subscriptions or continuing a saved plan),
an icon, and this documentation. There is no code to run. AccountHouse itself, including the server the plugin
talks to, is not here.

## Install

In Claude, the plugin is listed in the directory as **AccountHouse**. In Claude Code you can also add it from here:

```
/plugin marketplace add ajm2004/accounthouse-claude-plugin
/plugin install accounthouse@accounthouse
```

The first time Claude uses it, AccountHouse asks you to sign in and choose what Claude may see and change, and in
which of your households. The plugin itself is in [`plugins/accounthouse`](plugins/accounthouse), with its own
README describing what it sends and where.

If you already connected the AccountHouse connector in Claude, you have the same tools; the plugin adds the skills.

## What it can never do

AccountHouse never makes payments, transfers or moves money. Deleting, writing off and changing many records at once
are shown to you first and need your go-ahead. You can change access, pause changes or disconnect at any time in
AccountHouse under AI assistants.

## Privacy Policy

https://www.theaccounthouse.com/privacy. Support: https://www.theaccounthouse.com/contact.
Setup and help: https://www.theaccounthouse.com/ai-assistants.
