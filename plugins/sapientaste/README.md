# Sapientaste on-demand

The same Sapientaste (same skills, rules, references and checks), for people who use their AI for much more than app
design and want it **only when they call it**.

- No hooks: nothing is added to your chats until you call Sapientaste.
- Skills start only when you call them: `/sapientaste:design`, `/sapientaste:deslop`, `/sapientaste:animate`,
  `/sapientaste:color`, `/sapientaste:assets`, `/sapientaste:check` (Codex: `$design`, `$deslop`, …), or when you ask
  for Sapientaste by name. Once called, Sapientaste runs its full method, including its own follow-up steps.
- The server knows you chose on-demand and leaves out its "use automatically" instructions.
- You get every update, the same day as the normal version.

## Install

Claude Code:
```
claude plugin marketplace add sapientaste/sapientaste-ondemand
claude plugin install sapientaste@sapientaste-ondemand
```
Then type `/mcp`, pick sapientaste and sign in with the email you bought with.

Codex:
```
codex plugin marketplace add sapientaste/sapientaste-ondemand
codex plugin add sapientaste@sapientaste-ondemand
codex mcp add sapientaste --url "https://sapientaste.com/mcp?mode=on-demand"
```
Your browser opens to sign in. Then quit Codex and open it again. There are no hooks to trust.

Grok Build (Cursor) imports Claude Code plugins: install it in Claude Code first, then turn on "Third-Party Plugins, Skills,
and Configurations" in Grok Build's settings.

Switching from the normal version: uninstall it first (`claude plugin uninstall sapientaste@sapientaste`,
`codex plugin remove sapientaste@sapientaste`, then `codex mcp remove sapientaste` before the add above), so only one copy is active.

## Update
- Claude Code: `claude plugin marketplace update sapientaste-ondemand && claude plugin update sapientaste@sapientaste-ondemand`
- Codex: `codex plugin marketplace upgrade sapientaste-ondemand`

Help: contact@sapientaste.com · https://sapientaste.com
