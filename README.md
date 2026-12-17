# Chasing the 4.9: What Sets Top-Rated Airbnbs Apart
Listing characteristics and top ratings in Toronto, Vancouver, and Ottawa.

STAT 429 individual poster project, University of Calgary, Fall 2026

Inspired by past trips to **Toronto, Vancouver, and Ottawa,** this project investigates what makes a Canadian Airbnb listing truly "excellent". Using Inside Airbnb data for listings with at least 10 reviews, I apply **logistic regression** to identify which host and property characteristics increase the odds of earning a **4.9+ overall rating** - and test whether those drivers differ across the three cities.

### Research Questions:

1. Among established listings (10+ reviews) in Toronto, Vancouver, and Ottawa, which characteristics (nightly price, room type, capacity, superhost status, host listing count) are associated with the odds of an overall rating of 4.9 or higher?
2. Does the association between nightly price and the odds of a 4.9+ rating differ across Toronto, Vancouver, and Ottawa?

### Data Sources:

This project uses publicly available short-term rental data from [Inside Airbnb](https://insideairbnb.com), licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org).

- **Toronto:** Inside Airbnb (2026). *Toronto listings*, 16 September, 2026. Retrieved November 20 2026 from https://insideairbnb.com
- **Vancouver:** Inside Airbnb (2026). *Vancouver listings*, 17 September, 2026. Retrieved November 20, 2026 from https://insideairbnb.com
- **Ottawa:** Inside Airbnb (2026). *Ottawa listings*, 19 September, 2026. Retrieved November 20, 2026 from https://insideairbnb.com

### Variables:

| Variable | Role | Definition |
|---|---|---|
| `excellent` | Outcome | 1 if overall rating ≥ 4.9, else 0 |
| `log_price` | Predictor | Natural log of the nightly price (CAD), after parsing `"$1,234.00"` to a number |
| `room_type` | Predictor | Entire home/apt, private room, shared room, hotel room |
| `accommodates` | Predictor | Maximum number of guests |
| `superhost` | Predictor | Host has Superhost status |
| `multi_host` | Predictor | Host has more than 1 listing in the city snapshot |
| `city` | Predictor | Toronto (reference), Vancouver, Ottawa |
| `rating` | Used for outcome / plots | Overall rating, 0-5 scale |
| `n_reviews` | Inclusion filter | Total number of reviews |

`instant_books` and `host_years` were considered but not used - host tenure could not be recovered from the following snapshots.

### Repository Structure:

```
airbnb-proj/
├── R/                              numbered analysis scripts
├── data/
│   ├── raw/                        downloaded snapshots (git-ignored)
│   └── processed/                  cleaned data and fitted model (git-ignored)
├── output/
│   ├── figures/                    PNGs used on the poster
│   └── tables/                     odds-ratio table
├── .gitignore                      files/folders to be ignored
├── AI_USE.md                       log of AI assistance
├── README.md                       plain-text guide (YOU ARE HERE)
├── airbnb-poster.Rproj             project config. file
└── bnb_excellence_poster.pdf       final poster
```

### Workflow:

Requires R and Rstudio.

1. Open `airbnb-poster.Rproj` in RStudio (scripts assume project root is the working directory)
2. `01_download.R` downloads the three `listings.csv.gz` files into `data/raw`.
3. `02_clean.R` builds the analysis dataset (`data/processed/listings_clean.rds` and `.csv`)
4. `03_explore.R` saves the rating-distribution and excellent-vs-price figures.
5. `04_model.R` fits the models, saves `odds_ratios.csv` and the forest plot, and saves `model.rds` with the train/test split.
6. `05_diagnostics.R` saves the ROC and calibration figures and prints AUC and other diagnostics.

Run the following files in numbered order. Packages are installed automatically by `00_packages.R` if missing.
Figures go to `output/figures/` and the odds-ratio table to `output/tables/`.

### Key Findings

Estimates are odds ratios (OR) with 95% profile-likelihood confidence intervals (CI), obtained from the final model fit on the 70% training set. The full table is in `output/tables/odds-ratios.csv`.

| Term | OR | 95CI | Reading |
|---|---|---|---|
| Superhost | 2.84 | 2.60-3.11 | About 3x the odds of a 4.9+ rating |
| Multi-listing host | 0.60 | 0.55-0.67 | About 40% lower odds |
| Accommodates (+1 guest) | 0.91 | 0.89-0.94 | About 9% lower odds per extra guest |
| Private room (vs entire home) | 0.99 | 0.88-1.12 | No clear difference |
| log(price), Toronto | 1.45 | 1.33-1.59 | Higher price, higher odds |
| log(price), Vancouver | 1.81 | 1.54-2.12 | Steepest of the three |
| log(price), Ottawa | 1.42 | 1.16-1.75 | Similar to Toronto |

- **RQ1** : Superhost status, multi-listing hosts, and capacity are clearly associated with 4.9+ ratings while private vs entire homes show no clear difference.
- **RQ2** : Higher price is associated with higher odds in all three cities - most prevalent in Vancouver with an interval that overlaps the other two.
- **Modest Prediction.** Held-out AUC of 0.670 against 0.673 on the training set - listing characteristics alone seperate top-rated listings poorly. 

### Limitations:

- **Same-host listings are not independent.** Hosts could have multiple listings meaning not all entries were independent.
- **Establisthed listings only.** 10+ review threshhold rules out new/rarely booked listings.
- **Singular snapshot.** Prices reflect a single point in time.
- **Toronto dominant dataset.** Less precision for other cities so modest city difference is difficult to detect.
- **Superhost overlaps with outcome.** The status and rating threshold are intuitive of eachother hence the variable is more of a marker rather a driver. 

### Moving Forward:

- Handle by host clustering.
- Refit the model with a more relaxed review cutoff to see whether the odds ratio still holds.
- Addition of later snapshots/repeat across seasons.
- Adjust the weighting of city samples within the dataset.
- Explore ratings of hosts before vs after receiving Superhost status.

### Acknowledgements:

- Data from [Inside Airbnb](https://insideairbnb.com/), used under CC BY 4.0.
- Sun, B. (2026). STAT 429 lecture notes. University of Calgary.
- AI assistance as disclosed in [AI_USE.md](AI_USE.md).
