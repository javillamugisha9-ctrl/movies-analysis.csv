# movies-analysis.csv
my movies data
Title,Genre,Rating,Year
Avengers,Action,9.0,2019
Titanic,Romance,8.5,1997
Black Panther,Action,8.8,2018
Queen of Katwe,Drama,8.2,2016
Coming to America,Comedy,7.5,1988
import pandas as pd

df = pd.read_csv("data.csv")

print("Total movies:", len(df))
print("Average Rating:", df["Rating"].mean())
print("Highest Rating:", df["Rating"].max())
print("Lowest Rating:", df["Rating"].min())

top = df.loc[df["Rating"].idxmax()]
print("Top Movie:", top["Title"], "-", top["Genre"])

print("\nMovies by Genre:")
print(df["Genre"].value_counts())
# Movies Analysis

This project analyzes movies using Python and Pandas.

## Files
- data.csv - movie data
- main.py - analysis code

## What it does
- Counts total movies
- Finds average rating
- Finds highest and lowest rating
- Shows top movie
- Counts movies by genre

## How to run
python main.py
