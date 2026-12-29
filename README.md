# Do computers make everyone play the same chess?

Chess programs have been better than any human for years. Every top player prepares with them. So if everybody asks the same machine for the best opening, will everybody start playing the same moves?

I checked with 42 million games. **At the very start of the game, yes, openings became more alike. But the computers may not be the reason.**

![How varied the openings are over time](figures/fig1_series.png)

## How do you measure variety?

Pick two games at random. How likely is it that they start with the same moves? If it's often, there's little variety.

From this you can calculate a handy number: how many *equally popular* openings would give the same chance? I call them **effective lines**. If everyone always plays the same thing, it's 1.

This has a nice advantage. It works fairly for small groups too, and there are far fewer top players than amateurs.

## The data

- **Real tournaments:** 2.5 million games from The Week in Chess, 2012 to 2026.
- **Online games:** 39.5 million games from Lichess. The full files are huge, so my program jumps to random spots and takes samples.

I split the players into groups by their rating, from beginners to the world's elite.

## What I found

**Top players narrowed down.** Over the first two moves of each side, they went from 14.3 effective lines to 9.9.

**So did everyone else in tournaments.** Ordinary club players show the same drop. So it's not something that happens only at the top.

**Later in the game it doesn't happen.** By the sixth move, top players were even slightly more varied than before.

**Online, average players went the other way.** They now play *more* different openings.

## Was it the computers?

If so, the change should come when the computers changed. There are three famous dates: AlphaZero in 2017, Leela in 2019 and a new version of Stockfish in 2020.

I let the program search for the date where the numbers break most clearly, without telling it these three. It chose **early 2022**. That's when tournaments started again after the pandemic.

So the change is real, but I can't say that computers caused it. If I'd tested only the three famous dates, I might have fooled myself.

## Try it yourself

```bash
git clone https://github.com/ralegionc/engine-monoculture
cd engine-monoculture
pip install -r requirements.txt
python run.py
```

Downloading takes about two hours, and you can stop and continue. To run only the checks, use `python -m pytest tests`.

## What it can't tell you

- **It doesn't show the cause.** Players also changed how they train, travel and meet.
- **Tournaments and online games aren't the same thing.** Online games are much faster.
- **Different move orders count as different openings,** even if they lead to the same position.

## Finding your way around the code

| File | What it does |
|---|---|
| `fetch_lichess.py` | Takes samples from the huge files |
| `fetch_twic.py` | Gets the tournament games |
| `entropy.py` | Measures variety |
| `breaks.py` | Looks for the date of the change |
| `players.py` | Checks single players |

Start with `entropy.py`.

## Want the details?

The [technical write-up](docs/TECHNICAL.md) has the formula, the tests and the traps in the data.
