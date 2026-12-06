# Task 4: Synthesize the bookings

- **Name:** Lulwa Mohamed
- **ID:** 58-8691
- **Course:** CSEN1095 Data Engineering, W26

`task4.ipynb` learns a small model from the real bookings (the seed data) and generates fake bookings from it with numpy, pandas and Plotly. The number of bookings per day is a Poisson draw, and every random draw comes from one generator, `np.random.default_rng(42)`. The notebook is saved with its outputs and runs top to bottom.

## Files

- `task4.ipynb`: the notebook
- `bookings.csv`: the seed data, unchanged
- `requirements.txt`: the packages (Python 3.12)

## Run it

```bash
python3.12 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `task4.ipynb`, select the `.venv` kernel and run all cells.
