---
title: 'Building my own AI Agent app using Pi'
description: 'A year of building applications with AI, and how I built my own AI Agent to support my workflow'
pubDate: 'Dec 28 2026'
---

I would say that 2026 has been a full year of using AI. I did not gain much knowledge in my area of expertise, the frontend world, and the people I follow in the field have gradually moved into other areas. I am in the same boat: I used a lot of code generation this year and did not write much code myself. In two lines, here is what I achieved:

- AI Champion Award at my company
- Built my own AI Agent app, which helps me build other apps for my own needs: personal finance, health tracking, CLI tools...

Below is how I built the app, which I call banana-pi. As the name suggests, it is built on top of the pi.dev SDK. You can review the source code here: https://github.com/duongital/banana-pi. It is not really up to date, as I am moving to GOGS now.

## Screenshot:

![banana-pi preview](./attachments/SCR-20261228-ltof.png)

Here is what each tab does:

- Home: review some statistics and asking history
- Sessions: view all sessions created by the AI Agent
- Responses: save the answers I need to follow up on
- Agents: where I create a new agent
- Scheduler: create new schedulers that I run daily...
- Analytics: view all statistics on AI usage
- Poman: a minimal version of Postman
- Chat: similar to other AI chat apps
- Chat Pi Mode: open a chat in a directory, where the AI Agent can edit files, test, deploy...

## Simple Structure:

```mermaid
flowchart LR
    UI["Browser UI"] <--> Server["banana-pi server (on Raspberry Pi)"]
    Server <--> Agent["AI Agent\n(Pi SDK + tools)"]
    Agent <--> LLM["LLM"]
    Server <--> Sessions[("Session files")]
    Scheduler["Scheduler"] --> Agent
```

The application runs on a [Raspberry Pi](./using-raspberry-pi-as-vps) and can write code while I sleep. The idea is similar to Claude Code or ChatGPT Remote, but I can extend it myself and do whatever I like.
