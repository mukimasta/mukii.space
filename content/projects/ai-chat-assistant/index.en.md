---
title: "AI Chat Assistant"
date: 2026-11-18
draft: false
---


{{< side img="11-chat-list.svg" width="60%" align="center" >}}
**Chats**　An operator talks with dozens of merchants at once, and unread counts often show 99+. The rule docs already answer many of these questions.
{{< /side >}}

{{< side img="12-authorize.svg" width="60%" align="center" >}}
**Setup**　Scan a code to authorize, flip the switch, and it starts. It only listens to merchants on the authorized list.
{{< /side >}}

{{< side img="13-settings.svg" width="60%" align="center" >}}
**AI reply settings**　Pick a reply style and knowledge bases. Common questions can be written as templates.
{{< /side >}}

{{< side img="14-workbench.svg" width="60%" align="center" >}}
**Workbench**　When the AI is confident, it replies on its own. When it isn't, the operator checks the reply before it goes out.
{{< /side >}}

{{< side img="15-dashboard.svg" width="60%" align="center" >}}
**Dashboard**　Counts of messages received, replies generated and sent, and the adoption rate.
{{< /side >}}

{{< side img="16-review.svg" width="60%" align="center" >}}
**Review**　With the sources and reasoning side by side, judge one by one whether the AI got it right.
{{< /side >}}

## Session state machine

{{< session-state lang="en" >}}

## How it works

![Architecture](21-architecture.svg)

{{< side img="22-servers.svg" width="60%" align="center" >}}
**Many servers**　Four servers, and each request lands on a random one, so you can't count on where the last one ran.
{{< /side >}}

{{< side img="23-cloud-db.svg" width="60%" align="center" >}}
**The cloud database is the only source of truth**　All state lives in the cloud. If a server is reset and the work moves to another, the operator doesn't have to log in again.
{{< /side >}}

{{< side img="24-cli-service.svg" width="60%" align="center" >}}
**Distributed chat app CLI service**　The CLI is wrapped into four entry points: login, logout, refresh and invoke. Before every call it pulls credentials from the cloud, so the business code uses it as if it were on one machine.
{{< /side >}}

{{< side img="25-cli-conflicts.svg" width="60%" align="center" >}}
**Conflicts to handle**　Without it, credentials are scattered across machines, and you get "not logged in" and expired credentials. With it, you still have to handle conflicts like two refreshes at once, a logout during a refresh, and send timeouts.
{{< /side >}}

{{< side img="26-session-state.svg" width="60%" align="center" >}}
**By session, not by message**　Merchants often split one question into several messages, so the AI only gets them after 15 seconds of quiet. If the operator replies first, the AI steps aside.
{{< /side >}}

{{< side img="27-ai-io.svg" width="60%" align="center" >}}
**Trust the AI**　Instead of fencing it in with rules, tell it who it is and give it full context and settings. It replies in JSON: what to say, which message it answers, its sources, its reasoning and its confidence.
{{< /side >}}

{{< side img="28-optimize.svg" width="60%" align="center" >}}
**Improving replies**　Find problems through automated evals, human scoring and user interviews. If the way it replies is off, change the prompt (14 versions in all). If the knowledge base is missing something, get it filled in. The adoption rate went from about 10% to 35%.
{{< /side >}}
