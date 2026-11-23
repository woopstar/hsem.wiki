# HSEM Documentation

## Quick Reference

- [Home](Home) — User-facing overview: features, FAQ, working modes, excess export, consumption sensors
- [Battery Charging Economics](battery-charging-economics) — How to calculate the minimum charging price for your battery
- [Architecture Overview](architecture-overview) — System context, layered architecture, module map, planning pipeline
- [Planner Specification](planner-spec) — **Normative** — all planner invariants, rules, and constraints
- [Planner Technical Guide](planner-guide) — How the planner works with worked examples
- [Cost Function Math](cost-function-math) — Complete mathematical formulation of the 8-term cost function
- [Energy Accounting](energy-accounting) — Physical energy flow model, SoC simulation, efficiency math
- [Candidate Generation](candidate-generation) — How candidates are generated, assumptions, partial-SoC
- [MILP Optimization](milp-optimization) — Full LP formulation, variable layout, constraints, and solver pipeline
- [Consumption Prediction](consumption-prediction) — Weighted-average model, IQR outlier detection, spike suppression
- [Safety Modes](safety-modes) — Degraded mode, read-only gate, write-verify applier, runtime resolver
- [Price Attributes](price-attributes) — Which price attributes hold published prices and which hold predictions, per integration
- [Price Scaling](price-scaling) — EDS price cadence auto-detection and raw pass-through
- [Services Reference](services-reference) — All 5 HSEM services with examples
- [Sensors Reference](sensors-reference) — Complete entity reference: all sensor, select, switch, number, and time entities
- [Dashboard Setup](dashboard-setup) — Step-by-step ApexCharts dashboard with full YAML, layout reference, and troubleshooting
- [Config Flow Reference](config-flow-reference) — Every config/options flow step and field
- [EV Charge Plan Setup](ev-charge-plan-setup) — EV planned load configuration guide
- [EV Surplus Charging Automation](ev-surplus-charging-automation) — Wire your physical EV charger (go-e, Easee, Zaptec) to follow HSEM surplus recommendations
- [EV Optimal Charging Template](ev-optimal-charging-template) — Legacy Home Assistant template sensor for cost-optimal EV charging
- [Forecast Accuracy Tracking](forecast-accuracy-tracking) — Forecast vs actual tracking system
- [Huawei Entities](huawei_entities) — Canonical HA entity ID reference
- [Troubleshooting Guide](troubleshooting-guide) — Diagnose and fix common problems: missing data, wrong prices, write failures, battery behaviour
- [Quality Checks](quality-checks) — Static quality tools and CI configuration
- [Planner Backtest Harness](backtest-harness) — Replay recorded production cycles offline and check them against the planner spec
- [Backtest Runbook](backtest-runbook) — Collect a live corpus and actuals, then replay them — the commands to redo a backtest

## Architecture Decision Records

- [ADR Index](architecture-decision-records)
- [adr-001-planner-extraction](adr-001-planner-extraction)
- [adr-002-slot-model](adr-002-slot-model)
- [adr-003-cost-scoring](adr-003-cost-scoring)
- [adr-004-inverter-safety](adr-004-inverter-safety)
- [adr-005-forecast-confidence](adr-005-forecast-confidence)
- [adr-006-solar-correction](adr-006-solar-correction)

