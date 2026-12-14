# Portfolio Adequacy Case Study v0.1

A reproducible Python case study demonstrating how to assess whether a fictional investor’s existing portfolio adequately supports a defined financial objective.

## Why portfolio adequacy matters

An investment portfolio is not an end in itself. It is capital assigned to support something an investor wants to achieve. Measures such as return and volatility describe the portfolio, but they do not by themselves answer whether it remains aligned with that objective.

Portfolio-adequacy analysis connects the investor’s objective to the uncertainty in their existing portfolio. It asks whether the range of possible future wealth outcomes provides enough support for the job the capital is intended to do.

## How the analysis works

The notebook follows a single end-to-end analytical chain:

> **Investor objective → required outcome → existing portfolio → uncertain asset returns → possible future wealth outcomes → portfolio-adequacy diagnosis**

It begins by defining the investor’s objective and what success means. It then models uncertainty in the existing holdings, combines that uncertainty at the portfolio level and translates the resulting portfolio outcomes into possible future wealth. Those wealth outcomes are compared with the investor’s required probability of success to reach a bounded adequacy diagnosis.

Each stage is made visible through plain-English narrative and reproducible Python code, allowing the reader to trace how the model’s assumptions lead to its conclusion.

## Scope and boundaries

This first version is deliberately narrow:

- one fictional investor with a defined objective;
- one existing two-holding portfolio;
- one future wealth target;
- one simplified and reproducible simulation model.

The case study uses real securities in a fictional portfolio but illustrative assumptions about their future returns. Its purpose is to demonstrate the complete analytical process, not to provide a reliable forecast of the investor’s future wealth.

The output is a diagnosis of the existing portfolio under the model. It is not investment advice, does not recommend changing the portfolio and does not search for an alternative allocation. The notebook explains the model’s assumptions and limitations in full.

## View the case study

[Read the rendered Portfolio Adequacy Case Study v0.1](https://nifemiojo.github.io/portfolio-adequacy-case-study/v0.1/).

The notebook contains the complete narrative, model, simulation, visual evidence, diagnosis and discussion of limitations.

[View the source Jupyter notebook](portfolio_adequacy_case_study_v0.1.ipynb) to inspect or rerun the analysis.

## Run locally

The notebook was developed with Python 3.12 and uses NumPy, Matplotlib and Jupyter. It is self-contained and does not require external data, network access or API credentials.

From this directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy matplotlib jupyter
jupyter notebook portfolio_adequacy_case_study_v0.1.ipynb
```
