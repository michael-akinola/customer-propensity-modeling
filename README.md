# Customer spending and segmentation

Can age, income and gender identify a mall's high spenders, and do its customers fall into useful groups? This Python project answers both questions using [200 customer records](Mall_Customers.csv).

**[Open the notebook with saved results](customer_spending_segmentation.ipynb)**

![Scatter chart of annual income against spending score showing five customer segments](docs/segments.png)

## Findings

**Five segments describe the customers well.** Refitting on 100 random resamples gave nearly the same groups each time.

| Segment | Customers | Median age | Mean income (thousands) | Mean spending score |
| --- | ---: | ---: | ---: | ---: |
| High income, high score | 39 | 32 | 87 | 82 |
| Low income, high score | 22 | 24 | 26 | 79 |
| Middle income, middle score | 81 | 46 | 55 | 50 |
| Low income, low score | 23 | 46 | 26 | 21 |
| High income, low score | 35 | 42 | 88 | 17 |

**How well a model finds high spenders depends on where "high" starts.** The original cutoff of 50 splits the large middle segment in half, and no model tested clearly beats a single age cutoff there. Above 60, a random forest does.

| High spender means | Always predict the majority | Age rule | Random forest |
| --- | ---: | ---: | ---: |
| Score above 50 | 51.5% | 69.3% | 68.4% |
| Score above 60 | 69.0% | 71.5% | 82.5% |

Figures are mean accuracy from 5-fold cross-validation repeated 10 times. An earlier version of this project reported 72.5% for a linear support vector machine, based on one test set of 40 customers. Across 200 random test sets, that model's accuracy ranged from 50% to 85%.

## Limits

- The data does not record who received or responded to a promotion. This is not a propensity model and cannot show whether a campaign would work.
- The cutoff of 60 was examined after seeing the data, so that result needs confirming on new customers.
- The dataset is small and does not explain how the spending score was calculated.

## Run it on your computer

### Windows, with VS Code and Miniconda

1. Install the **Python** and **Jupyter** extensions in VS Code.
2. Get the files. With [Git](https://git-scm.com/download/win) installed, press `Ctrl+Shift+P` in VS Code, run **Git: Clone** and paste this repository's link. Without Git, choose **Code > Download ZIP** on GitHub, extract it and open the folder in VS Code.
3. Open **Anaconda Prompt** from the Start menu, go to the project folder and create the environment:

   ```sh
   cd path\to\the\project
   conda env create -f environment.yml
   ```

4. In VS Code, open `customer_spending_segmentation.ipynb`, click **Select Kernel** at the top right, then **Python Environments**, and pick `customer-spending-segmentation`. If it is missing, restart VS Code.
5. Click **Run All**. It takes about two minutes on a 4-core machine.

### macOS or Linux, or without conda

This needs Python 3.12.

```sh
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m jupyter lab customer_spending_segmentation.ipynb
```

Package versions are pinned in [environment.yml](environment.yml) and [requirements.txt](requirements.txt). GitHub Actions runs the whole notebook on Windows and Linux for every pull request.

## Related work

The [companion R analysis](https://github.com/michael-akinola/customer-propensity-modeling-r-analysis) uses the same data but counts a score of exactly 50 as high and tests on the last 60 rows, so its results are not directly comparable.

## Credits and license

The original README also links to [eniola-oladele on GitHub](https://github.com/eniola-oladele). See the [MIT license](LICENSE).
