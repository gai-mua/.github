# GAI-MUA

<p align="center"><img src="https://grothendiecklab.com/gai-mua/static/img/brand/org-banner.png" alt="GAI-MUA: The Grothendieckian Machine"></p>

<p align="center">
<a href="https://doi.org/10.5281/zenodo.24745089"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745089.svg" alt="Engine DOI"></a>
<a href="https://doi.org/10.5281/zenodo.24745109"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745109.svg" alt="Specification DOI"></a>
<a href="https://doi.org/10.5281/zenodo.24745118"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745118.svg" alt="Paper DOI"></a>
<a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID"></a>
<img src="https://img.shields.io/badge/version-1.0.0-536372" alt="Version 1.0.0">
<a href="https://grothendiecklab.com/gai-mua/"><img src="https://img.shields.io/badge/website-demo-informational" alt="Website"></a>
<a href="https://github.com/gai-mua/.github/blob/main/README.zh-CN.md"><img src="https://img.shields.io/badge/lang-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-red" alt="简体中文"></a>
</p>

<p align="center"><b>The engineering of the Grothendieckian Machine.</b><br>
A research organisation for machine mathematics, and the architecture under which its results are produced.</p>

## What GAI-MUA is

**GAI-MUA — the Grothendieckian AI Mathematical Universe Architecture — is the architecture of the
Grothendieckian Machine**, the central construction of the Grothendieckian Programme. The Machine is a machine for
mathematical structure discovery and creative reasoning; GAI-MUA is the architecture that makes it buildable, and
that fixes what it must do before any line of it is written. The name is an abbreviation of the architecture's own
title, and this organisation exists to carry it out: to build the system, to hold it to its specification, and to
publish what it finds.

## The architecture of the Machine

The architecture rests on four commitments, and each one is a constraint on what the system may do.

- **Typed mathematical worlds.** Statements, hypotheses, resources and permitted operations are typed objects; a
  world is versioned and checkable, and a missing construction is a typed record, not a guess.
- **A topos-native kernel.** The reasoning substrate is a tower of nine layers, L0 to L8: a context site, a cellular
  sheaf with attention as transport along its restrictions, nucleus activation and a descent solver, an obstruction
  head, an internal logic head, and holonomy with change of base. Descent is the engine of attention and of proof: a
  context is a site, the evidence a sheaf on it, and a conclusion a global section that exists only where the local
  data glue.
- **Experts admitted by coverage.** Proof experts are open sub-topoi of competence regions; a family is admitted only
  when its regions cover every goal, and coverage is checked, not scored.
- **Records a user or researcher can replay.** Every step is content-addressed, signed and replayable, and every
  conclusion is decided by the Lean 4 kernel. The models propose; the kernel proves. A meta-layer of three tiers,
  M1 to M3, turns the engine's own failures into typed obstructions and repair hypotheses, under a constitution in
  which no component judges what it produced.

## What this organisation does

This organisation carries out the **engineering realisation of the Machine**, and publishes the research the
architecture produces:

| | |
|---|---|
| **Engineering** | the engine: kernel, routed experts, records, evaluation, and reproduction scripts |
| **Contract** | the engineering specification: every requirement traced to the code and the tests that implement it |
| **Research** | the papers the engine has produced, each with its Lean records |

The engine is general by design. Its first campaign produced the Alien Hodge Motives papers; the same architecture is
built to carry further mathematical discovery, and to be used by others for their own.

## What is in this organisation

Four repositories, three kinds of object, one chain of evidence. The engine is the code that runs; the specification
is the contract it is held to; the papers report what it found and carry the Lean records that make each result
checkable. The organisation profile you are reading is the entry point to all of them.

## Installing and using the engine

The engine installs from source with `uv` and a Lean 4 toolchain through `elan`; `gaimua doctor` reports what the
machine can run and selects the execution mode. `gaimua prove` returns a kernel-accepted proof, the expert behind
every goal and the records of the run — or the precise obstruction where the search stopped. The MCP server exposes
the kernel to any language model: a model can test any idea against it, and cannot admit, sign or promote a result.
Reproduction of every number of the release is scripted in the engine repository.

## The programme

```
Grothendieckian Programme
└── The Grothendieckian Machine (S01)
    └── GAI-MUA: The Grothendieckian AI Mathematical Universe Architecture
        ├── the engineering specification, version 1.0.0
        ├── GAI-MUA Math 1.0 (Topos-MoE) — the engine
        └── papers
            ├── Alien Hodge Motives and Grothendieck's Standard Conjectures
            └── AHM II · AHM III · AHM IV · AHM V
```

## Repositories

| Repository | What it is | Licence |
|---|---|---|
| [gai-mua-math](https://github.com/gai-mua/gai-mua-math) | the engine: Python package, Lean 4 kernel, tests, reproduction scripts | Apache-2.0 |
| [gai-mua-spec](https://github.com/gai-mua/gai-mua-spec) | the engineering specification, version 1.0.0 (1,724 pages) | CC BY-NC 4.0 |
| [gai-mua-math-paper](https://github.com/gai-mua/gai-mua-math-paper) | the paper of the engine | CC BY 4.0 |
| [alien-hodge-motives](https://github.com/gai-mua/alien-hodge-motives) | Alien Hodge Motives and the Standard Conjectures | CC BY 4.0 |
| [alien-hodge-motives-ii](https://github.com/gai-mua/alien-hodge-motives-ii) | Alien Hodge Motives II: Unitarity, Temperedness and the Hodge-Type Standard Conjecture | CC BY 4.0 |
| [alien-hodge-motives-iii](https://github.com/gai-mua/alien-hodge-motives-iii) | Alien Hodge Motives III: Motivic Unification | CC BY 4.0 |
| [alien-hodge-motives-iv](https://github.com/gai-mua/alien-hodge-motives-iv) | Alien Hodge Motives IV: Spectral Transfer and the Hodge Standard Conjecture in Positive Characteristic | CC BY 4.0 |
| [alien-hodge-motives-v](https://github.com/gai-mua/alien-hodge-motives-v) | Alien Hodge Motives V: The Lefschetz Tide | CC BY 4.0 |

## The laboratory

GAI-MUA is the central project of **[Grothendieck Lab](https://grothendiecklab.com/)**, the research laboratory of
WiseMotif.ai: [the programme](https://grothendiecklab.com/programme/) ·
[the Machine](https://grothendiecklab.com/machine/) · [the method](https://grothendiecklab.com/method/) ·
[open problems](https://grothendiecklab.com/open/) · [the lab](https://grothendiecklab.com/lab/).

## Citation

Cite the object you use: the engine by its software DOI, the specification by its DOI, a result by the paper that
reports it. Each repository carries a `CITATION.cff`, and the website gives the same identifiers.

## Licence

The engine's code and Lean library are Apache-2.0; the specification is CC BY-NC 4.0 with its code listings under
Apache-2.0; the papers are CC BY 4.0. Each repository states its own licence in `LICENSE`.

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the work is carried out throughout with AI assistance, including the engine
itself. The architecture, the ideas and the theory originate with the author, who is responsible for the work. The
work is protected by copyright.
