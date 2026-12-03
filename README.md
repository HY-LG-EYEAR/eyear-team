# eyear-team

How the four EYEAR developers coordinated across four repositories, and the configuration of the shared AWS EC2 server.

Each member worked in their own repository with [Claude Code](https://claude.com/claude-code) as a coding agent. Interface changes and requests between components did not go through chat. They went into a **git-based inbox**: one Markdown file per member in this repository, which that member's agent reads automatically at the start of every session.

## How it works

```mermaid
sequenceDiagram
  participant A as Sender (member + agent)
  participant T as eyear-team (git)
  participant B as Receiver's agent
  A->>A: Interface change in own repo (e.g. Node schema 0.2)
  A->>A: Agent drafts a message, member approves the wording
  A->>T: Append to inbox/<receiver>.md, commit and push
  B->>T: Session-start hook: git pull, print RULES.md + own inbox
  B->>B: Agent summarizes new messages before any work
  B->>T: Reply in sender's inbox, delete handled items
```

- **One file per member:** [banseok](inbox/banseok.md) · [hyochang](inbox/hyochang.md) · [jungbin](inbox/jungbin.md) · [yewon](inbox/yewon.md). Messages are appended at the bottom; only the receiver deletes them, and the history stays in git.
- **Fixed format** ([RULES.md](RULES.md)): a one-line title, the kind (change notice, request, question, reply), a short body, a link to the agreed document and commit, the action needed, and whether a reply is expected. Agreed facts (schemas, topics) live in the owner's repository; the message only points to them.
- **Human in the loop:** an agent never writes to another member's inbox without showing the draft first, and pushing is done by the member.
- **What may not be written here:** raw video or audio, face or voice data, passwords, and API keys. This repository is public.

## In numbers

27 messages between 4 members from 2026-11-06 to 2026-11-27, during which the Node schema went from 0.1 to 0.2, WorldSnapshot 2.0 was agreed, and the whole chain moved onto AWS EC2.

Examples from the history:

| Date | Exchange | Commits |
| --- | --- | --- |
| 11-19 | Node → World Model: real Node messages were all rejected by the parser because of `schema_version: "0.2"`. Fixed and confirmed the same day | [2a28373](https://github.com/HY-LG-EYEAR/eyear-team/commit/2a28373), [0f58b60](https://github.com/HY-LG-EYEAR/eyear-team/commit/0f58b60) |
| 11-25 → 11-26 | A dry run with a recorded Node session found the sleep question asked twice. The World Model fixed the person ID inside a track the next day | [37855b6](https://github.com/HY-LG-EYEAR/eyear-team/commit/37855b6), [b4f5a81](https://github.com/HY-LG-EYEAR/eyear-team/commit/b4f5a81) |
| 11-26 | World Model added an appliance simulator, so the integration plan moved appliance tests from step 8 to step 2 | [b9907ae](https://github.com/HY-LG-EYEAR/eyear-team/commit/b9907ae) |

## Contents

| Path | What |
| --- | --- |
| [RULES.md](RULES.md) | Message rules every agent reads at session start (Korean) |
| [inbox/](inbox/) | One inbox per member |
| [docs/connections.md](docs/connections.md) | Who sends what to whom over MQTT and HTTP (Korean) |
| [docs/integration_2026-11-26.md](docs/integration_2026-11-26.md) | Record of the first integration test plan (Korean) |
| [deploy/](deploy/README.md) | AWS EC2 server: systemd units, Mosquitto config, auto-deploy script (Korean) |

## Setup (each member, once)

1. Clone this repository next to your work repository, because the hook uses the relative path `../eyear-team`.

   ```
   <any folder>/
   ├── eyear-worldmodel/   ← your work repository (eyear-node, eyear-orchestrator, eyear-app, ...)
   └── eyear-team/         ← this repository
   ```

2. Add the following to the end of your work repository's `CLAUDE.md`, replacing `<id>` with banseok, hyochang, jungbin, or yewon.

   ```markdown
   ## 팀 공유 (eyear-team inbox)
   - 다른 팀원에게 알릴 내용은 `../eyear-team/inbox/<받는 사람 id>.md`에 쓴다.
   - 세션 시작 훅이 eyear-team을 pull 하고 RULES.md와 내 inbox(`inbox/<id>.md`)를 출력해 준다.
     규칙은 RULES.md를 따르고, inbox에 항목이 있으면 작업 전에 먼저 알린다.
   ```

3. Create `.claude/settings.local.json` in your work repository (personal, do not commit). The hook pulls this repository and prints the rules and your inbox at session start; `additionalDirectories` lets the agent write to other inboxes. A `@../` import in `CLAUDE.md` does not work because the file is outside the project folder.

   ```json
   {
     "permissions": {
       "additionalDirectories": ["<absolute path of eyear-team on your computer>"]
     },
     "hooks": {
       "SessionStart": [
         {
           "hooks": [
             {
               "type": "command",
               "command": "d=\"$CLAUDE_PROJECT_DIR/../eyear-team\"; git -C \"$d\" pull --ff-only -q 2>/dev/null || echo \"[eyear-team] pull 실패: 아래 내용이 최신이 아닐 수 있음 (원격 설정·네트워크·로컬 변경 확인)\"; cat \"$d/RULES.md\" \"$d/inbox/<id>.md\"",
               "timeout": 20
             }
           ]
         }
       ]
     }
   }
   ```

   - Merge with an existing `settings.local.json` if you have one.
   - The pull uses `--ff-only`, so local uncommitted changes are never overwritten; the hook only prints a warning.
   - macOS and Linux. On Windows the hook needs Git Bash.

Without Claude Code, write messages by hand in the same format.
