# CreditWise Loan Approval

This project explores loan approval data and compares three binary classification models:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

The notebook covers data inspection, missing-value handling, categorical encoding, feature analysis, scaling, feature transformation, model training, and evaluation with precision, recall, F1 score, accuracy, and confusion matrices.

## Project Files

- `credit_wise.ipynb`: exploratory analysis and model experiments
- `.gitignore`: prevents local datasets and generated files from being committed

## Dataset Setup

The dataset is intentionally excluded from this repository. To run the notebook, place a local copy named `loan_approval_data.csv` in the same folder as `credit_wise.ipynb`:

```text
creditwise-loan/
├── credit_wise.ipynb
└── loan_approval_data.csv   # local only; do not commit
```

The CSV is ignored by Git through `.gitignore`. Do not add sensitive or private data to this repository.

## Running the Notebook

1. Install Python 3.9+ and Jupyter or use the VS Code Jupyter extension.
2. Install the required packages:

	```bash
	pip install pandas numpy seaborn matplotlib scikit-learn
	```

3. Open `credit_wise.ipynb` in VS Code or Jupyter.
4. Select your Python environment and run the cells from top to bottom.

## Future Projects

For each new project, create a separate GitHub repository, keep datasets and secrets out of Git, add a `.gitignore` before the first commit, write a README, then publish the project with:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```