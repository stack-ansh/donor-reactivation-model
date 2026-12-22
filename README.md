# Re-activating inactive donors

**Which inactive donors should a charity write to, so that the campaign makes money?**

A gradient boosting model ranks donors by their chance of giving €30 or more. It was trained on a 2018 campaign and tested on a 2019 campaign it had never seen.

| Back-test on the 2019 campaign, €0.80 per letter | Letters | Profit |
|---|---|---|
| Write to everyone | 25,645 | −€1,900 |
| **Write to the model's top 30%** | **7,694** | **+€7,344** |

![Profit by share of donors contacted](images/profit_curve.png)

## The problem

Only 0.85% of the donors contacted in 2019 gave €30 or more. At €0.80 per letter, writing to everyone loses money, and so does writing to a random selection.

## Data

44,691 donors, 216,594 gifts (2000–2020) and 367 campaigns. The data is private and is not in this repository. See [data/README.md](data/README.md).

| Role | Campaign | Donors | Gave €30 or more |
|---|---|---|---|
| Train | September 2018 | 34,888 | 2.74% |
| Test | June 2019 | 25,645 | 0.85% |
| Score | February 2020 | 26,522 | not known yet |

## Method

1. **Features:** 17 variables on gift history (recency, frequency, amounts), age, gender, language and region. Only gifts dated before each campaign's mailing date are used.
2. **Models:** four algorithms, tuned with 5-fold cross-validation on 2018 only.
3. **Test:** AUC, lift and cumulative gains on the 2019 campaign.
4. **Business case:** real 2019 donations minus mailing cost, at each mailing size.

## Results

| Model | Cross-validated AUC (2018) | Test AUC (2019) |
|---|---|---|
| **Gradient boosting** | 0.991 | **0.783** |
| Random forest | 0.974 | 0.739 |
| Decision tree | 0.942 | 0.696 |
| Logistic regression | 0.743 | 0.632 |

- The top 10% of donors respond 4.1 times more often than average.
- Writing to 30% of donors reaches 71% of those who gave €30 or more.
- At the actual 2019 cost of €0.55 per letter, writing to the top 40% would have made €9,483 instead of €4,511, with 15,387 fewer letters.

![Response, lift and gains](images/lift_and_gains.png)

## Limits

- **Large gap between 2018 and 2019 scores.** Tree models reach 0.99 in cross-validation and 0.78 on the new campaign. They appear to learn exact gift amounts typical of 2018 responders. The 2019 figure is the one to trust.
- **The profit is probably optimistic.** The best mailing size was chosen on the same 2019 campaign used to measure profit. It needs confirming on another campaign.
- **One test campaign, 217 responders.** Results could differ on the next one.
- **Gender and age are used as features.** A charity should decide whether that is acceptable before using the model.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in order from the `notebooks` folder. They need the private data files.

| Notebook | Content |
|---|---|
| `02_target_features_basetables` | Target, features, train, test and scoring tables |
| `03_modeling_evaluation` | Model comparison, evaluation, business case |
| `04_scoring_profiling` | Scoring of the 2020 campaign, donor profile |

Notebook 01 (data cleaning) is not included yet.

## Team

Group project, IÉSEG School of Management, 2026: Matteo Julvez, Mrudula Karanam, Ansh Arora, Grace Papana Abeyinye.

**My part (Ansh Arora):** model evaluation (AUC, lift, cumulative gains) and the business case that set the 30% cut-off.
