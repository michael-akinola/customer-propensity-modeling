# Customer spending classification in Python

How well can age, annual income and encoded gender identify customers with high spending scores? This notebook compares four scikit-learn classifiers on [200 mall customer records](Mall_Customers.csv).

[View the notebook and saved results](Classification%20of%20Customers%20for%20Marketing%20Promo%20using%20four%20ML%20Algorithms%20-%20Python.ipynb)

## Results on the 40-customer test set

The linear support vector classifier correctly classified 29 of 40 customers and identified 15 of the 20 high scorers. Logistic regression identified 13. Each additional correct prediction changes accuracy by 2.5 percentage points, so the ranking may change with a different split.

| Model | Accuracy | High scorers identified | High-class recall |
| --- | ---: | ---: | ---: |
| Linear support vector classifier | 72.5% | 15 of 20 | 75% |
| Logistic regression | 67.5% | 13 of 20 | 65% |
| Random forest | 65.0% | 13 of 20 | 65% |
| Decision tree | 60.0% | 10 of 20 | 50% |

These figures come from the saved notebook output. Recall measures how many actual high scorers the model finds. The dataset contains no promotion response or purchase uplift measurements, so these results cannot establish campaign effectiveness.

## How the analysis works

- The notebook uses customer ID as the index and converts spending scores into a binary target. Scores above 50 are high (97 records). Scores of 50 or below are low (103 records).
- The model inputs exclude the original spending score and customer ID.
- A random 80/20 split with `random_state=23` assigns 160 customers to training and 40 to testing. All four models use the same split.

## Run locally

From the repository root, create a virtual environment with `python -m venv .venv`. Activate it using `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS or Linux. Then run the following commands.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the linked notebook in JupyterLab, select the environment’s Python kernel and run the cells in order. Keep the CSV beside the notebook. The [dependencies](requirements.txt) are unpinned, so a new environment may produce different results.

## Comparison with the R project

The [companion R analysis](https://github.com/michael-akinola/customer-propensity-modeling-r-analysis) uses the same CSV but assigns the five customers scoring exactly 50 to the high class. It also tests on the last 60 rows. A direct model comparison requires a shared target definition and identical test records.

## Credits and license

The original README also links to [eniola-oladele on GitHub](https://github.com/eniola-oladele). See the [MIT license](LICENSE).
