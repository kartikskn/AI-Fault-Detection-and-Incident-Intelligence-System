# AI Incident Intelligence Platform

When something breaks in a large software system, it rarely shows up as one clear error. Dozens of services start behaving oddly at once, and engineers get flooded with thousands of alerts before they can work out what actually went wrong.

This project is my attempt at that problem. It watches a simulated network of 12 connected services, spots unusual behaviour, groups related alerts into a small number of incidents, and suggests which service most likely caused each one. It then explains its reasoning in plain English.

Built in Python, May to July 2026.

## Demo

<img width="1600" height="900" alt="Dashboard screenshot" src="https://github.com/user-attachments/assets/7a22a7fe-058a-46f2-83b8-304238457daa" />

The dashboard after a full evaluation run. The list on the left shows the incidents found. For the selected incident you can see its timeline, the three most likely root causes, the evidence behind them, and a written explanation. No language model was connected when this screenshot was taken, so the explanation shown is the built-in fallback, and the dashboard labels it that way.

## How it works

```
fault → telemetry → anomaly detection → incident grouping
      → root-cause ranking → evidence → explanation
```

1. **Simulate a system and break it.** The project generates realistic monitoring data (response times, memory use and so on) for 12 services that depend on each other. It then injects one of 6 kinds of fault, such as a memory leak, a latency spike or a bad configuration change.
2. **Spot unusual behaviour.** Four detectors look for anomalies, from a simple fixed threshold up to a machine-learning model (IsolationForest). Comparing them shows how much the more advanced methods actually add.
3. **Group the alerts.** Anomalies that happen close together in time, on services that are connected, are grouped into a single incident. This is what turns thousands of alerts into a few hundred incidents.
4. **Rank the likely cause.** For each incident, the system scores every affected service using how the services depend on each other and how each one behaved, then ranks the most likely culprit first.
5. **Explain it.** The facts gathered for an incident are passed to a language model, which writes a short explanation. The model never makes any decisions. It only describes evidence the system has already found, and its answer is thrown away if it says anything that evidence doesn't support.

## Results

Every number below comes from 5 separate validation runs, each with a different random seed, and can be reproduced with the commands in the repo.

| What was measured | Result |
|---|---|
| Faults detected (best detectors, all 6 fault types) | 100% |
| Faults detected (simple threshold detector) | 67%, missing configuration and latency faults entirely |
| Alert reduction | 14,947 anomaly signals grouped into 538 incidents, about 27.8× fewer |
| Root cause ranked first, when incidents are grouped correctly | 93% |
| Root cause in the top 3, when incidents are grouped correctly | 100% |
| Root cause ranked first, full pipeline end to end | 27% |

## What I learned from the results

The ranking method works well when it is given the right group of alerts. It puts the true cause first 93% of the time and in the top three every time. Run end to end, accuracy falls to 27%. Nearly all of that drop comes from the grouping step, which sometimes merges unrelated alerts or splits one problem into several incidents. It also raises more false incidents than I was aiming for (about 5.6 an hour against a target of 0.5). So the clearest next step is to improve how alerts are grouped, not how causes are ranked.

A small test on a single seed suggests that a wider time window and allowing links across more connected services both help. I haven't confirmed that across all runs yet.

## Built with

- **Core:** Python, NumPy, pandas, scikit-learn
- **Storage:** PostgreSQL
- **API:** FastAPI
- **Background jobs:** Celery and Redis
- **Explanations:** Anthropic's API, with a built-in fallback that needs no external service
- **Dashboard:** Streamlit and Plotly
- **Testing:** pytest, with type and style checks

## Running it

Run the evaluation:

```sh
python -m pulse.eval.multiseed
```

With the API running, start the dashboard:

```sh
.venv/bin/streamlit run src/pulse/dashboard/app.py
```

It opens at `http://localhost:8501`. Pick a run, then an incident, to see its timeline, ranked causes, evidence and explanation. Set `PULSE_API_URL` if the API isn't at `http://localhost:8000`.
