# Movie industry analysis

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![JupyterLab](https://img.shields.io/badge/JupyterLab-4-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1-F7931E?logo=scikitlearn&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

An exploratory analysis of 7,668 movies released between 1980 and 2020, in a Jupyter notebook built with pandas, seaborn and scikit-learn. It looks at how budget, gross earnings, IMDb score, votes and runtime relate to each other, which movies earned the most on the smallest budgets, and how well the number of votes predicts profit.

![Heatmap of the correlations between budget, gross, score, votes, year and runtime, with budget and gross the strongest pair at 0.74](docs/screenshots/correlation-heatmap.png)

## Features

The notebook:

- checks every column for missing values, and finds the budget missing for 2,171 movies (28%)
- ranks the movies by gross earnings, with Avatar at the top
- plots budget against gross, with a regression line
- computes the correlations between budget, gross, score, votes, year and runtime, and shows them as a heatmap: budget and gross have the strongest link (0.74), while budget barely relates to score (0.08)
- averages budget, gross, score and runtime per year, and plots how budget and gross grew from 1980 to 2020
- lists the five most profitable movies of each year and ranks the genres by average profit
- calculates each movie's return on investment (ROI) and charts the top 20, led by Paranormal Activity, which grossed $193 million on a $15,000 budget
- shows the spread of ROI in a box plot on a log scale
- fits a linear regression of profit on votes, which predicts about $526 more profit for each extra vote, from a baseline of about $6.5 million
- draws a pairplot of budget, gross, profit, score, votes and runtime

Before the analysis, I set missing gross values to 0. From the yearly averages onward, the notebook uses the 5,492 movies that have a budget, score, votes and runtime, and it calculates profit as gross minus budget.

## Screenshots

From left to right: budget vs gross, average budget and gross by year, top 20 movies by ROI, and profit vs votes.

<p align="center">
  <img src="docs/screenshots/budget-vs-gross.png" alt="Scatter plot of budget against gross earnings for every movie, with an upward regression line" title="Budget vs gross" width="49%">
  <img src="docs/screenshots/budget-and-gross-by-year.png" alt="Line chart of the average budget and average gross per year from 1980 to 2020, both rising, with the gap between them growing over time" title="Average budget and gross by year" width="49%">
  <img src="docs/screenshots/top-movies-by-roi.png" alt="Horizontal bar chart of the 20 movies with the highest ROI, led by Paranormal Activity and The Blair Witch Project" title="Top 20 movies by ROI" width="49%">
  <img src="docs/screenshots/profit-vs-votes.png" alt="Scatter plot of profit against number of votes, with the fitted linear regression line" title="Profit vs votes" width="49%">
</p>

## Tech stack

| Layer | Technologies |
| --- | --- |
| Language | Python 3.12 |
| Data | pandas 3, NumPy 2 |
| Charts | Matplotlib 3, seaborn 0.13 |
| Modeling | scikit-learn 1 (linear regression) |
| Notebook | JupyterLab 4 |
| Dataset | [Movie Industry](https://www.kaggle.com/datasets/danielgrijalvas/movies) by Daniel Grijalva, with data from IMDb |

## Getting started

### Prerequisites

- [Python](https://www.python.org/downloads/) 3.12 or newer
- [Git](https://git-scm.com/downloads)

### 1. Clone the repo

```bash
git clone https://github.com/Besjan547/movie-industry-analysis.git
cd movie-industry-analysis
```

### 2. Download the dataset

From the root of the repo:

```bash
curl --create-dirs -L -o data/movies.csv https://raw.githubusercontent.com/danielgrijalva/movie-stats/7c6a562377ab5c91bb80c405be50a0494ae8e582/movies.csv
```

This saves the 1.3 MB dataset as `data/movies.csv`, which the notebook reads and git ignores. It's the same data as the [Kaggle dataset](https://www.kaggle.com/datasets/danielgrijalvas/movies), taken from the author's [GitHub repo](https://github.com/danielgrijalva/movie-stats) so you don't need a Kaggle account. In Windows PowerShell, type `curl.exe` instead of `curl`.

### 3. Install the dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

This creates a virtual environment in `.venv` and installs the libraries from `requirements.txt` into it. On Windows, use `python` instead of `python3` and `.venv\Scripts\activate` instead of the `source` line.

### 4. Open the notebook

```bash
jupyter lab movie-industry-analysis.ipynb
```

JupyterLab opens the notebook in your browser at [localhost:8888](http://localhost:8888), already signed in. Choose Run > Run All Cells to run the analysis from the top.

### Run it from the command line

To run every cell without opening Jupyter and save the results into the notebook, run this from the root of the repo with the virtual environment active:

```bash
jupyter nbconvert --execute --inplace movie-industry-analysis.ipynb
```

## License

This project is licensed under the [MIT License](LICENSE).
