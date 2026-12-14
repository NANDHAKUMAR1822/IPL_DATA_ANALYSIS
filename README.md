# IPL Cricket Analysis and Prediction System

## Project Description

This project explores Indian Premier League (IPL) cricket data using
Python. It analyses match results and ball-by-ball deliveries to
identify team and player performance trends, visualize important
statistics, and predict match winners using machine learning.

## Features

-   Season-wise IPL winners and championship counts
-   Super Over analysis
-   Umpire appearance trends
-   Team-versus-team comparisons and overall team performance
-   First- and second-innings score distributions
-   Identification of high-scoring innings (200+ runs)
-   Batsman statistics, strike rates, and player comparisons
-   Season-wise Orange Cap analysis
-   Bowler statistics and Purple Cap analysis
-   Bowler-versus-batsman dismissal analysis
-   Bowling wickets and economy-rate comparisons
-   IPL match-winner prediction using Logistic Regression and Random
    Forest
-   Model accuracy comparison and sample winner prediction

## Technologies Used

-   Python
-   Jupyter Notebook
-   NumPy
-   Pandas
-   Matplotlib
-   Seaborn
-   Plotly
-   Scikit-learn

## Dataset Requirements

The notebook expects these two CSV files in the same folder as the
notebook: - `matches.csv` --- match-level information such as season,
teams, venue, toss result, and winner. - `deliveries.csv` ---
ball-by-ball information such as batsman, bowler, runs, and dismissals.

## Installation

Install the required Python libraries:

``` bash
pip install numpy pandas matplotlib seaborn plotly scikit-learn jupyter
```

## How to Run

1.  Download or clone this project.

2.  Place `matches.csv` and `deliveries.csv` in the project folder,
    alongside `ipl_analysis.ipynb`.

3.  Open a terminal in that folder and start Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

4.  Open `ipl_analysis.ipynb`.

5.  Run the notebook cells in order, from top to bottom.

## Machine Learning

The project uses the following classification algorithms to predict the
match winner: - **Logistic Regression** - **Random Forest Classifier**

The notebook prepares the selected match features, encodes categorical
values, splits the data into training and testing sets, trains both
models, and compares their accuracy and classification reports.

## Project Structure

``` text
IPL-Cricket-Analysis/
├── ipl_analysis.ipynb
├── matches.csv
├── deliveries.csv
└── README.md
```

## Notes

-   The CSV datasets are required to execute the notebook; they are not
    embedded in the notebook.
-   Run all cells in sequence because later analysis and prediction
    sections use dataframes and models created earlier.
-   Model predictions are estimates based on the historical data and
    selected input features; they are not guaranteed match outcomes.
