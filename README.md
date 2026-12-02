# Task 4: Synthesize the bookings

CSEN1095 Data Engineering, W26.

| | |
|---|---|
| **Name** | Abdelrahman Anbar |
| **ID** | 58-7433 |

The student clubs want to test a new booking system without exposing real student data. This task builds a small **data synthesis model**. It learns from the 259 real bookings in `bookings.csv` and generates new bookings that look like them. Every random draw comes from one seeded `numpy` generator, so the same seed always produces the same dataset.

## Contents

| File | What it is |
|---|---|
| [`task4.ipynb`](task4.ipynb) | The notebook: the model, the generator, the checks, the charts and the answers to Q1–Q5 |
| [`bookings.csv`](bookings.csv) | The seed data: 259 real bookings made between 25 Sep and 24 Nov 2026 (61 days) |
| [`requirements.txt`](requirements.txt) | Pinned Python packages (numpy, pandas, plotly, ipykernel, nbformat) |

## Run it

You need Python 3.12. Run these commands in this folder:

```bash
uv venv --python 3.12 --seed          # or: python3.12 -m venv .venv
source .venv/bin/activate             # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `task4.ipynb`, select `.venv` as the kernel, and choose **Run All**. The notebook's Setup cell also installs `requirements.txt`, so you can skip the `pip install` step.

## The model

The model synthesizes only four columns: `booked_at`, `event_club`, `total` and `status`. Each row also gets a new id. No student names, student IDs or real booking IDs reach the output.

1. **How many bookings each day:** a Poisson draw with mean `LAMBDA`, the real average number of bookings per day.
2. **For each booking:**
   - the **club** is drawn according to its real share of bookings (`CLUB_SHARE`);
   - the **total** is resampled from that club's real totals (`TOTALS`), because prices differ a lot between clubs;
   - the **status** is `cancelled` with probability `CANCEL_RATE` and `confirmed` otherwise;
   - the **time** is a random minute within the day.
3. The rows are sorted by time and given new ids: `SYN-0001`, `SYN-0002`, ...

`synthesize(seed)` returns one synthetic copy of the data. It covers the same 61 days and has the same columns as the real data.

## Results

| Question | Result |
|---|---|
| **Q1** Learn the model | `LAMBDA` = 4.25 bookings/day, `CANCEL_RATE` = 9.7%, biggest club: Music with 27.8% |
| **Q2** Generator | `synthesize(42)` makes 249 bookings. The expected count is 259 ± about 16. |
| **Q3** Seed | Seed 42 run twice gives identical DataFrames. Seed 43 gives a different one with 259 bookings. |
| **Q4** Scorecard | All 8 of 8 facts are within tolerance. The largest gaps are the mean total (113.1 vs 120.8 EGP) and the Robotics share (16.5% vs 19.3%). |
| **Q5** Variance ÷ mean | Real data: 1.69. 100 synthetic runs: mean 1.00, maximum 1.52. None is as uneven as the real data. |

### What the model misses

The synthetic data matches the real averages, but not how the real bookings vary over time. The real bookings build up to a peak in late October. The synthetic bookings stay flat around the mean.

The cause is in the data. Each event takes bookings only during the few weeks before it, and these booking windows overlap. On days when 1 event is open for booking, the average is 2.0 bookings. On days when 4 events are open, it is 6.6 (correlation 0.60). A single constant `LAMBDA` cannot reproduce this. A better model would vary the daily rate with the number of events open for booking.
