# GitHub Upload & Cloud Deployment Guide

Complete step-by-step checklist to publish this analytics consulting portfolio on GitHub, verify automated tests via GitHub Actions, and deploy the live Dynamic Pricing simulator on Streamlit Community Cloud.

---

## Step 1: Create Your GitHub Repository

1. Go to [https://github.com/new](https://github.com/new).
2. Name the repository `analytics-consulting-portfolio` (or a clear domain title).
3. Choose **Public** so hiring managers and recruiters can inspect your code directly.
4. Leave **"Add a README file"** unchecked (this bundle already includes an intuitive `README.md`).
5. Click **Create repository**.

---

## Step 2: Push Your Local Project Bundle

Unzip the downloaded portfolio folder (or navigate to your workspace root), initialize Git, and push to `main`:

```bash
cd analytics-consulting-portfolio

# Replace placeholder with your GitHub username inside README.md
# macOS:
sed -i '' 's/<your-username>/<your-username>/g' README.md
# Linux / Git Bash:
# sed -i 's/<your-username>/<your-username>/g' README.md

git init
git add .
git commit -m "feat: add 3 end-to-end analytics consulting projects with tests and docs"
git branch -M main
git remote add origin https://github.com/<your-username>/analytics-consulting-portfolio.git
git push -u origin main
```

---

## Step 3: Verify Automated CI on GitHub Actions

Once pushed, open the **Actions** tab in your GitHub repository. The included workflow (`.github/workflows/ci.yml`) automatically installs lightweight dependencies and executes `pytest` across all three project test suites:

- `projects/01_supply_chain_logistics/tests/test_inventory_math.py`
- `projects/02_dynamic_pricing_engine/tests/test_pricing_optimizer.py`
- `projects/03_urban_climate_resilience/tests/test_climate_roi.py`

When all three pass, the green CI badge at the top of your `README.md` lights up automatically.

---

## Step 4: Handling Full Kaggle Datasets (Do Not Commit Large CSVs)

Never commit raw datasets larger than 50 MB directly to Git. Keep raw data inside `data/raw/` (add `data/raw/*.csv` to `.gitignore`) and document the download command:

```bash
# Optional: Install Kaggle CLI
pip install kaggle

# Project 01: Delivery Logistics Dataset (India)
kaggle datasets download -d <dataset-slug> -p projects/01_supply_chain_logistics/data/raw --unzip

# Project 02: Retail Price Optimization / Olist
kaggle datasets download -d olistbr/brazilian-ecommerce -p projects/02_dynamic_pricing_engine/data/raw --unzip

# Project 03: Urban Flood Risk Data
kaggle datasets download -d <dataset-slug> -p projects/03_urban_climate_resilience/data/raw --unzip
```

If you ever want to version medium-sized processed parquet files (`< 2 GB`), enable **Git LFS**:

```bash
git lfs install
git lfs track "*.parquet"
git add .gitattributes
```

---

## Step 5: Deploy Project 02 Live on Streamlit Community Cloud

Make your portfolio immediately interactive for non-technical partners and recruiters:

1. Sign in to [https://share.streamlit.io](https://share.streamlit.io) using your GitHub account.
2. Click **New app** and select:
   - **Repository**: `<your-username>/analytics-consulting-portfolio`
   - **Branch**: `main`
   - **Main file path**: `projects/02_dynamic_pricing_engine/src/app_streamlit.py`
3. Wait ~90 seconds for container build. Streamlit automatically detects `projects/02_dynamic_pricing_engine/requirements.txt` (or you can place a minimal root `requirements.txt` if preferred).
4. Copy the live `https://*.streamlit.app` URL and add it as your repository's **Website** link under GitHub repo **Settings → About**.

---

## Step 6: Pin & Polish for Recruiters

- **GitHub Topics**: Add `supply-chain-optimization`, `dynamic-pricing`, `econometrics`, `monte-carlo-simulation`, `operations-research`, `ortools`, `pulp`, `management-consulting`.
- **Pin Repository**: On your GitHub profile page, click **Customize your pins** and select this repository.
- **Resume Link Format**:
  - `Quant Analytics Portfolio | Python, SQL, OR-Tools, SciPy, PuLP, LightGBM` — Link directly to your GitHub repo and live Streamlit simulator.
- **5-Slide Executive Summary**: Export your completed Pyramid Principle deck (`docs/EXECUTIVE_DECK_OUTLINE.md`) to PDF and save it at `docs/Executive_Summary_Deck.pdf` for quick partner viewing.
