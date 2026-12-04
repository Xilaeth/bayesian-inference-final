# Bayesian Modelling, MCMC and Decision Theory

A university project exploring Bayesian statistical methods through time-series forecasting, Markov chain Monte Carlo sampling and decision-making under uncertainty.

The project combines probabilistic modelling, computational statistics and Bayesian decision theory, with implementations in R and Stan.

<table align="center">
  <tr>
    <td align="center" width="50%">
      <img src="assets/preview-1.png"
           alt="MCMC trajectory over probability density contour"
           width="90%" />
    </td>
    <td align="center" width="50%">
      <img src="assets/preview-2.png"
           alt="Directed acyclic graph for Holt's linear model"
           width="90%" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <em>MCMC trajectory over probability density contour</em>
    </td>
    <td align="center">
      <em>Directed acyclic graph for Holt's linear model</em>
    </td>
  </tr>
</table>

## Project Overview

The work is organised into three complementary components.

### 1. Bayesian Time-Series Forecasting

Application of Bayesian statistical modelling to sea-level time-series data.

- Implementation of a Bayesian version of Holt's linear trend model using Stan.
- Bayesian parameter estimation and posterior inference.
- Probabilistic forecasting and comparison with alternative forecasting approaches.
- Investigation of uncertainty in future predictions.

### 2. Metropolis–Hastings Sampling

Implementation and investigation of Markov chain Monte Carlo methods for sampling from complex probability distributions.

- Custom implementation of a Metropolis–Hastings sampler in R.
- Multivariate proposal distributions and acceptance-rejection sampling.
- Investigation of sampler behaviour on challenging target distributions, including a modified Rosenbrock distribution.
- Analysis of sampling behaviour and limitations.

### 3. Bayesian Decision Theory

Application of Bayesian inference to decision-making under uncertainty.

- Formulation of decision problems involving uncertain states and alternative actions.
- Construction of loss functions and calculation of Bayes risks.
- Comparison of decision strategies with and without additional information.
- Use of Monte Carlo methods to approximate expected losses in larger decision problems.

## Methods and Technologies

**Statistical methods**
- Bayesian inference
- Markov chain Monte Carlo (MCMC)
- Metropolis–Hastings sampling
- Bayesian time-series modelling
- Probabilistic forecasting
- Bayesian decision theory
- Monte Carlo integration

**Programming and tools**
- R
- Stan
- Quarto
- LaTeX

## Repository Contents

The repository contains the original source documents, statistical model and submitted project materials.

| File / Directory | Description |
|---|---|
| `assets/` | Figures and other resources used in the project documentation. |
| `Holt.stan` | Stan implementation of the Bayesian forecasting model. |
| `hand-in.qmd` | Quarto source document containing the project analysis. |
| `hand-in.pdf` | Submitted project report. |
| `project.pdf` | Additional project documentation. |

## Reproducing the Analysis

The original analysis was developed using R, Stan and Quarto.

To explore or reproduce the work:

1. Install R and the packages required by the original analysis.
2. Install a compatible Stan interface and its dependencies.
3. Clone this repository.
4. Open `hand-in.qmd` in RStudio or another Quarto-compatible environment.
5. Follow the document's code chunks to reproduce the individual analyses.

The original source document contains the relevant implementation details, package dependencies and analysis workflow.

## Project Documentation

The complete analysis and methodology are documented in the submitted report.

- **`hand-in.pdf`** — final project submission.
- **`hand-in.qmd`** — original editable Quarto source.
- **`project.pdf`** — supplementary project documentation.

## Project Status

This repository preserves the original work submitted as part of a university project.

The submitted source documents, statistical implementations and results are retained in their original form. The README serves as an overview of the project and a guide to its contents. It does not represent a revised or extended version of the original analysis.
