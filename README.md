# Market Reaction of Nifty Bank Stocks to RBI Repo Rate Decisions

An event study of how Indian bank stocks respond to Reserve Bank of India (RBI) Monetary Policy Committee (MPC) announcements, and whether abnormal volatility persists afterwards.

Author: Sharvi Chaudhari, B.Tech 2nd year, National Institute of Technology Karnataka, Surathkal | sharvikamlakarchaudhari.251ds029@nitk.edu.in | [GitHub](https://github.com/chaudharisharvi03-cloud)
Summary write-up: [`summary.pdf`](summary.pdf)

## Research question

How quickly do Indian banking stocks price in RBI repo rate decisions, and does abnormal volatility persist after the announcement?

## Main findings

- **No statistically significant average reaction.** Across 48 MPC announcements (February 2019 to October 2026), mean cumulative abnormal returns of Nifty Bank stocks are close to zero in every window tested (p-values 0.34 to 0.93).
- **No sign of drift or reversal** after announcement day.
- **Rate change size.** Regressing CAR[0,+1] on the signed repo rate change gives a slope of -0.0034% per basis point (p = 0.60, n = 48).
- **Volatility.** On announcement day, standardized squared abnormal returns were 1.20 times normal (95% CI 0.83 to 1.56, which includes 1). Over days +1 to +10 the average was 1.01, so there is no evidence that abnormal volatility persists. The 10 days before the announcement averaged 1.45, but the daily confidence intervals are wide and include 1, so I do not treat this as a reliable pre-announcement effect.
- **What this does and does not show.** The confidence intervals are wide, so effects of a few tenths of a percent cannot be ruled out. A null average also does not show that markets price news instantly. See [Limitations](#limitations).

## Data

| Item | Detail |
|---|---|
| Events | 49 MPC announcement dates, February 2019 to December 2026, in `data/rbi_events.csv` |
| Event dates and rates | Checked against the RBI's MPC resolutions (rbi.org.in) |
| Stocks | HDFCBANK, ICICIBANK, SBIN, KOTAKBANK, AXISBANK, INDUSINDBK, BANKBARODA, PNB, FEDERALBNK, IDFCFIRSTB (`.NS` tickers) |
| Market proxy | Nifty 50 (`^NSEI`) |
| Prices | Daily, from Yahoo Finance through `yfinance`, downloaded when the notebook runs |

**Sample used.** 48 of the 49 events. The meeting of 4 December 2026 is excluded for now, because ten trading days after the announcement are not yet available. Rerun after about 18 December 2026 to include it.

## Method

The design follows the standard event study of MacKinlay (1997).

1. **Market model.** For each bank and event, fit stock return = alpha + beta x Nifty 50 return on trading days -250 to -30 before the announcement. Banks with fewer than 120 usable days in that window are skipped for that event.
2. **Abnormal return (AR).** Actual return minus the model's expected return, for days -10 to +10 around announcement day (day 0).
3. **Aggregation.** Average ARs across banks within each event, then across events. Events are treated as the independent observations, because banks react to the same announcement.
4. **Inference.** Cumulative abnormal returns (CAR) over several windows. One-sample t-tests across events, with 95% confidence bands from the t-distribution.
5. **Volatility.** Each AR is divided by the bank's residual standard deviation from the estimation window and squared. A value of 1 means normal volatility. Post-event windows are compared with 1 and with the pre-event average.

Returns are simple daily returns (`pct_change`).

## Results

All 48 events. Mean CAR in percent, p-value from a t-test across events.

| Window | Mean CAR (%) | p-value |
|---|---|---|
| [-10, -1] | -0.10 | 0.81 |
| [-1, +1] | 0.06 | 0.75 |
| [0, 0] | 0.11 | 0.35 |
| [0, +1] | 0.14 | 0.34 |
| [0, +5] | 0.23 | 0.44 |
| [0, +10] | 0.15 | 0.74 |
| [+1, +10] | 0.04 | 0.93 |

The full tables are in `results/`.

**Subsamples.**

- **Cuts (11 events):** no window is significant (all p > 0.5). Mean CAR[0,+1] is +0.11% (p = 0.80).
- **Hikes (7 events):** point estimates are larger and positive at announcement (CAR[0,+1] = +0.44%, CAR[0,+5] = +0.78%), but none is significant (all p > 0.26). Seven events is too few to conclude anything.
- **Without the 2020 COVID-era meetings (46 events):** results are unchanged. No window has a p-value below 0.26.

**Poll-based surprise (5 events).** For the five events with a sourced poll median, I compared CAR[0,+1] with the surprise (actual change minus poll median, in bps). Details are in `results/poll_surprise.csv` and `results/figure_surprise.png`.

| Event | Surprise (bps) | CAR[0,+1] (%) |
|---|---|---|
| 2019-08-07 | -10 | -1.53 |
| 2019-12-05 | +25 | -2.17 |
| 2023-04-06 | -25 | -1.03 |
| 2025-06-06 | -25 | +1.69 |
| 2026-10-07 | 0 | +1.88 |

The reactions vary in sign and size with no clear pattern. The two events with the same surprise (-25 bps, April 2023 and June 2025) had opposite reactions. A line fitted through the five points has a slope of -0.037% per bp (p = 0.50), which with five events says almost nothing. I treat this as descriptive only, and a larger set of poll medians is the next step.

Figure: `results/figure_event_study.png` shows the average abnormal return, the cumulative average abnormal return and the volatility measure with 95% bands.

## Event list and the "unexpected" flag

`data/rbi_events.csv` has one row per MPC announcement: `date`, `change_bps`, `repo_after`, `unexpected`.

- `unexpected = 1` when the actual repo rate decision differed from the median forecast in a pre-meeting poll of economists. The poll and source for each such event are in `data/poll_sources.csv`.
- `unexpected = 0` means the event was **not individually checked against a poll**. It does not mean the decision was confirmed as expected.
- `unexpected` is **blank** when no poll source was found (6 August 2020 and 4 December 2026), and for three off-schedule meetings that had no poll (27 March 2020, 22 May 2020, 4 May 2022).

Four events are flagged:

| Date | Poll median | Actual | Source |
|---|---|---|---|
| 2019-08-07 | 25 bps cut | 35 bps cut | Reuters poll, July 2019 |
| 2019-12-05 | 25 bps cut | hold | Newspaper economist poll (a single, weak source) |
| 2023-04-06 | 25 bps hike | hold | Reuters poll, April 2023 |
| 2025-06-06 | 25 bps cut | 50 bps cut | Reuters poll, May 2025 |

The October 2026 hike (25 bps) was expected by the polls and is not flagged.

Four flagged events are too few for a statistical comparison, so I describe them as cases and do not test them. For reference, their average CAR[-1,+1] was -1.16% (p = 0.19, n = 4).

## Limitations

- **Low power.** 48 events, about two thirds of them holds that should move prices little.
- **Pooled average.** Cuts, hikes and holds are averaged together, which can hide opposite-signed responses.
- **Surprise is only partly measured.** Poll-based surprise is available for five events. A full poll-based surprise series, covering more events, is the main next step.
- **Stance and communication.** Several meetings changed the stance or signalled future moves with no change in the repo rate, which `change_bps` cannot capture.
- **Overlapping news.** Some events coincide with major global news, such as the 2020 COVID shock, the 2022 inflation period and the 2026 West Asia conflict.
- **Daily data.** Daily returns cannot show how fast prices adjust within the announcement day.
- **Market proxy.** Nifty 50 contains several of the banks studied.
- **Overlapping windows.** Meetings are about 42 trading days apart, so each estimation window contains earlier announcement days.
- **Data.** Yahoo Finance data can contain gaps or revisions, and results may change slightly when the notebook is rerun.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook rbi_event_study.ipynb
```

Run all cells from the top ("Restart kernel and run all"). The notebook downloads prices from Yahoo Finance, so it needs an internet connection. Outputs are written to `results/`.

## Repository structure

```
rbi-event-study/
├── README.md
├── requirements.txt
├── rbi_event_study.ipynb
├── data/
│   ├── rbi_events.csv
│   └── poll_sources.csv
├── results/
│   ├── car_table.csv
│   ├── car_table_without_covid.csv
│   ├── car_by_event.csv
│   ├── aar_by_day.csv
│   ├── subgroup_cuts.csv
│   ├── subgroup_hikes.csv
│   ├── subgroup_expected.csv
│   ├── subgroup_unexpected.csv
│   └── figure_event_study.png
└── summary.pdf
```

## Next steps

1. Build a full poll-based surprise series (actual change minus median forecast) and regress CAR on it.
2. Use intraday data around the announcement to measure the speed of adjustment.
3. Add a non-parametric check (Wilcoxon or bootstrap) and an alternative market index.

## References

- MacKinlay, A. C. (1997). Event Studies in Economics and Finance. *Journal of Economic Literature*, 35(1), 13-39.
- Reserve Bank of India. Resolutions of the Monetary Policy Committee, 2019 to 2026. rbi.org.in.
