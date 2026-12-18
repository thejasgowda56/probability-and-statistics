# Probability and Statistics

[001 · The Law of Large Numbers](001_law_of_large_numbers.ipynb) follows 10,000 fair coin tosses. The running fraction of heads starts at 0, reaches 0.4 after ten tosses and finishes at 0.4939. The notebook connects this example to Chebyshev’s inequality.

## Run locally

From the repository directory in a Python environment, run

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open the notebook and run all cells in order. NumPy generates the tosses and Pillow draws the chart. No external data is needed. Change the seed from 42 to 7 to compare paths.
