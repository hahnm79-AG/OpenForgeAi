# IP Guardrail — Public vs Private

OpenForgeAi assumes you have **public** repositories (shared tools, frameworks,
examples) and **private** repositories (your real product: schematics, pinouts,
net topology, operating specs, part choices, customer data). The guardrail keeps
them from leaking into each other.

## The rule

> Nothing proprietary from a private repository may appear in a public one — not
> code, not a pinout, not a net name, not an image, not a comment, not commit
> history, not a project/company/customer name.

A public repo carries only general engineering practice, vendor-neutral patterns,
and fictional didactic examples.

## Why AI agents need this stated explicitly

An agent reading your private workspace to "learn the style" can easily echo a real
pinout, a customer name, or a board topology into a public README or example. The
guardrail turns that from an accident into a blocked action.

### Operating rules for agents
- Treat private identifiers (project names, customer names, part numbers tied to a
  product, net names, pin maps) as **secrets**. Never copy them into public output.
- Never send private identifiers to an external service (search, API, telemetry)
  without explicit per-item permission.
- A new public repo is created **empty and fresh** (`git init`). Never convert or
  re-point a private repo into a public one — history leaks.

## Pre-publish scan (mandatory, fail-closed)

Before the first push of a public repo, run a case-insensitive search for every
private term and prove **zero** occurrences. Keep the term list in your private
workspace (never in the public repo). Example shape of the check:

```bash
# PRIVATE_TERMS lives outside the public repo.
rg -i -f PRIVATE_TERMS.txt  path/to/public-repo  && echo "LEAK — do not push" \
                                                  || echo "clean — 0 occurrences"
```

If the scan finds anything, publishing is blocked until it is removed and the scan
is clean. A clean scan is a precondition for `git` remote creation, not an
afterthought.

## License hygiene (adjacent concern)

Keep copyleft and permissive worlds separate too. A strong-copyleft tool (e.g.
GPL/AGPL) may be **used** as an external, standalone tool, but its code must never
be embedded into a permissive (MIT/Apache/BSD) public repo. When in doubt, sandbox
the tool in a disposable folder and treat its output as data, not as code to vendor.
