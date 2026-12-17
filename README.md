# FullTime

Public site: https://fulltime-3xz5zw.freebuff.site

FullTime shows football results, upcoming fixtures with standings, tactical team reads and automatic match predictions.

## Prediction model

The model reads each team's last 6 matches. It uses:

- **80% highlight and tactical reads**: shots, shots on target, expected-goals proxy, possession, pass accuracy, saves, tackles, fouls, cards, set-piece pressure, and goal-timeline reads (late goals, responses, equalisers, leads kept or lost).
- **20% results and venue form**: goals scored and conceded, recent form, and home/away splits.

It outputs 1X2, BTTS, over/under 2.5 and correct score probabilities. The engine skips fixtures when Goalsarea has no usable history instead of guessing.

## Free automatic updates

The GitHub Actions workflow in `.github/workflows/update-data.yml` runs every 6 hours and on manual dispatch. It:

1. Downloads the prediction engine bundle from the public site.
2. Refreshes upcoming fixtures, results and predictions.
3. Pushes the JSON snapshot to the `data` branch.

The Freebuff Sites Worker serves the site and reads the saved JSON from the `data` branch. No card or paid server is needed.

## Limits of the static site

The free static site runs results, upcoming fixtures, standings and automatic predictions. Live match detail pages and the highlight-video AI tracker need the full Node server with ffmpeg and ONNX Runtime; those features stay in the local FullTime app.
