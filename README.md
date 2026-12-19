<!--
Copyright (c) 2026 JG Systems Consulting Ltd. - MPL-2.0 License (see LICENSE).
SPDX-License-Identifier: MPL-2.0
-->

<h1 align="center">jgs-aviation-knowledge-packs</h1>

<p align="center">
  <img src="https://img.shields.io/badge/license-MPL--2.0%20(tooling)-blue" alt="License: MPL-2.0 (tooling)">
  <img src="https://img.shields.io/badge/version-0.3.0-green" alt="Version 0.3.0">
</p>

<p align="center">
  <strong>An installable catalogue of knowledge-pack skills for coding agents that
  build aviation software and hardware approvals. The faa-8110-49 pack distills 4
  FAA sources into reference notes covering the FAA software approval review
  process (Order 8110.49A, AC 00-69), DO-178C/DO-254 development assurance practice, and
  conformity inspection; the /aviation orchestrator routes free-text sector
  questions to the right pack. This catalogue provides engineering knowledge,
  not legal or regulatory advice; it signposts, but does not reproduce, the
  paywalled RTCA/EUROCAE/SAE standards; the easa-rules pack distills AMC 20-115D
  and AMC 20-152A (ED Decision 2017/020/R and ED Decision 2020/010/R, consolidated
  in AMC-20 Amendment 23) into reference notes on EASA airborne software and
  airborne electronic hardware means of compliance.</strong>
</p>

**Copyright (c) 2026 JG Systems Consulting Ltd. - MPL-2.0 License (tooling); pack content under each source's own licence (see [NOTICE](NOTICE)).**

---

## What it is

This repo is an installable catalogue of knowledge-pack skills for coding agents
that build avionics software and hardware seeking FAA approval and, in
easa-rules, EASA means of compliance for the same two topics. Each pack
distills vetted public sources into reference notes an agent can load on demand,
and a single orchestrator routes free-text sector questions to the right pack.
Pack structure follows [docs/PACK-SPEC.md](docs/PACK-SPEC.md); usage guidance
for agents is in [docs/skill-usage.md](docs/skill-usage.md).

## Install

Preview what would be installed and where, then install:

```bash
python install.py --dry-run
python install.py
```

`install.py` targets Claude by default. Use `--agent <name>` for another supported
agent or `--agent all`, and `--list-agents` to see every target. Transform-style
agents get the SKILL.md index inlined into a single file (see the note in
`install.py --help`).

## Use

- `/aviation <question>`: the orchestrator. Ask in free text; it routes to the
  right pack.
- `/faa-8110-49`: the FAA review-process pack, loaded directly when you already
  know you need it.
- `/avionics-signpost`: routes to the standards signpost pack (RTCA DO-178C /
  DO-254 and related standards, named by designation with links to the
  publishers' pages, not reproduced).
- Packs are plain Markdown skills: open any `packs/<slug>/SKILL.md` to read the
  reference notes without installing anything.

## Gates

Run all three from the repo root:

```bash
python tooling/validate_pack.py --all   # every pack matches docs/PACK-SPEC.md
python tooling/check_release.py         # release readiness: files, versions, leaks, links, index, headers
python tooling/test_ci_gate.py          # proves CI (.github/workflows/validate.yml) checks the same things
```

CI green is not release-ready: `check_release.py` is the pre-tag gate. It prints a
`RELEASE CHECK: PASS (v<version> @ <sha>)` receipt; run it before tagging and confirm
the sha matches the commit you tag. The repo is release-ready only when all three
gates exit 0.

## Licence

Two separable layers:

- **Tooling and scaffolding:** [MPL-2.0](LICENSE) (JG Systems Consulting Ltd.).
- **Pack content:** each pack carries its source's own licence, declared in
  `packs/<slug>/LICENSE` and `packs/<slug>/PACK.yaml`, independent of the repo's MPL-2.0
  licence. Attributions live in [NOTICE](NOTICE); the model is set out in
  [docs/LICENSING.md](docs/LICENSING.md).
