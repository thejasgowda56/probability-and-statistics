# Probability and Statistics

## Experiments

**[001 · The Law of Large Numbers](001_law_of_large_numbers.ipynb)**  
A single sequence of 100,000 fair coin tosses ended with 50,089 heads. The running fraction moved from 0.4 after ten tosses to 0.50089 at the end.

**[002 · The Central Limit Theorem](002_central_limit_theorem.ipynb)**  
How well does a bell curve describe an average of 30 waiting times? Each panel compares 20,000 simulated group averages with the standard normal curve after standardization. The center looks close, but the upper tail still differs.

## Run locally

From the repository directory in a Python environment, run

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook and run the cells in order. Both use NumPy for simulation and Pillow for plots. The saved results use seed 42. No data download is needed.
