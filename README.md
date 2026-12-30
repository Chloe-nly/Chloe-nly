<h1 align="center">Hi, I'm Chloe 👋</h1>
<p align="center"><strong>AI Systems · AI Agents · Machine Learning</strong></p>
<p align="center">I build AI applications and contribute to open source.<br>I'm looking for an internship in AI engineering or machine learning.</p>

## Multi-agent systems

### [Agent Postbox](https://github.com/carrotreef/agent-postbox) · Collaborator

Agent Postbox gives AI assistants a shared local mailbox for tasks and group discussions. I tested the macOS integration and checked what happens when a message is sent twice.

- [WorkBuddy Desktop on macOS](https://github.com/carrotreef/agent-postbox/issues/1#issuecomment-8140719208) · I verified that WorkBuddy could import the Skill from a local package and list it as installed.
- [Codex ↔ WorkBuddy handoff](https://github.com/carrotreef/agent-postbox/issues/1#issuecomment-8213327441) · I manually relayed WorkBuddy’s review of a sample task to Codex. Codex verified the read receipt and posted the reply to the original group. Replaying the same request created no duplicate message.

## AI applications

I contributed two companion apps to [PenguinHarness](https://github.com/Prism-Shadow/penguin-harness-apps). Both run inside an agent’s workspace.

| Project | What I built | Merged PR |
| --- | --- | --- |
| [🐧 Penguin Hut](https://github.com/Prism-Shadow/penguin-harness-apps/tree/main/plugins/penguin-hut)<br>[企鹅小屋 · 中文说明](https://github.com/Prism-Shadow/penguin-harness-apps/blob/main/plugins/penguin-hut/README.zh.md) | A penguin that keeps you company during a study session. Local rules drive its behavior and focus timer. Only chat calls the model. | [#46](https://github.com/Prism-Shadow/penguin-harness-apps/pull/46) |
| [☁️ Cloudy Planet](https://github.com/Prism-Shadow/penguin-harness-apps/tree/main/plugins/cloudy-planet)<br>[云上星球 · 中文说明](https://github.com/Prism-Shadow/penguin-harness-apps/blob/main/plugins/cloudy-planet/README.zh.md) | A mood journal with a conversational companion. Users can chat through PenguinHarness or connect an OpenAI-compatible API. | [#72](https://github.com/Prism-Shadow/penguin-harness-apps/pull/72) |

## Software engineering

### [Classroom Buzzer System · 课堂抢答系统](https://github.com/Chloe-nly/ClassroomBuzzerSystem)

A Windows classroom quiz app for local networks. Teachers post questions, students buzz in or submit answers, and the server updates the scoreboard.

**What happens when two students buzz in at once?** The server checks the round and records the winner under the same lock. Later requests can’t overwrite the winner. For multiple-choice questions, a per-round set of student IDs prevents duplicate scoring.

[Run locally](https://github.com/Chloe-nly/ClassroomBuzzerSystem#本地运行) · [Winner selection](https://github.com/Chloe-nly/ClassroomBuzzerSystem/blob/0337b5df3eaa824423ad60fbbec6f579fb730fea/ClassroomBuzzerServer/BuzzerServer.cs#L352-L394) · [Duplicate handling](https://github.com/Chloe-nly/ClassroomBuzzerSystem/blob/0337b5df3eaa824423ad60fbbec6f579fb730fea/ClassroomBuzzerServer/BuzzerServer.cs#L489-L517)

`C#` · `.NET 10` · `Windows Forms` · `TCP` · `EF Core` · `SQL Server LocalDB`

## Interests

I'm interested in how agents choose tools, how to evaluate their decisions, and when local rules can reduce model calls and latency.
