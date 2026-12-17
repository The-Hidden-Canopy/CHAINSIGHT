# CHAINSIGHT

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [Français](README.fr.md)

### English overview

CHAINSIGHT is a simulation-first platform for industrial operations planning. It evaluates plans against explicit constraints and records outcomes for verification and replay. The public implementation does not control equipment.

### 简体中文

CHAINSIGHT 是一个以仿真为先的工业运营规划平台。它依据明确的约束评估方案，并记录结果以供核验和回放。公开实现不控制设备。

### 日本語

CHAINSIGHT は、シミュレーションを軸にした産業オペレーションの計画基盤です。明示した制約に照らして計画を評価し、検証や再生のために結果を記録します。公開実装は機器を制御しません。

### Français

CHAINSIGHT est une plateforme de planification des opérations industrielles centrée sur la simulation. Elle évalue les plans au regard de contraintes explicites et consigne les résultats pour les vérifier et les rejouer. L’implémentation publique ne commande pas les équipements.

CHAINSIGHT is The Hidden Canopy's standalone industrial operations world for
simulation, planning, governance, bounded execution, verification, and replay.

The product is built around one revisioned IndustrialWorld:

~~~text
observe
  -> validate and admit evidence
  -> update world and belief
  -> forecast
  -> generate bounded candidates
  -> simulate consequences
  -> filter hard constraints
  -> govern
  -> commit one bounded step
  -> execute through an adapter
  -> verify
  -> reconcile and replan
~~~

CHAINSIGHT is not an LLM controlling PLCs, a replacement for ERP/MES/WMS/TMS
systems, a safety controller, or a claim of physical autonomy. The v0.1
implementation is deterministic, simulation-first, read-only toward external
systems, and explicit about unknown, stale, contested, and predicted state.

## Build

The repository is dependency-free and targets C++23.

~~~powershell
cmake -S . -B build -G "Visual Studio 18 2026"
cmake --build build --config Debug
ctest --test-dir build -C Debug --output-on-failure
~~~

## Canonical scenario

After building:

~~~powershell
build\Debug\iag_scenario_runner.exe scenarios\bearing_failure_compound.yaml
~~~

The runner writes a replayable evidence, planning, governance, execution, and
world-transition artifact set under artifacts\bearing_failure_compound. It
also runs the scenario a second time and writes replay_verification.json only
when every deterministic artifact matches. Use --no-replay-check only when
debugging a single run.

## Engineering boundaries

- One authoritative revisioned world; no agent-owned mutable reality.
- Evidence is not truth and prediction is not execution.
- Plans are simulated on snapshots and execution commits one bounded step.
- Hard constraints are explicit and cannot be traded away by scoring.
- External writes are represented by idempotent simulated adapters in v0.1.
- Evidence admission rejects invalid quality, stale, replayed, contradictory,
  and hash-mismatched records before world mutation.
- World snapshots and simulated receipt stores can be reloaded after restart.
- Hardware, physical actuation, cloud collection, and production deployment
  remain later, explicitly gated work.

See the engineering requirements in docs/engineering/requirements.md and the
user-supplied end-to-end specification for the full roadmap.
