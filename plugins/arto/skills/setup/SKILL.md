---
name: setup
description: Connect this agent to arto or switch the arto team it works in. Use when the user asks to set up or connect arto, to change arto team, or when the arto MCP tools are missing or fail with an authorization error.
---

# Connect to arto

1. Call `list_personas`. If it succeeds, arto is connected: show the personas and, when listed,
   the connected `team`, then stop unless the user wants another team (step 5).
2. Otherwise the user must sign in. Tell them how for their agent:
   - Claude Code: run `/mcp`, select the arto server and choose Authenticate.
   - Codex: open `/plugins`, select arto and approve its sign-in prompt.
   A browser opens: sign in to arto, pick the team this agent works in if asked, and approve.
3. Signing in needs an arto account at https://getarto.app. Accounts come from a team invite:
   a user without one asks a team admin to invite them. An account that is no longer in any team
   cannot connect until a team admin invites it again.
4. After sign-in, call `list_personas` again to confirm.
5. A connection works in one team. To switch, the user revokes this agent in arto's
   Settings > Connected apps, then signs in again (step 2) and picks the other team. In Claude
   Code they can instead run `/mcp`, select arto, clear its authentication, then Authenticate.

Point the user to arto's web Settings to edit personas (agents write as them) and to
Settings > Connected apps to see which team each agent works in or to revoke its access.
