# Peptide–Protein Binding Prediction

## Project Overview
- This project investigates whether computational structural modelling metrics and target protein identity can be used to predict peptide–protein binding.
- The analysis uses Python to explore the dataset, investigate patterns using Principal Component Analysis (PCA), and compare supervised machine learning classifiers.
## Repository Contents
- `analysis.ipynb` – Jupyter Notebook containing the complete analysis, code, visualisations and model evaluation.
- `README.md` – Project description and instructions for running the analysis.
## Requirements

Python libraries required to run this program:
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

Install the required packages using:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```
## Input Data
The notebook requires the peptide–protein dataset used for the analysis.

The dataset should contain:
- A unique case identifier (`case_id`).
- A target protein identifier (`target`).
- A binary binding outcome (`binding`), recorded as `True` or `False`.
- Numerical structural modelling metrics used as predictor variables.
    
Update the data-loading cell in the notebook to point to the location of your dataset.

**Note:** The original dataset must be available locally before running the analysis. It is not included in this repository unless explicitly provided.

## Example Dataset

- Link: https://huggingface.co/datasets/btnaughton/proteinbase-confidence-benchmark
- The dataset contains 632 public designs of peptide binders to 34 target proteins on ProteinBase by Adaptyv Bio.
- Peptide binders are evaluated experimentally and classified into true and false binders. Peptide binders are also evaluated with 34 structural metrics output from 4 structure predictor algorithms (ESMFold2, Protenix2, OpenDDE, Mol-1).
## How to Run

1. Clone or download this repository.
2. Ensure Python and the required libraries are installed.
3. Place the dataset in the appropriate location, or update the notebook's data-loading path.
4. Open a terminal in the project directory and launch Jupyter:
```bash
jupyter notebook
```
5. Open `analysis.ipynb`.
6. Run the notebook cells sequentially, from top to bottom.
    
## Analysis Pipeline

1. **Data loading and exploration:** inspects the dataset, calculates binding counts and proportions, and examines binding outcomes by target protein.
2. **Visualisation:** generates charts showing the distribution of binding outcomes.
3. **PCA:** preprocesses structural metrics, calculates explained variance, produces PCA visualisations and evaluates clustering using silhouette scores.
4. **Supervised machine learning:** compares Dummy Classifier, Logistic Regression and Random Forest models using structural metrics, target identity and combined features.
5. **Model evaluation:** calculates classification performance measures and generates confusion matrices and comparison visualisations.
6. **Decision tree visualisation:** illustrates the decision-making structure of a tree-based classifier, where included in the notebook.
## Expected Outputs

Running the notebook should produce:

- Dataset summaries, including observation counts, target proteins and binding distributions.
- Bar charts showing overall binding counts and binding outcomes by target.
- PCA explained variance and cumulative variance plots.
- PCA scatterplots showing observations in principal component space.
- Silhouette scores for evaluating grouping by binding outcome and target.
- Classification performance tables comparing the three models and feature sets.
- Confusion matrices showing correct and incorrect predictions.
- Model comparison plots and a decision-tree visualisation, where included.
    
The exact numerical results depend on the input dataset and the model evaluation procedure.
## Interpretation

PCA is used to investigate natural data patterns, whereas supervised machine learning evaluates whether data features can predict binding status.

Weak clustering in PCA might not indicate weak predictive power. Results should be interpreted taking into account the dataset size, any class imbalance, and the validation approach.

See the accompanying report for analysis results, interpretation and conclusions.