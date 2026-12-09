# Titanic EDA (Project 1)

Exploratory data analysis on the Titanic dataset using pandas.

## Questions
1. Did women survive more than men?
2. Did ticket class matter?
3. Was age related to survival?

## Files
- `titanic_eda.ipynb` - the notebook (all code and notes)
- `titanic_eda.html` - same notebook exported as HTML
- `titanic.csv` - copy of the dataset

## How to run
```
pip install jupyter pandas matplotlib seaborn
jupyter notebook titanic_eda.ipynb
```
Then click Kernel -> Restart and Run All.

## What I did
- Looked at the data with shape, head, info and describe
- Filled missing age with the median of the same class and sex
- Dropped the deck column (about 77% empty)
- Filled embarked with the most common value
- Checked duplicates (118 rows, kept them because there is no passenger ID)
- Grouped survival rate by sex, class and age band

## Findings
- Women survived about 74%, men about 19%
- 1st class about 63%, 2nd about 47%, 3rd about 24%
- Children about 58%, adults about 36%, seniors about 23%

## Screenshots
Add your screenshots of the notebook output here.
