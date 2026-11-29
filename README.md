# Homework 8

USC ID: 1450125536  
Name: Yufan Yao  
GitHub: yufanyao-cloud

## Structure

```text
Homework8_Learning_Methods/
├── README.md
├── requirements.txt
├── data/
│   ├── wdbc.data
│   ├── wdbc.names
│   └── data_banknote_authentication.txt
├── notebook/
│   └── Homework8.ipynb
└── results/
```

Run `jupyter notebook notebook/Homework8.ipynb` from this directory and run all cells.
The full task uses 30 cancer simulations and 50 active/passive simulations, each with 90 budgets and 5-fold CV; it can take substantial time. Progress and CSV checkpoints are saved after each completed run. Use a fresh kernel for a complete rerun. All packages are imported directly.

Spectral test evaluation is explicitly transductive and uses no test labels for cluster mapping. The initial banknote pool is redrawn until it contains five examples per class to support 5-fold CV. These choices are explained in the notebook.
