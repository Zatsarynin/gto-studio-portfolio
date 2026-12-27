# GTO Studio

**Desktop research workbench for postflop decision analysis, solver integration and model evaluation.**

Developed by [Dmytro Zatsatynin](https://github.com/Zatsarynin), independent AI developer. GTO Studio combines numerical solvers, visual analysis and experimental neural-network workflows in a Python/PyQt5 desktop application.

## Interface gallery

**Solve workspace (v2)** — configure positions, stacks, ranges, board and solver engine in one place.

![GTO Studio v2 main Solve workspace with two hand-range matrices](nn7s5sjh_01_setup.png)

**Compare: Strategy + EV** — side-by-side IP/OOP strategy matrices with numerical expected values in individual hand cells and aggregated equity, EV and equity-realization statistics.

![Comparison of IP and OOP hand matrices with EV values](GTO-Studio-Compare-Strategy-EV-2026-04-18.png)

| Strategy and hand-level values | Equity visualization |
|---|---|
| [![Postflop strategy matrix](auto_04_after_solve.png)](auto_04_after_solve.png) | [![Equity curves and summary table](auto_07_graphs.png)](auto_07_graphs.png) |

**Game-tree navigation** — inspect an example decision branch and associated action frequencies.

[![Navigating the example decision tree](auto_08_navigated.png)](auto_08_navigated.png)

*Actual archived GUI test captures from April–May 2026, showing different development versions. These images demonstrate the interface, not a certified strategy or benchmark. The experimental engine speed estimate displayed in the v2 capture has not been independently validated for this portfolio.*

## What I built

GTO Studio v2 exposes six dedicated workspaces:

| Workspace | Purpose |
|---|---|
| Solve | Configure boards, ranges, stacks and action sizes; invoke a Rust solver |
| Postflop | Inspect solver results, action frequencies, EV and game-tree branches |
| Dataset | Prepare and inspect training data and solver exports |
| Train | Manage the local training workflow |
| NN Training | Inspect neural-network training and evaluation |
| Analyze | Review decisions and compare supported outputs for study |

## Engineering architecture

- **Desktop:** Python, PyQt5, tabbed GUI, custom hand matrices and card/board widgets.
- **Solver integration:** Rust CLI and adapters connecting game configuration, ranges, solver output and result viewers.
- **Data contracts:** range conversion, preflop-to-postflop configuration mapping, binary result reading and unified presentation of strategy and value information.
- **Research tooling:** separate dataset, training and verification modules; explicit checks for data flow, solver output consistency and neural contracts.
- **Verification:** historical GUI and solver-integration test artifacts, including an archived test run with 1,208 PASS and 30 FAIL markers. This is not a claim that the current version passes all tests; a clean end-to-end rerun remains a release gate.

## Status and limitations

A substantial local application and integration code exist, with an implemented v2 interface. The full-stack runtime has not been freshly recertified for public distribution. Historical documentation describes multiple solver routes, including research-only depth-limited neural search; not every proposed mode or performance target has been validated. No claim is made of certified equilibrium play or generalization to arbitrary games.

The Rust integration uses the third-party [postflop-solver](https://github.com/b-inary/postflop-solver) by Wataru Inariba, licensed AGPL-3.0-or-later. My work is the independent product interface, integration, experimental extensions and verification; I do not claim authorship of the original solver core. Any future code distribution must respect its license and other dependencies.

## Collaboration

I welcome collaboration with Rust, numerical computing, GPU acceleration, PyQt, game-theory and reproducible machine-learning developers, especially on solver integration and evaluation, evidence-based performance improvements, and accessible **offline** educational tools.

[Open an issue](https://github.com/Zatsarynin/gto-studio-portfolio/issues) · [GitHub profile](https://github.com/Zatsarynin) · [Related research: Verifiable Learning AI](https://github.com/Zatsarynin/verifiable-learning-ai)

## Repository scope

This showcase contains original descriptive material and archived interface screenshots. Source code, solver binaries, third-party archives, trained models, raw range files, private hand histories, credentials, and raw datasets remain outside this public repository. No live-game assistance or automated wagering functionality is distributed here.
