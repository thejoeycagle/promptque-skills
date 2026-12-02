# PromptQue Skills

Free, open agent skills from [PromptQue](https://promptque.app/skills) for Grok Bot, Cursor and any agent that reads `SKILL.md` files.

## Skills

| Skill | What it does |
| --- | --- |
| [`lawsuit-settlement-defense`](skills/lawsuit-settlement-defense/SKILL.md) | For a business owner hit with a lawsuit or demand letter they believe is frivolous: computes the answer deadline, vets the plaintiff and their lawyer (serial-filer checks via CourtListener), picks apart each claim, estimates a settlement range and drafts a settlement letter to opposing counsel for the owner to review. |

**Not legal advice.** The skills produce research, analysis and drafts for you to review. They are not a lawyer and do not create an attorney-client relationship.

## MCP server (included)

`mcp.json` adds the public, read-only **PromptQue Skills** MCP server (`https://xjnerbfhjuthhgfafggy.supabase.co/functions/v1/skills-mcp`, no key, no sign-in):

- `list_skills`, `get_skill` — skills as tools, plus MCP prompts and `skill://` resources
- `compute_answer_deadline` — answer due date from the service date (FRCP 12 / 6(a), US federal holidays)
- `docket_search_links` — CourtListener and PACER search links for a plaintiff, attorney or firm

Nothing is sent, filed or stored. For live docket research, also add the free [CourtListener MCP](https://github.com/freelawproject/courtlistener-mcp) (`https://mcp.courtlistener.com/`, free CourtListener account).

## Use

- **Grok Bot:** install the plugin, or say "Save this as a skill called lawsuit-settlement-defense" and paste the SKILL.md.
- **Cursor:** install the plugin, or copy the folder to `~/.cursor/skills/lawsuit-settlement-defense/`.
- Then: "I've been served with a lawsuit. Use the lawsuit-settlement-defense skill." and attach the complaint.

## Test

1. Install the plugin; confirm `/lawsuit-settlement-defense` appears in the skill picker.
2. Ask: "Served 2026-12-04 in federal court. When is my answer due?" — expect 2026-12-28 (Christmas + weekend roll-forward) via `compute_answer_deadline`.
3. Ask it to vet a sample plaintiff firm name — expect CourtListener links and a reminder that name matches are only leads.

License: MIT.
