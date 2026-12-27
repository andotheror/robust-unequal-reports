# Robust Gaussian Estimation from Unequal Reports

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/robust-gaussian-estimation-from-unequal-reports.html) | [DOI](https://doi.org/10.5281/zenodo.25695514)

How should a server weight reports when clients have different privacy and communication budgets and some reports can be replaced?

We study Gaussian mean estimation with identity covariance and a mean in the Euclidean unit ball. One clipping threshold determines the minimax confidence radius and balances statistical precision against sensitivity to manipulation. With d dimensions, b bits and local privacy level ε per report, replacing a fraction η adds error of order η√(d/min(d,b,ε,ε²)) before saturation. Independent client messages achieve the optimal rate even compared with sequential interaction. A polynomial-time decoder handles unequal budgets with an additional square root logarithmic factor on the corruption term alone.

Keywords: robust mean estimation, local differential privacy, communication constraints, message manipulation, Gaussian location
