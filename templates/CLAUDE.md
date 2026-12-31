# CLAUDE.md — <YOUR PROJECT NAME>

> Generic OpenForgeAi template for tools that read a `CLAUDE.md`. Keep it short and
> point at the single source of truth.

1. Read `AGENTS.md` and the project's `CURRENT_STATE` file first. They are the
   single source of truth for roles, gates, protected zones and limits.
2. Posture: pt-BR / `<your language>`, direct, **fail-closed** — never claim
   done/ready/passing without evidence from the real gates.
3. Respect ignore files and the file-size read limit. Do not touch protected zones
   without an explicit order and a reviewed diff.
4. IP guardrail: never copy private identifiers into a public repo or an external
   service; prove a clean pre-publish scan before any public remote.
