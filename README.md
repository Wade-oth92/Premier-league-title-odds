# Premier League Title Odds (Elo + Monte Carlo)

Forecast final points distributions and title odds for the 2025/26 Premier League season using:

- Elo ratings inferred from completed matches
- Explicit draw modeling
- Monte Carlo simulation of remaining fixtures

## Methods (MVP)

1. Clean match results into a canonical schema (home, away, result, date)
2. Infer team strength via Elo (home advantage included)
3. Convert Elo differences to win/draw/loss probabilities
4. Simulate the remaining season N times to estimate:
   - title odds
   - expected final points
   - uncertainty bands (P10–P90)

## Outputs

- Title odds table (probability of finishing 1st)
- Expected final points with uncertainty
- Final points distribution for selected teams

## Key Figures

![Expected Final Points](figures/expected_points_uncertainty.png)
![Arsenal Final Points Distribution](figures/arsenal_points_distribution.png)

## How to run

### 1) Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
