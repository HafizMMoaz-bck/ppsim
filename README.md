# Pakistan National Policy Simulation Platform

**An Integrated Computational Framework for National Policy Simulation in Pakistan: Household Microsimulation, Agent-Based Modeling and Human-Reviewed Decision Support**

| | |
|---|---|
| Author | Hafiz Muhammad Moaz |
| Registration No. | 2024CS23 |
| E-mail | 2024cs23@student.uet.edu.pk |
| Course | Agent Based Modeling (CSC-454) |
| Instructor | Ms. Rimsha Afzal, Lecturer, Department of Computer Science |
| Institution | University of Engineering and Technology (UET), Lahore |

## Contents of this folder

| File | What it is |
|---|---|
| `Moaz_2024CS23_Paper.pdf` | The paper, in IEEE Transactions two-column format (12 pages) |
| `Moaz_2024CS23_Supplementary_Material.pdf` | Supplement (21 pages): full equations, all results tables and figures, data sources, extended literature review |
| `Moaz_2024CS23_Source_Code.zip` | Source code: Python simulation engine and API (`backend/`), React dashboard (`frontend/`), experiment and article scripts (`scripts/`), tests (`tests/`), research records and the article source (`research/`), processed data |
| `Moaz_2024CS23_Data_Part1.zip` to `Part4.zip` | The public source data, split into parts so that each file is under GitHub's 100 MB limit: Pakistan Bureau of Statistics, Ministry of Finance, BISP, NEPRA/OGRA, ADB and World Bank documents and tables |

## How to open the code

1. Download all five zip files into one empty folder.
2. Extract every zip **into that same folder**. The data parts fill `data/raw/` and `data/external/` inside the source tree.
3. Install and test the code (needs Python 3.12; Node 20 for the dashboard):

```bash
python3.12 -m venv .venv
.venv/bin/pip install -e "backend[dev,research]"
.venv/bin/pytest -q tests          # 223 tests

# simulation API at http://localhost:8000/docs
.venv/bin/uvicorn ppsim.api.main:app --reload

# dashboard at http://localhost:5173
cd frontend && npm ci && npm run dev
```

The full project documentation is in `README.md` inside the source zip.

## What the project does (short version)

- **Synthetic population.** It builds about 20,000 synthetic Pakistani households from published 2024-25 survey tables. No real household records are used.
- **Simulated policy shocks.** It runs the shocks through four modeling blocks:
  - household demand and welfare;
  - a 13-sector input-output price model;
  - a fiscal ledger for taxes, levies and BISP transfers;
  - an experimental agent-based model of firms and workers.
- **Model ladder.** A ladder of nested models (M0 to M4) switches each mechanism on one at a time, so its effect can be measured.
- **Legislation layer.** It turns bills into proposed model parameters. These take effect only after a human reviewer approves them.
- **Language interface.** A rule-based interface turns written requests into scenarios. It does not compute any numbers itself.

## Honest status

- The scenarios are illustrative experiments, not forecasts.
- The pre-registered poverty and price back-tests **failed**, and they are reported as failures.
- All 170 registered runs reproduce exactly. That shows computational reproducibility, not economic validity.
- No government body has used or reviewed the platform, and it uses only public data.

## Data sources

All data are public documents or public use files. Their URLs, access dates and SHA-256 hashes are recorded in `data/metadata/` and in the download manifests inside the data folders. Survey microdata are Pakistan Bureau of Statistics public use files, used with attribution under the PBS Data Dissemination Policy.
