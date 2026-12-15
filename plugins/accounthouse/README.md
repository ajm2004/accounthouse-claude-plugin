# AccountHouse for Claude

AccountHouse is a household money app for families and shared homes. This plugin connects Claude to your
AccountHouse account so you can understand and manage household money in plain words: where it goes each month,
how budgets are doing, which bills and subscriptions are coming up, and what is left to save. With your permission,
Claude can also make changes for you, such as adding or correcting an expense, adjusting a budget, approving a
recurring entry or recording that you paid a bill.

![AccountHouse](./assets/icon.png)

## Install

Find **AccountHouse** in the Claude directory, or in Claude Code:

```
/plugin marketplace add ajm2004/accounthouse-claude-plugin
/plugin install accounthouse@accounthouse
```

## What it adds to Claude

- **A connection to AccountHouse** (`.mcp.json`): the remote MCP server at `https://api.theaccounthouse.com/mcp`.
  The first time Claude uses it, AccountHouse asks you to sign in and choose what Claude may see and change, and in
  which of your households. Nothing else is installed or run: no scripts, no hooks, no local programs.
- **Skills** (`skills/`): playbooks Claude follows for common jobs, such as a monthly review, planning a budget,
  finding ways to spend less, reviewing subscriptions, approving recurring entries, bills due, income and cash flow,
  tidying categories, a financial health check, savings goals, closing the month, what-if scenarios, several
  households, the shopping list, Split and money owed, and continuing a saved plan.

## What is sent, and where

Claude sends requests only to `api.theaccounthouse.com`, the AccountHouse server, over HTTPS with the access you
granted when you signed in. AccountHouse answers with only the parts you turned on, as you could see them in the
app. Your name is shared about you; never your email address, phone number or username. Card numbers, expiry dates,
account numbers and single account balances are never sent.

## What it can never do

AccountHouse never makes payments, transfers or moves money. Recording a payment notes that you paid; pausing a
recurring expense does not cancel the service with the company. Deleting, writing off and changing many records at
once are shown to you first and need your go-ahead.

## Your control

In AccountHouse, under AI assistants, you can change what Claude may see or change, choose its households, pause
its changes, see every change it made, delete saved plans, or disconnect it. See
https://www.theaccounthouse.com/ai-assistants for setup and help.

## Requirements

An AccountHouse account. Answers are information to help you decide, not financial advice.

## Privacy Policy

How AccountHouse handles your data, including what is shared with AI assistants you connect and how long saved
plans are kept: https://www.theaccounthouse.com/privacy. Support: https://www.theaccounthouse.com/contact.
