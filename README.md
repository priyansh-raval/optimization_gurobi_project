# Store selection for pickup and returns

[Travel-time report](src/report/ORIE5380_Project_Report_1.pdf) · [Predicted-usage report](src/report/ORIE5380_Project_Report_2.pdf) · [Travel-time notebook](src/opt_proj/ORIE5380_Project_Notebook.ipynb) · [Predicted-usage notebook](src/opt_proj/ORIE5380_Project_Notebook_Part2.ipynb)

We select a subset of 36 stores for a pickup-and-return pilot serving 3,000 customers in New York City. Four integer optimization models compare average travel time, worst-case travel time, travel time per expected user and expected usage.

We recommend the expected-travel-time model with five stores. It selects stores that are convenient for customers likely to use the service, while the expected-usage model relies on store-specific predictions whose reliability remains uncertain.

## Models

Let `t[i,j]` be travel time in minutes from customer i to store j. The binary variable `y[j]` selects a store, and `x[i,j]` assigns a customer to a store. Every model selects exactly p stores, assigns each customer to exactly one store and allows assignments only to selected stores.

| Model | Objective | Assignment |
| --- | --- | --- |
| Mean travel time | Minimize average customer travel time | Nearest selected store |
| Worst-case travel time | Minimize the maximum customer travel time | The objective bounds every assigned trip. Reported accessibility uses each customer’s nearest selected store. |
| Expected travel time | Minimize travel time per expected user, with customer-level usage probabilities `p[i]` | Nearest selected store for customers with positive weight |
| Expected usage | Maximize the sum of customer–store usage probabilities `p[i,j]` | Selected store with the highest predicted usage probability |

The customer-level prediction tells us how likely a customer is to use the service at all, but contains no information about which store they would use. It can weight how much each customer’s travel time matters, but it cannot help rank stores by usage. Replacing `p[i,j]` with `p[i]` in the expected-usage objective makes that objective constant across feasible solutions.

The supplied OSRM matrix contains travel times in minutes. Distance cannot be recovered from time alone, so the analysis reports travel time as the available measure of customer convenience.

## Results

We solved all four models for p = 1 through 10 with a 60-second time limit per run. Every run terminated with a proven optimal solution and a 0% optimality gap.

At five stores, the mean-travel-time model offers shorter trips for most customers than the worst-case model. It reduces average travel time by 18%, from 11.28 to 9.29 minutes, but increases the longest trip from 25.4 to 31.7 minutes.

![Mean and maximum customer travel time versus the number of selected stores](src/report/figures/part1_mean_max_time.png)

The five-store comparison below sends every customer to their closest selected store, so all four selections share the same accessibility measure.

| Measure | Mean travel time | Worst-case travel time | Expected travel time | Expected usage |
| --- | ---: | ---: | ---: | ---: |
| Mean travel time (min) | 9.29 | 11.28 | 9.34 | 13.32 |
| Maximum travel time (min) | 31.7 | 25.4 | 42.5 | 43.0 |
| Customer-probability-weighted travel time (min) | 8.82 | 10.70 | 8.31 | 11.59 |
| Expected users under store-level predictions | 20.7 | 15.5 | 27.7 | 42.4 |
| Customers with travel time over 15 min | 6.3% | 22.6% | 8.9% | 37.4% |

The expected-usage model instead assigns customers to stores by their highest predicted usage probability. Under those assignments, its expected users rise from 42.4 to **52.5**, and its maximum assigned travel time rises to **46.7 minutes**. Only 56.2% of customers receive their closest selected store. Its probability-weighted travel time is **8.32 minutes per expected user**, compared with **6.50 minutes** for the expected-travel-time selection scored with the same store-level predictions.

The expected-travel-time model spreads stores across the customer base. The expected-usage model concentrates them at the stores with the highest predicted usage, even when customers must travel farther to reach them.

## Recommendation and limitations

The expected-travel-time model selects stores **5, 7, 15, 23 and 35**. Relative to the unweighted mean model, it increases mean travel time by 0.05 minutes and reduces customer-probability-weighted travel time by 0.51 minutes.

We recommend five stores because the benefits of additional locations diminish after the fifth store. Expected travel time decreases by 0.99 minutes with the fifth store, but by only 0.59 and 0.37 minutes with the sixth and seventh.

Higher predicted usage does not establish that the expected-usage selection would attract more customers in practice. Store selection depends on small differences between predicted probabilities. For the median customer, the best and second-best stores differ in probability by only 0.005. Errors of that size could change assignments and, collectively, selected stores. Validation against held-out outcomes is needed.

The expected-travel-time model still depends on the accuracy of customer-level predictions and on fixed OSRM travel-time estimates. Operating costs could justify fewer or more stores. Validated store-level predictions would also justify another comparison with the expected-usage model.

## Run the notebooks

The project uses Python 3.14, selected by [.python-version](.python-version). Dependencies are pinned in [uv.lock](uv.lock).

From the repository root:

```sh
uv sync --locked
source .venv/bin/activate
```

Open either notebook under [src/opt_proj/](src/opt_proj/) with a Jupyter-capable editor. Select `.venv/bin/python` as the kernel and execute the cells in order. The notebooks locate the included [input CSVs](src/data/) from the notebook directory, `src/` or the repository root.

For an editor that requires a registered kernel:

```sh
python -m ipykernel install --sys-prefix --name opt-project --display-name "Optimization Project (Python 3.14)"
```

The notebooks require a Gurobi license that permits the model sizes. Their license test alone uses 10,000 binary variables. Keep license files and credentials outside the repository.

## Reports and figures

The [report directory](src/report/) contains the LaTeX sources, compiled PDFs, figures and saved Part 1 results. Compile from that directory so figure paths resolve:

```sh
cd src/report
pdflatex -interaction=nonstopmode -halt-on-error ORIE5380_Project_Report_1.tex
pdflatex -interaction=nonstopmode -halt-on-error ORIE5380_Project_Report_2.tex
```

David Johnson and Priyansh Raval formulated the models. Claude and ChatGPT assisted with code implementation and report preparation, as disclosed in the reports.
