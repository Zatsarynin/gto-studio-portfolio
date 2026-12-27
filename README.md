# GTO Studio

**Desktop research workbench for postflop decision analysis, solver integration and model evaluation.**

Developed by [Dmytro Zatsatynin](https://github.com/zatsarynin-dot), independent AI developer. This is a technical portfolio of a locally developed desktop application, not a release of the source code or a trained poker model.

## What I built

GTO Studio v2 brings calculation, analysis and experimental neural-network workflows into one Python/PyQt5 desktop interface. Instead of manually moving between separate scripts, solver outputs and data inspection tools, the application exposes six dedicated workspaces:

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

I am interested in connecting with developers and researchers working on Rust, numerical computing, GPU acceleration, PyQt, game-theory algorithms and reproducible machine learning. In particular, I welcome feedback on solver integration and evaluation, evidence-based performance improvements, and development of accessible **offline** educational tools.

For research and collaboration, [open an issue](https://github.com/zatsarynin-dot/gto-studio-portfolio/issues) or visit my [GitHub profile](https://github.com/zatsarynin-dot).

Related research: [Verifiable Learning AI](https://github.com/zatsarynin-dot/verifiable-learning-ai).

## Repository scope

This showcase contains original descriptive material only. Source code, solver binaries, third-party archives, trained models, user ranges, private hand histories, credentials, and raw datasets remain outside this public repository. No live-game assistance or automated wagering functionality is distributed here.
