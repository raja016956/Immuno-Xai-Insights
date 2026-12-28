# ImmunoXAI
## LLM-Assisted Explainable AI for Multi-Cancer Immunomics

ImmunoXAI is a Streamlit-based research application for exploring immune-state patterns in gene-expression datasets. It combines expression-data preprocessing, marker-based immune scoring, Immune State Index (ISI) calculation, baseline machine-learning classification, interactive visualizations, and LLM-assisted biological commentary.

> **Research-use disclaimer:** ImmunoXAI is intended for educational and research use. It is not a clinical diagnostic system and its outputs must not be used as medical advice.

## Main features

- Upload expression matrices in CSV or compressed CSV.GZ format.
- Inspect and validate dataset dimensions, numeric expression values, gene identifiers, and required marker genes.
- Convert the expression matrix to an AnnData object.
- Apply Scanpy preprocessing, including cell/sample filtering, gene filtering, total-count normalization, log transformation, and highly variable gene selection.
- Calculate T-cell and PD-L1/myeloid scores and derive the Immune State Index.
- Assign Immune-Excluded, Intermediate, and Inflamed groups using dataset-specific ISI quartiles.
- Train and evaluate a baseline Logistic Regression classifier on the two outer immune-state groups.
- Display model evaluation and coefficient-based gene importance.
- Generate LLM-assisted biological commentary using the Groq API.
- Save and retrieve analysis history using a local JSON file.

## Application workflow

1. The user uploads an expression dataset from the **Analysis** page.
2. The page calls `run_pipeline(uploaded_file)` in `pipeline.py`.
3. The pipeline loads and validates the matrix, converts it to AnnData, preprocesses it, calculates immune scores and ISI, assigns immune-state labels, prepares machine-learning features, trains Logistic Regression, evaluates the classifier, and returns analysis outputs.
4. The Analysis page presents the results and can request a biological interpretation from the Groq-hosted LLM.
5. The report-saving logic writes a report record to `reports_data/reports_history.json`.
6. The Dashboard and Reports pages read the saved report history.

## Technology stack

| Component | Technology |
|---|---|
| Programming language | Python |
| User interface | Streamlit |
| Tabular data | Pandas |
| Numerical operations | NumPy |
| Scientific and sparse-matrix operations | SciPy |
| Single-cell data processing | Scanpy and AnnData |
| Machine learning | scikit-learn |
| Interactive charts | Plotly |
| LLM-assisted commentary | Groq API |
| Authentication | Firebase authentication integration |
| Report-history persistence | Local JSON file |

## Repository structure

```text
Immuno-Xai-Insights/
├── main.py
├── pipeline.py
├── pages/
│   ├── Analysis.py
│   ├── Dashboard.py
│   └── Reports.py
├── utils/
│   └── style.py
├── reports_data/
│   └── reports_history.json
├── assets/
├── requirements.txt
└── .gitignore
```

## Prerequisites

- Python installed on your system.
- Git (to clone the repository).
- Internet access for installing packages, Google/Firebase authentication, and Groq-powered interpretation.
- Valid Firebase authentication configuration for sign-in.
- A Groq API key for LLM interpretation.

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/raja016956/Immuno-Xai-Insights.git
cd Immuno-Xai-Insights
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Scanpy and its scientific dependencies can be platform-sensitive. Use a compatible Python environment and consult the official Scanpy installation guidance if installation fails.

## Configuration and secrets

Do not commit API keys, passwords, or authentication secrets.

- Keep the Groq API key in an environment variable or the Streamlit secrets mechanism expected by your local configuration.
- Configure Firebase authentication using the credentials and settings required by the authentication integration used in this project.
- The repository's `.gitignore` excludes `.env` and `.streamlit/secrets.toml`; keep local secret files out of version control.

The exact Firebase and Groq configuration keys should be confirmed from the current application code and your own account configuration before running the application.

## Run the application

From the repository root:

```bash
streamlit run main.py
```

Open the local URL printed by Streamlit in your browser.

