<!--
  Ready-to-file improvement drafts for the upstream project:
  https://github.com/hridaya423/kelvin
  100% generic and reproducible on a fictional example board. No private data.
  These are suggestions offered to the maintainer; adapt freely before filing.
-->

# Upstream improvement drafts — Kelvin

Three generic, reproducible drafts to open as improvement Issues on
[`github.com/hridaya423/kelvin`](https://github.com/hridaya423/kelvin). Each is
self-contained and uses a **fictional example board** — no private or
project-specific data. Edit the version/OS details to match your environment before
filing.

---

## Issue 1 — Windows `CRLF` net-list parsing causes a silent no-op

**Summary.** When a net-name list (or any net argument read from a file) uses Windows
`CRLF` line endings, a trailing carriage return becomes part of the net name
(`"NET_A\r"`). The router matches no net of that name and returns success with zero
work done. The failure is **silent**: no error, no warning, exit code 0, and the
board is unchanged.

**Steps to reproduce.**
1. On Windows, create `nets.txt` with `CRLF` endings containing a few valid net
   names from an example board (e.g. `NET_A`, `NET_B`).
2. Drive the router net-by-net from that file.
3. Observe: every net reports routed = 0 / no match; the board is untouched.
4. Convert the file to `LF` (`dos2unix` / `sed -i 's/\r$//'`) and repeat → nets route
   normally.

**Expected.** Net-name inputs are trimmed of trailing whitespace/`CR` before matching,
**or** an unmatched net name emits a clear warning (and a non-zero/aggregated status)
instead of silently counting as done.

**Suggested fix.** `strip()` / trim `\r\n` on every net token at the parse boundary;
optionally log `WARN: net "<name>" not found` so a no-op is visible.

**Environment.** Kelvin `<version>`; Windows `<build>`; net list authored on Windows.

---

## Issue 2 — Length-matching support for differential pairs

**Summary.** When routing a differential pair, the two nets can be completed with
very different copper lengths, producing a large intra-pair skew. On a fictional
example the two halves of one pair came out at roughly `61 mm` and `133 mm`
(~`72 mm` skew), which fails a typical high-speed/field-bus skew budget (often
≤ `5–10 mm`). There is currently no option to constrain pair length/skew.

**Steps to reproduce.**
1. Mark two nets as a differential pair on an example board with the two endpoints at
   asymmetric distances from a shared channel.
2. Route the pair.
3. Measure per-net routed length → observe a large length mismatch.

**Expected / feature request.** An optional **length-matching** (skew-bounded) mode
for nets tagged as a differential pair: route both halves within a user-set skew
tolerance (e.g. `--pair-skew-max <mm>`), adding meander/serpentine on the shorter
half or refusing with a clear message if the budget is physically impossible.

**Why it matters.** Differential pairs (CAN, RS-485, USB, LVDS, Ethernet) rely on
matched length for signal integrity; an unmatched auto-routed pair must otherwise be
ripped up and redone by hand, which removes most of the router's value on exactly the
nets that are hardest to route.

**Environment.** Kelvin `<version>`.

---

## Issue 3 — Optional DRC severity alignment (`unconnected_items` vs geometry errors)

**Summary.** The router's DRC summary groups findings differently from
`kicad-cli 10 pcb drc --severity-error`. In the KiCad CLI, **unconnected items**
(incomplete routing) and **geometry violations** (clearance, shorts, etc.) are
reported as distinct categories, so a board can legitimately show
`geometry errors = 0` while still having N unconnected nets. A consumer that reads a
single blended count can misjudge board state (e.g. read "0" and conclude "done").

**Steps to reproduce.**
1. Route an example board to the point where all geometry is clean but a few nets
   remain unconnected.
2. Compare the router's DRC summary against
   `kicad-cli pcb drc --severity-error --format json`.
3. Observe the categorization/severity differences.

**Expected / feature request.** An optional output mode that mirrors the KiCad CLI
severity model: report `unconnected_items` as a **separate** count from geometry
errors, ideally with a JSON shape close to `kicad-cli`'s, so tooling can gate on
`geometry_errors == 0 AND unconnected == 0` without reconciling two schemes.

**Why it matters.** Automated fail-closed pipelines need an unambiguous,
CLI-aligned signal to decide "route more", "switch to manual close-out", or "pass".

**Environment.** Kelvin `<version>`; KiCad `10.x` `kicad-cli`.

---

*These drafts are offered in good faith to help improve an open-source tool. They
contain no proprietary information and are reproducible on a generic example board.*
