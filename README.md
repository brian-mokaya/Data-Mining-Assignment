# Data Mining Assignment

This repository contains two Python notebook projects for exploring sales and marketing campaign data. Each project includes its dataset and a Jupyter notebook with the analysis.

## Projects

- **AAL sales analysis** (`aal-sales-analysis/`): examines fourth-quarter 2020 sales for an Australian clothing retailer, including sales patterns across states, customer groups, and time periods.
- **Marketing campaign analysis** (`marketing-campaign-analysis/`): explores customer demographics, spending, shopping channels, and campaign performance, including data preparation, exploratory analysis, and statistical testing.

## Requirements

- Python 3.10 or later
- `pip`
- JupyterLab, or Visual Studio Code with the Python and Jupyter extensions

The notebooks use pandas, NumPy, Matplotlib, Seaborn, SciPy, Statsmodels, and scikit-learn. Install all project dependencies into one environment with the setup steps below.

## Setup

Clone the repository and enter its directory:

```bash
git clone repository-url>](https://github.com/brian-mokaya/Data-Mining-Assignment.git
cd Data-Mining-Assignment
```

Create and activate a virtual environment. On Linux or macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the required packages:

```bash
python -m pip install --upgrade pip
python -m pip install jupyterlab ipykernel pandas numpy matplotlib seaborn scipy statsmodels scikit-learn
```

## Run the Notebooks

The notebooks read their CSV files using paths relative to their notebook directories. Start JupyterLab from the relevant `notebooks/` directory so those paths resolve correctly.

For the AAL sales analysis:

```bash
cd aal-sales-analysis/notebooks
jupyter lab aal_sales_analysis.ipynb
```

For the marketing campaign analysis, open a separate terminal (or stop the first JupyterLab server) and run:

```bash
cd marketing-campaign-analysis/notebooks
jupyter lab marketing_campaign_analysis.ipynb
```

In JupyterLab, select the kernel from the virtual environment created above, then use **Run All** to execute the notebook. In Visual Studio Code, open the desired `.ipynb` file, select that same Python environment as its kernel, and run all cells.

## Repository Layout

```text
aal-sales-analysis/
	data/          AAL Q4 2020 sales CSV
	notebooks/     AAL sales analysis notebook
	reports/       Reserved for reports
	visualizations/Reserved for exported visualizations

marketing-campaign-analysis/
	data/          Encoded marketing campaign CSV
	notebooks/     Marketing campaign analysis notebook
	reports/       Reserved for reports
	visualizations/Reserved for exported visualizations
```

## Notes

- The datasets are included in each project's `data/` directory; no separate download is needed to run the notebooks.
- Notebook outputs may be displayed inline when cells are executed. The `reports/` and `visualizations/` directories are currently empty and can be used for exported results.
- If a notebook cannot find its CSV file, check that its kernel is running with the corresponding `notebooks/` directory as its working directory.
