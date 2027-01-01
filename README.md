<!--
  OpenForgeAi — public, universal framework for AI-assisted engineering.
  Audience: professional engineers and hobbyists working alongside AI agents.
  License: MIT. No vendor lock-in, no proprietary references.
-->

# OpenForgeAi

**An open, universal playbook for building real hardware, firmware and software with AI agents — without losing engineering rigor.**

OpenForgeAi is a vendor-neutral set of governance rules, review cycles and
"as-code" engineering flows that let one or more AI assistants work on a project
the way a disciplined engineering team does: fail-closed, evidence-first, and
reproducible. It targets **professional engineers** and **serious hobbyists**
who pair with AI (chat assistants, coding agents, MCP tools) and want the output
to survive a bench test and a field deployment — not just look finished.

It is **framework and discipline, not a product**. Bring your own EDA tool
(e.g. KiCad), your own MCU toolchain, your own UI stack. OpenForgeAi tells you
*how to drive them with an agent safely*.

---

## PT-BR — Resumo

OpenForgeAi é um conjunto aberto e universal de regras de governança, ciclos de
revisão e fluxos de engenharia "as-code" para trabalhar com agentes de IA mantendo
rigor de engenharia: **fail-closed** (nunca declarar pronto sem evidência),
reprodutível e auditável. É para **engenheiros profissionais** e **hobbistas**
que fazem dupla com IA e querem resultado que passa na bancada e no campo.

Princípios centrais:

1. **Um Cérebro, Duas Mãos** — um agente crítico/arquiteto + um agente executor,
   com anti-colisão explícita. Veja [`governance/protocol-two-hands.md`](governance/protocol-two-hands.md).
2. **Ciclo fail-closed por rodada** — Observar → Analisar → Decidir/Alinhar →
   1 ação mínima aplicável. Veja [`governance/fail-closed-audit-cycle.md`](governance/fail-closed-audit-cycle.md).
3. **Filtro de ROI** — nenhuma dependência nova sem provar ganho objetivo.
   Veja [`governance/roi-filter.md`](governance/roi-filter.md).
4. **Guardrail de PI** — separação limpa entre o que é público e o que é privado.
   Veja [`governance/ip-guardrail.md`](governance/ip-guardrail.md).
5. **Hardware as code** — base determinística gerada por script, gates de
   fabricação, sem autorroteamento cego. Veja [`hardware/README.md`](hardware/README.md).
6. **Firmware fail-safe** — watchdog físico, boot seguro, bancada SIL/HIL.
   Veja [`firmware/README.md`](firmware/README.md).
7. **Software anti-freeze** — contrato UI↔Hardware e diagnóstico dinâmico.
   Veja [`software/README.md`](software/README.md).

---

## EN — Summary

OpenForgeAi is an open, universal set of governance rules, review cycles and
"as-code" engineering flows for working with AI agents while keeping engineering
rigor: **fail-closed** (never claim "done" without evidence), reproducible and
auditable. Built for **professional engineers** and **hobbyists** who pair with
AI and want results that pass the bench and the field.

Core principles:

1. **One Brain, Two Hands** — a critical/architect agent plus an executor agent,
   with explicit anti-collision. See [`governance/protocol-two-hands.md`](governance/protocol-two-hands.md).
2. **Fail-closed per-round cycle** — Observe → Analyze → Decide/Align →
   one minimum applicable action. See [`governance/fail-closed-audit-cycle.md`](governance/fail-closed-audit-cycle.md).
3. **ROI filter** — no new dependency without a proven objective gain.
   See [`governance/roi-filter.md`](governance/roi-filter.md).
4. **IP guardrail** — a clean public/private split. See [`governance/ip-guardrail.md`](governance/ip-guardrail.md).
5. **Hardware as code** — script-generated deterministic base, fabrication gates,
   no blind autorouting. See [`hardware/README.md`](hardware/README.md).
6. **Fail-safe firmware** — physical watchdog, secure boot, SIL/HIL bench.
   See [`firmware/README.md`](firmware/README.md).
7. **Anti-freeze software** — UI↔Hardware contract and dynamic diagnostics.
   See [`software/README.md`](software/README.md).

---

## Repository layout

```
OpenForgeAi/
├── README.md              # this file (PT-BR + EN)
├── LICENSE                # MIT
├── governance/            # agent protocol, audit cycle, ROI filter, IP guardrail
├── hardware/              # EDA-as-code + deterministic base + fab gates + 3D/case
│   └── integrations/      # how to drive external tools (e.g. Kelvin MCP router)
├── firmware/              # embedded C standard, watchdog, fail-safe, SIL/HIL
├── software/              # UI↔HW contract, anti-freeze pattern, diagnostics
└── templates/             # generic AGENTS.md / CLAUDE.md / tasks.json + example
```

## Who should use this

- Engineers who let an AI agent touch an EDA project, a firmware tree or a UI and
  want guardrails so the agent cannot silently ship a broken board or a frozen UI.
- Hobbyists who want a professional review discipline without a full team.
- Teams running **multiple agents** who need anti-collision and clear handoffs.

## Non-goals

- Not a replacement for your EDA tool, compiler, or simulator.
- Not an autorouter and not a "click to finish" button.
- Not tied to any vendor, board, or industry.

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, adapt it. No attribution of any
private project is required or permitted (OpenForgeAi carries none).
