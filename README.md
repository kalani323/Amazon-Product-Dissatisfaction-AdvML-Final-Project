# Amazon product dissatisfaction project
**blog:** https://kalani323.github.io/Amazon-Product-Dissatisfaction-AdvML-Final-Project 

Open **Amazon_Product_Dissatisfaction.ipynb** in Jupyter and run the cells from top to bottom. The notebook contains the full analysis, model code, explanations, figures, and results for Group 3.

## Run locally

1. Use Python 3.11 or 3.12 and open Jupyter in this project folder.
2. Install the dependencies in the notebook's Python environment:

   ```python
   %pip install -r requirements.txt
   ```

3. Restart the kernel after installation and choose **Run All**.

Keep these files together:

- `Amazon_Product_Dissatisfaction.ipynb`
- `requirements.txt`
- `Appliances.jsonl`
- `meta_Appliances.jsonl` (optional, used only for descriptive category summaries)

Alternatively, create an isolated environment from a terminal in this folder:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

On macOS or Linux, use `python3.12` and `.venv/bin/python` in place of the corresponding Windows commands. No API credentials, paid services, language models, pretrained downloads, or GPU are required. Once dependencies are installed and the data is present, the analysis works offline.

### Data

The [`Appliances.jsonl`](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/review_categories/Appliances.jsonl.gz) and [`meta_Appliances.jsonl`](https://mcauleylab.ucsd.edu/public_datasets/data/amazon_2023/raw/meta_categories/meta_Appliances.jsonl.gz) files are from the [2023 Amazon Reviews Dataset](https://amazon-reviews-2023.github.io/) (under "Appliances). These files can be downloaded from the links in this section or the parent page, but note that they must be unzipped and located in the same folder as `Amazon_Product_Dissatisfaction.ipynb` to run correctly. Data was accessed December 5, 2026.

## Analysis

The first five distinct-reviewer reviews of a parent product predict whether at least three of its next ten reviews have one or two stars. Complete histories are constructed before any optional product sampling. The default uses all eligible products from the full review file.

The notebook compares rating rules, rating-only and structured logistic regression, structured boosting, text-only TF–IDF logistic regression, structured and text neural networks, joint models, and a weighted combination of the separate text and structured predictions. PCA and SVD reduce feature dimensionality where appropriate. Neural networks train with Adam, external validation early stopping, regularization experiments, and initialization checks.

The primary evaluation uses disjoint products in chronological periods and purges labels that would not yet be available at the next period's start. All learned transformations fit on training data. Model selection and operating thresholds use validation data; the final test set is reserved for evaluation. Helpful votes and catalog aggregates are excluded from predictors.

The interpretation section includes predictive phrases, early-review themes, structured feature importance, and product-level error examples. These are associations, not causal explanations of customer behavior.

## Settings and outputs

The `Settings` cell controls the run. Leave `max_products=None` for the complete eligible cohort; use a smaller integer for a reduced experiment. Sampling preserves each selected product's complete early and future windows. Smaller samples change the experiment and can leave too few examples after temporal purging.

The first run scans the entire source file. `cache/` stores compressed earliest-review histories with a source-file signature. Set `force_rebuild_cache=True` if the source or history-building logic is deliberately changed. Deleting `cache/` is also safe; the next run rebuilds it.

`results/` contains model comparison tables, every validation candidate, split membership, held-out probabilities, paired bootstrap intervals, threshold and cost comparisons, interpretation tables, presentation figures, and the computed findings. `run_record.json` records settings, package versions, and data signatures. Re-running overwrites files with the same names; preserve a copy of `results/` before comparing configurations.

The notebook addresses the computational portion of the assignment. The presentation, blog/report, and peer evaluations remain separate course deliverables.
