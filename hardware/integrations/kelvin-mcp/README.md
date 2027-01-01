<!--
  OpenForgeAi — external integration note: Kelvin MCP (PCB autorouting assistant).
  Kelvin is a SEPARATE, third-party GPL-3.0 tool used only as an external MCP server.
  No Kelvin code or binary is copied or redistributed here. No private project data.
-->

# Integration — Kelvin MCP (assisted PCB routing)

**External tool. Not bundled. GPL-3.0.** This folder documents *how to drive* the
third-party [Kelvin](https://github.com/hridaya423/kelvin) autorouter as an
**external MCP server** inside the OpenForgeAi "hardware as code" flow. It contains
**no Kelvin code and no binary** — you install Kelvin yourself, separately.

---

## PT-BR — Resumo

Kelvin é um roteador de PCB de terceiros, exposto por um servidor **MCP**, útil como
**etapa assistida** entre a base determinística e o fechamento manual. Aqui só se
documenta *como dirigi-lo com disciplina fail-closed* — nada do seu código entra
neste repositório.

> ⚠️ **Licença GPL-3.0 — uso externo apenas.** Não copie, não embuta e não
> redistribua código ou binário do Kelvin dentro de um projeto de licença diferente
> (este framework é MIT). Trate-o como uma ferramenta de linha de comando que o
> usuário instala por conta própria.
>
> ⚠️ **Estágio beta.** Trabalhe **sempre em uma cópia sandbox** da placa, nunca sobre
> o arquivo oficial. Promova ao oficial só depois que a auditoria final passar sem
> regressão.

## EN — Summary

Kelvin is a third-party PCB router exposed over an **MCP** server, useful as an
**assisted step** between the deterministic base and the manual close-out. This note
only documents *how to drive it with fail-closed discipline* — none of its code lives
in this repository.

> ⚠️ **GPL-3.0 license — external use only.** Do not copy, embed or redistribute
> Kelvin's code or binary inside a project under a different license (this framework
> is MIT). Treat it as a command-line tool the user installs on their own.
>
> ⚠️ **Beta stage.** Always work on a **sandbox copy** of the board, never on the
> official file. Promote to the official only after the final audit passes with no
> regression.

---

## The Hybrid Fail-Closed flow / Fluxo Híbrido Fail-Closed

The autorouter is one *reviewed* stage in a four-step pipeline — never the authority.

```
1. Deterministic base (code)      2. Assisted routing (Kelvin MCP)
   netlist-as-code + placement/       route by GROUPS (power, then buses,
   outline/keepout/plane script  ->   then signal classes). Closes ~85–95%
   => reproducible base board          of the board on a typical design.
              |                                      |
              v                                      v
4. Mandatory final audit          3. Manual "last mile" (interactive EDA)
   kicad-cli 10 DRC --severity-       dense/congested nets and DIFFERENTIAL
   error + the fabrication gates  <-  PAIRS finished by hand in KiCad 10.
   (see ../README.md). Any          (An autorouter's length-unmatched pair
   un-evaluable gate = NOT passing)   or squeezed channel is fixed here.)
```

**Why hybrid.** An autorouter reliably clears the bulk of a board but stalls on
(a) physically congested channels around dense analog/mixed-signal front-ends and
(b) length-matched differential pairs. Those last percent are faster and safer to
finish by hand, then re-audit. Promoting raw autorouter output is a fail-open move;
this flow keeps it fail-closed.

---

## Practical pitfalls found on the bench / Armadilhas reais

These are reproducible on any board; the numbers below are from a **fictional
4-layer mixed-signal example** and are illustrative only.

### 1. Net-list files: normalize `LF` vs `CRLF` on Windows

A net-name list edited or generated on Windows often carries `CRLF` line endings.
Passed net-by-net to the router, a trailing `\r` makes each name `"NET\r"`, which
matches nothing: the call returns empty and routes **zero** nets — a **silent
no-op**, not an error.

- **Fix:** strip CR before use — `sed -i 's/\r$//' nets.txt` — and, in a shell loop,
  also guard each value, e.g. `net="${net%$'\r'}"`.
- **Also:** in a `while read ... done < nets.txt` loop, redirect the tool's stdin
  from `/dev/null` so it does not consume the loop's input stream and stop early.

### 2. Route by GROUPS, not one blind mass autoroute

Drive the router in ordered passes — power/planes first, then each bus, then signal
classes — with a bounded time budget per net and retry. Group routing gives
reviewable, reproducible progress; a single "route everything" pass is slow, hard to
review, and easy to mistake for success. A dry-run over a whole dense board can also
hang: count connectivity with `kicad-cli` instead of a whole-board dry run.

### 3. DRC severity: `unconnected_items` vs geometry errors

The router's own DRC summary and `kicad-cli 10 pcb drc --severity-error` can classify
findings differently. In particular, **unconnected items** (incomplete routing) are a
*different* class from **geometry violations** (clearance, shorts). A board can read
`DRC errors = 0` while still having N unconnected nets. Treat them as two separate
numbers and make **both** zero a gate: geometry-errors = 0 **and** unconnected = 0.
On the fictional example, independent passes floored at a residual handful of
unconnected nets with geometry-errors already at 0 — the signal to switch to the
manual last mile, not to declare done.

---

## Minimal driver checklist / Checklist mínimo

- [ ] Work on a sandbox copy of the board file.
- [ ] Net lists normalized to `LF`; loop stdin redirected from `/dev/null`.
- [ ] Route by groups (planes → buses → signal classes), bounded time + retry.
- [ ] Finish dense nets and differential pairs by hand in the interactive EDA.
- [ ] Final audit: `kicad-cli 10 pcb drc --severity-error` (geometry-errors = 0
      **and** unconnected = 0) + the full fabrication gates in [`../README.md`](../README.md).
- [ ] Promote to the official board only with no regression.

See upstream improvement drafts in
[`UPSTREAM_ISSUES_TEMPLATE.md`](UPSTREAM_ISSUES_TEMPLATE.md).
