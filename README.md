# Logistic Regression — Assignment 1

This repository contains an assignment script to train Logistic Regression models on:

- Titanic (CSV) — binary classification
- MNIST (image) — multi-class digit classification

Files:

- `assignment_1_logistic_regression/train_model.py` — training script

Quick setup:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
python assignment_1_logistic_regression/train_model.py
```

To push this project to your GitHub repository:

```bash
cd C:\Logistic-Regression
git init
git branch -M main
git add .
git commit -m "Add logistic regression assignment"
git remote add origin https://github.com/mursaleen119/Logistic-Regression.git
git push -u origin main
```

If push prompts for credentials, you can use a GitHub personal access token (PAT) in place of your password or configure `gh`/SSH.
