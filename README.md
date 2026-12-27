# Analytics & Consulting Portfolio Blueprint

[![Python 3.11+](https://img.shields.io/badge/python-3.11+-1E3A8A.svg)](https://www.python.org/)
[![CI](https://github.com/<your-username>/analytics-consulting-portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/<your-username>/analytics-consulting-portfolio/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F766E.svg)](LICENSE)

Three end-to-end, decision-oriented analytics consulting projects engineered for **MBB, Big 4, and enterprise analytics** hiring bars. Every project frames a concrete **As-Is operational baseline** against a mathematically validated **To-Be counterfactual**, backed by runnable Python/SQL pipelines, unit tests, and interview defense notes.

---

## Executive Impact Summary

| Vertical | Core Business Problem | Primary Analytical Methods | Target Resume Metrics | Project Folder |
| :--- | :--- | :--- | :--- | :--- |
| **01. Supply Chain & Logistics** | High last-mile delivery costs, stockouts, and warehouse bottlenecks | Time-series forecasting (Prophet / XGBoost), EOQ & Dynamic Safety Stock, CVRP (Google OR-Tools) | **-14% to -18% transport cost**; **-22% holding cost** at 98.5% fill rate | [`projects/01_supply_chain_logistics`](projects/01_supply_chain_logistics) |
| **02. Dynamic Pricing Engine** | Margin erosion from flat pricing and dead-stock markdowns | Causal econometrics (Log-Log OLS / EconML), Constrained Optimization (SciPy SLSQP) | **+3.5% to +5.0% gross margin lift**; **+12% slow-SKU conversion** | [`projects/02_dynamic_pricing_engine`](projects/02_dynamic_pricing_engine) |
| **03. Urban Climate Resilience** | Unprioritized municipal CapEx against escalating flood damage | Spatial ML (LightGBM), 10k Monte Carlo Risk Simulation (NumPy), Capital Allocation (PuLP ILP) | **2.8x Benefit-Cost Ratio (BCR)**; **94% probability of positive NPV** | [`projects/03_urban_climate_resilience`](projects/03_urban_climate_resilience) |

---

## Repository Structure

```text
analytics-consulting-portfolio/
├── README.md
├── DEPLOYMENT_GUIDE.md
├── .github/
│   └── workflows/
│       └── ci.yml                          # Automated pytest suite across all 3 projects
├── docs/
│   ├── INTERVIEW_DEFENSE_PLAYBOOK.md       # First-principles Q&A + worked proofs
│   └── EXECUTIVE_DECK_OUTLINE.md           # 5-slide McKinsey/BCG Pyramid Principle deck
└── projects/
    ├── 01_supply_chain_logistics/
    │   ├── sql/01_operational_audit.sql
    │   ├── src/{data_generator,forecasting,inventory_optimization,vehicle_routing,pipeline}.py
    │   ├── tests/test_inventory_math.py
    │   ├── requirements.txt
    │   └── README.md
    ├── 02_dynamic_pricing_engine/
    │   ├── src/{data_generator,segmentation,elasticity_model,price_optimizer,app_streamlit,pipeline}.py
    │   ├── tests/test_pricing_optimizer.py
    │   ├── requirements.txt
    │   └── README.md
    └── 03_urban_climate_resilience/
        ├── src/{data_generator,hazard_model,monte_carlo_roi,capex_optimizer,pipeline}.py
        ├── tests/test_climate_roi.py
        ├── requirements.txt
        └── README.md
```

---

## Quickstart (Run Any Project Locally in 60 Seconds)

Each project ships with a schema-identical synthetic data generator so pipelines and unit tests run immediately—no credentials or huge CSVs required. Replace with the Kaggle datasets linked inside each project's `README.md` for full-scale runs.

```bash
# Clone the repository
git clone https://github.com/<your-username>/analytics-consulting-portfolio.git
cd analytics-consulting-portfolio

# Run Project 01: Supply Chain & Logistics
cd projects/01_supply_chain_logistics
pip install -r requirements.txt
pytest -v && python src/pipeline.py

# Run Project 02: Dynamic Pricing & Launch Interactive Streamlit App
cd ../02_dynamic_pricing_engine
pip install -r requirements.txt
pytest -v && streamlit run src/app_streamlit.py

# Run Project 03: Urban Climate Resilience ROI
cd ../03_urban_climate_resilience
pip install -r requirements.txt
pytest -v && python src/pipeline.py --budget-cr 45 --equity-weight 0.25
```

---

## Portfolio Documentation

- [GitHub Upload & Deployment Guide](DEPLOYMENT_GUIDE.md) — Step-by-step Git push, Streamlit Community Cloud deployment, Kaggle dataset setup, and CI badge setup.
- [Interview Defense Playbook](docs/INTERVIEW_DEFENSE_PLAYBOOK.md) — First-principles mathematical answers to the hardest consulting case follow-up questions.
- [5-Slide Executive Deck Outline](docs/EXECUTIVE_DECK_OUTLINE.md) — Pyramid Principle structure (Answer First → Data → Action Plan).

---

## Recommended 4-Week Execution Roadmap

| Timeline | Milestone & Deliverable | Packaging Checklist |
| :--- | :--- | :--- |
| **Weeks 1–2** | Project 01 (Supply Chain): SQL audit → Prophet forecast → EOQ / Safety Stock → OR-Tools routing | Clean `/src` modules, unit tests, As-Is vs. To-Be summary table |
| **Week 3** | Project 02 (Dynamic Pricing): Log-Log elasticity → SLSQP optimizer → Streamlit simulator | Live Streamlit link embedded in `README.md` |
| **Week 4** | Project 03 (Climate Resilience): LightGBM hazard map → 10k Monte Carlo → PuLP CapEx ILP | 5-slide McKinsey/BCG-style Executive Deck PDF |

---

## License

MIT License — feel free to fork, adapt with your own Kaggle runs, and showcase on your resume and LinkedIn.
