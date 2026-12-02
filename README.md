# Task 4: Synthesize the bookings

CSEN1095 Data Engineering, W26.

- Name: Abdelrahman Anbar
- ID: 58-7433

`task4.ipynb` learns a small synthesis model from `bookings.csv` (259 real bookings over 61 days): a Poisson number of bookings per day, then a club, total and status for each one, all from one seeded `numpy` generator.

## Run it

```bash
uv venv --python 3.12 --seed
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `task4.ipynb` with `.venv` as the kernel and run all cells.
