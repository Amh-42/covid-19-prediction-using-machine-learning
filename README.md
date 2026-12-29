<div align="center">

<img src=".github/banner.svg" alt="COVID-19 Case Prediction: Polynomial regression on case counts in a notebook" width="100%">

<h3>A notebook that fits a polynomial regression to a series of COVID-19 case totals.</h3>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-notebook-F37626?style=flat-square" alt="Jupyter notebook">
  <img src="https://img.shields.io/badge/scikit--learn-regression-F7931E?style=flat-square" alt="scikit  learn regression">
</p>

</div>

---

A short machine learning exercise. It reads `covid_dataset.csv`, expands the day index into **degree 7 polynomial features**, fits a linear regression and plots the fit against the data.

> [!IMPORTANT]
> A learning exercise, not a forecast. The score it prints is measured on the training data itself.

## Getting started

[Open in Colab](https://colab.research.google.com/github/Amh-42/covid-19-prediction-using-machine-learning/blob/main/Covid_19_Prediction.ipynb) and upload `covid_dataset.csv`, or run it locally:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook Covid_19_Prediction.ipynb
```

## Repository

```text
Covid_19_Prediction.ipynb   the whole exercise
covid_dataset.csv           ID and total_cases columns
main.py                     empty
```

<div align="center"><br><sub>Regression learning exercise</sub></div>
