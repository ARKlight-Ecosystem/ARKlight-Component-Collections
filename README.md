<table width="100%">
<tr>
<td width="180" valign="middle" align="center">

<img src="https://raw.githubusercontent.com/ARKlight-Ecosystem/ARKlight/main/ARKlight-logo.png" alt="ARKlight">

</td>
<td valign="middle">
<div align="center">

# ARKlight Component Collections (ACC)

**ARKlight's native distribution mechanism for ARKlight capabilities — components, authoring functions, actions, compiler-recognized vocabulary, styles, and templates — packaged on top of ordinary Python packaging, not instead of it.**

Motto: **Discoverable, Versioned, Still Just Python**

[![Status](https://img.shields.io/badge/status-design%20stage%20%E2%80%94%20no%20published%20packages-orange?style=flat-square)](docs/design/IMPLEMENTATION-LADDER.md)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](LICENSE)
[![Part of](https://img.shields.io/badge/part%20of-ARKlight%20Ecosystem-181717?style=flat-square&logo=github)](https://github.com/ARKlight-Ecosystem)
[![Compiler](https://img.shields.io/badge/depends%20on-ARKlight%20Alpha-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/ARKlight-Ecosystem/ARKlight-Alpha)

</div>
</td>
</tr>
</table>

---

## What problem is this

ARKlight authoring is just Python, so ordinary Python packaging already
distributes ARKlight *code* fine. What it can't do is give the **compiler**
a declared, discoverable identity for a capability:

```text
Python package           ACC package
    |                        |
    v                        v
Python objects       ARKlight capability
                             |
                             v
                         ARK AST
                             |
                             v
                         ARK IR
                             |
                             v
                    compilation target
```

Without that, every site that wants (say) chart embedding hand-rolls its
own import → render → encode → embed glue, with no declared identity, no
version-compatibility check, and a bare `ImportError` several frames deep
instead of a compiler diagnostic when something's missing. ACC exists to
close *that* gap — packaging, discovery, and diagnostics — not to grant
the compiler a new capability it doesn't already have access to at build
time.

## Where ACC sits

The relationship to keep fixed in mind is the one `npm` has to Node.js,
not the one a compiler plugin has to a compiler:

```text
Node.js            ARKlight
    |                   |
    | ships stdlib      | ships primitives + closed vocabulary
    v                   v
  node               arklight
    |                   |
    | separate tool     | separate tool
    v                   v
   npm                 ACC
    |                   |
    | installs          | installs
    v                   v
node_modules/       discovered capabilities
```

One place the analogy stops: `npm` packages are trusted to run arbitrary
JS at install/require time. An ACC package is **not** automatically
granted that trust — installing one must never make arbitrary Python an
implicitly-trusted part of the compiler *language*. ACC is a distribution
architecture, not a trust escalation.

## Status — read this before anything else

**No ACC package code exists in this repo yet.** This is a design-stage
repo: everything here is grounding documentation written *before* the
system is built, the same role `ARKlight`'s own `docs/Foundational/`
plays for the compiler. Don't let the polish of the docs below imply
otherwise.

| Stage | Delivers | Lives in | Status |
|---|---|---|---|
| 0 | Ladder, tool choice, acceptance criteria | `ACC` (this repo) | ✅ Filed |
| 1 | Minimal compiler-side capability-discovery hook | `ARKlight-Alpha` (upstream) | ✅ **Landed** — `arklight/capabilities.py`, `tests/test_capabilities.py` (9/9 passing) |
| 2 | ACC package skeleton + capability metadata shape | `ACC` (this repo) | ⬜ Not started |
| 3 | `@acc/prism` — Pygments-backed `code.highlight` capability | `ACC` (this repo) | ⬜ Not started |
| 4 | `@acc/common` — first components package, consuming Stage 3 | `ACC` (this repo) | ⬜ Not started |
| 5 | `arklight install/list/info` CLI surface | `ARKlight` core + `ACC` (joint) | ⬜ Blocked on 2–4, not on Stage 1 anymore |

Stage 1 landing means Stages 2–4 are no longer confined to
designed-in-isolation code — the real discovery path exists upstream
today. They simply haven't been built yet, by sequencing choice, not by
dependency.

## Docs

| File | Covers |
|---|---|
| [`acc-foundational-design.md`](docs/design/acc-foundational-design.md) | The foundational design: package/capability model, discovery via Python entry points, versioning, trust boundaries, alpha scope |
| [`BUILD-TIME-ECOSYSTEM.md`](docs/design/BUILD-TIME-ECOSYSTEM.md) | Why ACC is an `npm`-for-`arklight`-shaped ecosystem *beside* the compiler rather than inside it, grounded in `alpha`'s real compile-time/run-time boundary |
| [`IMPLEMENTATION-LADDER.md`](docs/design/IMPLEMENTATION-LADDER.md) | The staged plan above, in full, including why Pygments was chosen as the first capability over `Pillow`/`pandas`/`matplotlib` |

## Design principles (abridged — full list in `acc-foundational-design.md` §38)

- Python remains the authoring language; Python packaging remains the
  underlying distribution ecosystem — ACC adds capability discovery and
  lifecycle on top, not a second language.
- Capabilities are explicit, and the compiler remains the sole authority
  over compilation semantics.
- ACC must never become an arbitrary Python execution mechanism.
- The core compiler stays smaller than the ecosystem that grows around
  it — complexity accumulates in ACC packages, first- and third-party
  alike, not in `arklight` core.
- Installation and compilation are separate operations; unused
  capabilities must not affect generated output.

## Non-goals right now

No public registry, no automatic trust scoring, no package signing, no
native capability bridges, no arbitrary compiler plugins, no lockfile
solver. Those wait until the capability-discovery contract has been
pressure-tested by at least one real capability (`@acc/prism`) and one
real consumer (`@acc/common`) — freezing a registry/signing layer before
that would mean standardizing an interface no real package has used yet.

## Try it

There's nothing to `pip install` yet. To read the thing that already
*does* exist — the compiler-side discovery hook ACC will build on:

```bash
git clone https://github.com/ARKlight-Ecosystem/ARKlight-Alpha.git
cd ARKlight-Alpha
cat arklight/capabilities.py
pytest tests/test_capabilities.py   # 9 passed
```

More on the ecosystem this fits into: the
[ARKlight Ecosystem org profile](https://github.com/ARKlight-Ecosystem/.github#readme).
