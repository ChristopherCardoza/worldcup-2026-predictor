# World Cup 2026 Predictor

A personal project for simulating the 2026 FIFA World Cup, built because I am a huge soccer fan and wanted a way to play the tournament out before (and while) it happened.

The 2026 World Cup is the first with 48 teams, 12 groups, and a round of 32. For fans following the draw and the group stage, that format is a lot to hold in your head: who finishes first, which third-place teams sneak through, and who actually lifts the trophy. This app lets you run that whole path as a simulation. Each match is decided by a model trained on international results, then turned into a scoreline, so two runs of the same draw can produce two different tournaments.

## What it does

- Seeds the official 2026 field: 48 teams in groups A through L, with flags and fixtures.
- Simulates the group stage one matchday at a time (three matchdays). Standings update with wins, draws, losses, goals, and points.
- Advances the top two from each group plus the eight best third-place teams into a round of 32, using the 2026 bracket rules.
- Plays the rest of the tournament on through the round of 16, quarterfinals, semifinals, third-place match, and final, and records a champion.
- Saves every simulation run, so you can start over and see a different outcome.
- Exports a finished run as a simple HTML summary of the groups, knockout scores, and champion.

The Blazor home page is the group-stage board: one button steps through matchdays and refreshes the table. Knockout simulation and the HTML export are available on the API.

## How a match is decided

Win probabilities come from a random forest trained on international matches. For each fixture the model looks at:

- venue (home, away, or neutral)
- the opponent
- the day of the week
- the teams' head-to-head win rate
- recent scoring and conceding form (rolling goals for and against)

The trained model is loaded from Hugging Face (`ChristopherCardoza/world-cup-simulator`). Group matches can end in a draw. Knockout matches are played to a winner. The API then samples a scoreline that matches that result.

## How it is built

Three pieces talk to each other:

| Piece | Role |
| --- | --- |
| **Blazor web app** (`frontend/WorldCupPredictor.Web`) | The group-stage board fans click through. .NET 10. |
| **ASP.NET Core API** (`backend/WorldCupPredictor.API`) | Runs simulations, stores results in SQLite, and builds the bracket. |
| **FastAPI service** (`App_Architecture/ml-service`) | Serves the match model: `POST /predict` returns a win probability. |

Training notebooks and the international-match data prep live in `PythonNotebooks_CSV_Files`.

## Why I built it

I made this for fun, on my own time, as someone who follows the World Cup closely. The point was to combine that interest with a full small system: a model, an API, a database, and a UI you can actually click. It is a simulator for curiosity, the kind of thing you run with friends to argue about whether your team escapes the group.