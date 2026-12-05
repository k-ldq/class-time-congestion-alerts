# Class-Time Congestion Alerts (LeaveBy)

IS 498 Graduation Project I, Department of Information Systems, King Saud University. Track A, section 6868.

Team: Mohammad Alangari, Sulaiman Alanazi, Khalid Almoaither. Advisor: Dr. Almetwally Mostafa.

A KSU student who drives to campus saves one commute, the start time of their first class on each teaching day, and a parking-and-walking buffer. Before each class day the system compares the current travel time on that route with the usual travel time for the same departure time. If the delay means they must leave earlier, the app sends one alert with the new leave-by time and the reason. If no fresh traffic data is available, it says so and never reports the student as on track.

## Contents

| Path | What it is |
|---|---|
| `prototype/index.html` | Clickable IS 498 prototype. Open it in a browser. All traffic data is **simulated** and labelled as such. |
| `design/diagrams/` | First-draft sources for the diagrams: Mermaid (`.mmd`) and Graphviz (`usecase.dot`). Some figures in the report were redrawn later; add their final sources here. |

## Rebuilding the diagrams

```bash
npm install -g @mermaid-js/mermaid-cli
mmdc -i design/diagrams/activity.mmd -o activity.png -c design/diagrams/cfg.json -s 3 -b white
mmdc -i design/diagrams/sequence.mmd -o sequence.png -c design/diagrams/cfg_seq.json -s 3 -b white
dot -Tpng -Gdpi=200 design/diagrams/usecase.dot -o usecase.png   # needs actor.png beside it
```

## Status

- IS 498 (this semester): requirements, design, and the clickable prototype on simulated traffic.
- IS 499 (next semester): backend (FastAPI, PostgreSQL, scheduler), Flutter app, live traffic API, calibration of the alert rule, and running the test plan.

Each team member commits from their own GitHub account.
