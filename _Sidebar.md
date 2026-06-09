# HSEM Documentation

## Quick Reference

- [Home](Home) — User-facing overview: features, FAQ, working modes, battery schedules, excess export, consumption sensors
- [Battery Depreciation Guide](battery-depreciation) — How to calculate the minimum charging price for a battery schedule
- [Architecture Overview](architecture-overview) — System context, layered architecture, module map, planning pipeline
- [Planner Specification](planner-spec) — **Normative** — all planner invariants, rules, and constraints
- [Planner Technical Guide](planner-guide) — How the planner works with worked examples
- [Cost Function Math](cost-function-math) — Complete mathematical formulation of the 8-term cost function
- [Energy Accounting](energy-accounting) — Physical energy flow model, SoC simulation, efficiency math
- [Candidate Generation](candidate-generation) — How candidates are generated, assumptions, partial-SoC, MILP
- [Consumption Prediction](consumption-prediction) — Weighted-average model, IQR outlier detection, spike suppression
- [Safety Modes](safety-modes) — Degraded mode, read-only gate, write-verify applier, runtime resolver
- [Price Interval Semantics](price-interval-semantics) — EDS price scaling, eds_share conversion factor
- [Services Reference](services-reference) — All 4 HSEM services with examples
- [Sensors Reference](sensors-reference) — Complete entity reference: all sensor, select, switch, number, and time entities
- [Dashboard Setup](dashboard-setup) — Step-by-step ApexCharts dashboard with full YAML, layout reference, and troubleshooting
- [Config Flow Reference](config-flow-reference) — Every config/options flow step and field
- [EV Charge Plan Setup](ev-charge-plan-setup) — EV planned load configuration guide
- [EV Charging Plan Template](ev-charging-plan-template) — Legacy Home Assistant template sensor for cost-optimal EV charging
- [Forecast Accuracy Tracking](forecast-accuracy-tracking) — Forecast vs actual tracking system
- [Huawei Entities](huawei_entities) — Canonical HA entity ID reference
- [Troubleshooting Guide](troubleshooting-guide) — Diagnose and fix common problems: missing data, wrong prices, write failures, battery behaviour
- [Quality Checks](quality-checks) — Static quality tools and CI configuration

## Architecture Decision Records

- [ADR Index](adr/README)
- [ADR-001-planner-extraction](adr/ADR-001-planner-extraction)
- [ADR-002-slot-model](adr/ADR-002-slot-model)
- [ADR-003-cost-scoring](adr/ADR-003-cost-scoring)
- [ADR-004-inverter-safety](adr/ADR-004-inverter-safety)
- [ADR-005-forecast-confidence](adr/ADR-005-forecast-confidence)

