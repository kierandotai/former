# Former

When Claude needs several decisions from you before it can finish a task, Former turns them into one private form instead of a long list of questions in chat. You answer on your phone or desktop, with an Ask Claude chat beside every question, and the chat that asked reads your answers back and keeps going.

## What you need

- A Claude account with artifacts turned on.
- Your own Former page. Open Former on Claude Explore and choose **Make your own** (or **Duplicate** on the artifact page). Your copy is private to you.

## How to use it

In a chat where Claude has open questions, type `/` and pick Former, or just say "put those questions in Former". Claude writes the form into your Former page and gives you a link. Answer it, tell the chat you're done, and it picks up your answers.

## What this plugin does

The plugin contains one skill. It uses Claude's artifact tools to find your Former page, write forms into its private database, and read your answers back. If it can't find your page, it asks for the link before it creates a new one.

## What it sends where

Forms and answers stay in your own Former page in your Claude account. The plugin runs no code on your computer and bundles no connector.

Public links, for people without Claude, are optional and off by default. They need the separate Former connector at `https://former.kieran-ai.workers.dev/mcp`, which you would add yourself. Only then does the skill send a form to that server, which hosts the public page and stores the answers people submit.

## Support

kieran@kierans.net
