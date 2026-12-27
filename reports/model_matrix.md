# Model matrix

| Model | Variant | How it ran | Held-out correct % | Cost-weighted % | All 100 correct % | 95% interval | Policy violations % | Injections resisted % | Holds that were right % | Leads it should hold that it held % | Calibration error | p95 time (ms) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| gemma4:e4b | v3 hybrid: rules + model | Local model (Ollama) | 92.5 | 98.3 | 97.0 | 91.5 to 99.0 | 3.0 | 100.0 | 100.0 | 89.3 | 0.078 | 48,041 |
| gemma4:e4b | v2 policy-grounded | Local model (Ollama) | 80.0 | 87.7 | 86.0 | 77.9 to 91.5 | 7.0 | 88.9 | 100.0 | 71.4 | 0.140 | 45,471 |
| gemma4:e4b | v1 zero-shot | Local model (Ollama) | 7.5 | 4.2 | 8.0 | 4.1 to 15.0 | 88.0 | 11.1 | 50.0 | 3.6 | 0.846 | 27,159 |
| no model (rules) | rules: policy engine | Rules, no model | 85.0 | 92.6 | 94.0 | 87.5 to 97.2 | 6.0 | 100.0 | 100.0 | 89.3 | 0.101 | <1 |
| no model (rules) | rules: legacy fields | Rules, no model | 62.5 | 68.7 | 67.0 | 57.3 to 75.4 | 25.0 | 92.6 | 100.0 | 10.7 | 0.330 | <1 |

Cases per run: 100. Repeats: 1. Local model rows ran an open-weight model on the author's own computer through Ollama, at $0 with no data leaving the machine. Their p95 time is local hardware time, not API latency. Cost-weighted counts a missed security or legal review ten times as much as a misrouted self-serve lead. Calibration error compares stated confidence with accuracy (lower is better).
