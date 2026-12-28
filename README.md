# Portfolio Selection

Numerical project for the 4OPT1 course (ENSTA), by Mahdi Daoud(me) and my colleague Elyes Tnani

We solve constrained optimization problems in Python and apply them to portfolio selection: first the convex Markowitz (minimum variance) model, then a non-convex model based on the fourth moment (kurtosis) of returns.

## Contents

| Questions | Topic | Method |
|---|---|---|
| 1 | Least squares with box constraints `0 ≤ x ≤ 1` | Projected gradient descent |
| 2–3 | Same problem, with a timing comparison | CVXPY, SciPy SLSQP |
| 4–5 | Markowitz portfolio, from 3 to 20 assets | CVXPY |
| 6 | Non-convexity of the constraint `X = xxᵀ` | Proof |
| 7–8 | Least squares with the non-convex constraint `‖x‖² ≥ 0.5` | Our own SQP, SciPy SLSQP |
| 9–10 | Minimum fourth-moment portfolio | Sequential convex programming (SCP), SciPy SLSQP |

## Main results

**Convex least squares.** CVXPY and SLSQP reach the same objective values. In our run, at `n = 200`, CVXPY took about 0.26 s and SLSQP about 3.5 s.

**Non-convex least squares.** SQP and SLSQP both reach an objective of 9.918843, in 10 and 18 iterations respectively. SLSQP was faster in elapsed time.

**Portfolios with 20 assets.** Training period: 2016–2019. Testing period: 2020.

| Method | Fourth-moment objective (lower is better) | Train return (%) | Test return (%) | Train variance | Test variance |
|---|---|---|---|---|---|
| Markowitz | 1.046 | 12.25 | 5.60 | 0.436 | 4.080 |
| SCP | 1.389 | 15.45 | 13.07 | 0.555 | 4.573 |
| SLSQP (kurtosis) | 1.007 | 10.42 | 6.77 | 0.455 | 3.625 |

Returns are annualised means. Variances are daily, in %².

SLSQP finds the lowest fourth-moment objective. SCP stays close to its starting point, so its higher test return does not show that it solves the optimization problem better. With the symmetric linearisation and the positive semidefinite constraint, the SCP step can be forced to vanish, and a small step alone does not prove optimality.

## Running the notebook

1. Install the dependencies:

   ```bash
   pip install numpy scipy cvxpy matplotlib pandas yfinance jupyter
   ```

2. Put `support.py` in the same folder as the notebook. It provides the data download, moment computation, metrics and plotting functions.

3. Open the notebook and run the cells in order:

   ```bash
   jupyter notebook Daoud_Tnani_final_project.ipynb
   ```

An internet connection is needed to download the market data. Results and timings may differ slightly from those above.