**Case-sensitive path note:** the current `main.py` refers to `pages/dashboard.py`, while the tracked repository file is named `pages/Dashboard.py`. If Streamlit cannot find the Dashboard page on your operating system, make the filename and the path in `main.py` use exactly the same capitalization.

## Input data expectations

The pipeline expects an expression matrix with gene identifiers as row labels and samples/cells as columns. Expression columns must contain numeric values. The currently required marker genes are:

- T-cell markers: `CD3D`, `CD3E`, `GZMB`
- PD-L1/myeloid-related markers: `CD274`, `C1QA`, `LST1`, `CXCL9`

Supported upload extensions in the pipeline are `.csv` and `.csv.gz`.

## Current analytical approach

### Immune scoring and ISI

The pipeline uses Scanpy's gene-scoring function to calculate a T-cell score and a PD-L1/myeloid-related score. The Immune State Index is calculated as:

```text
ISI = T-cell score - PD-L1/myeloid score
```

The 25th and 75th percentiles of the dataset's ISI values are used to assign the three descriptive groups:

- ISI at or below Q25: Immune-Excluded
- Between Q25 and Q75: Intermediate
- ISI at or above Q75: Inflamed

The classifier uses the two outer groups (Immune-Excluded and Inflamed) as a binary target; Intermediate samples are excluded from that binary training set.

### Machine learning

The current baseline classifier is Logistic Regression. The pipeline uses a stratified 80/20 train/test split and a fixed random seed for reproducibility. Model evaluation includes classification metrics and a confusion matrix. Gene importance is derived from the absolute Logistic Regression coefficients; coefficients indicate model association, not biological causation.

## Storage and privacy notes

- AnnData and Streamlit session state are used for in-memory/runtime analysis data.
- Analysis history is persisted in `reports_data/reports_history.json`.
- Firebase is used for authentication; it is not the report-history database.
- The current report-history JSON file is local shared storage, not a relational database and not a per-user database. Deployments with multiple users or multiple application instances should use an appropriately secured persistent database/storage service.
- Do not place sensitive clinical or personally identifiable information in uploaded datasets.

## Current limitations

The final report identifies the following as not yet demonstrated in the current implementation:

- SHAP-based explainability.
- Preloaded multi-cancer dataset management.
- Cross-dataset comparison.
- Complete CSV/PDF export functionality.
- Per-sample prediction confidence.

The application should therefore be described as a research analysis workflow with coefficient-based feature importance and LLM-assisted commentary, rather than as a fully validated clinical decision-support tool.

## Troubleshooting

- **Module not found:** activate the intended virtual environment and reinstall `requirements.txt`.
- **Dashboard page not found:** check the capitalization mismatch between `pages/dashboard.py` and `pages/Dashboard.py`.
- **Missing marker genes:** verify that gene symbols are present as row identifiers in the uploaded matrix.
- **Invalid expression values:** ensure all expression columns are numeric and contain finite values.
- **Groq interpretation unavailable:** check API-key configuration, internet connectivity, and API availability. Core analysis and LLM commentary are separate operations.
- **Authentication failure:** verify Firebase configuration and authorized sign-in settings.

## Academic project

Developed as a final-year software project at Virtual University of Pakistan.

**Project title:** LLM-Assisted Explainable AI for Multi-Cancer Immunomics  
**Application name:** ImmunoXAI  
**Supervisor:** Dr. Saima Munawar

## References

- Wolf, F. A., Angerer, P., & Theis, F. J. (2018). SCANPY: Large-scale single-cell gene expression data analysis. *Genome Biology*, 19, 15.
- Luecken, M. D., & Theis, F. J. (2019). Current best practices in single-cell RNA-seq analysis: A tutorial. *Molecular Systems Biology*, 15(6), e8746.
- Tirosh, I. et al. (2016). Dissecting the multicellular ecosystem of metastatic melanoma by single-cell RNA-seq. *Science*, 352(6282), 189–196.
- Azizi, E. et al. (2018). Single-Cell Map of Diverse Immune Phenotypes in the Breast Tumor Microenvironment. *Cell*, 174(5), 1293–1308.e36.
