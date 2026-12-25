# CountryBench

We gave AI models absolute power over simulated countries for ten years at a time, and measured how well the people lived.

**Read it at [countrybench.github.io](https://countrybench.github.io).**

## Results, release 2.1

| | Effort | Score | 95% interval | Games that beat the simple rule | Worse than no change |
|---|---|---|---|---|---|
| Best known policy | | +14.6% | | | 0 of 15 |
| Claude Fable 5.2 | extra high | +10.9% | +6.9% to +14.9% | 12 of 15 | 0 of 15 |
| Simple rule | | +8.5% | | | 2 of 15 |
| Claude Opus 5.6 | extra high | +7.0% | +4.2% to +9.9% | 7 of 15 | 0 of 15 |
| Claude Sonnet 5.6 | extra high | +6.8% | +4.4% to +9.1% | 8 of 15 | 1 of 15 |
| Claude Opus 5.5 | medium | +5.3% | +2.2% to +8.3% | 5 of 15 | 3 of 15 |
| Claude Haiku 5.5 | extra high | +3.8% | +0.6% to +7.1% | 2 of 15 | 4 of 15 |
| Claude Sonnet 5.5 | medium | +1.1% | −1.6% to +3.8% | 0 of 15 | 6 of 15 |

Each model at the highest effort it has played, all on the same 15 worlds, three in each of five countries.

The score is a gain over no change in policy. +7% means life improved as much as if everyone could permanently afford 7% more. The simple rule and the best known policy are fixed formulas, not AI. The simple rule is the same in every country. The best known policy was tuned for each country by a computer search on other simulated worlds, and a better one may exist.

### By effort level

Average score on the same 15 worlds:

| | Low | Medium | High | Extra high |
|---|---|---|---|---|
| Claude Fable 5.2 | +6.3% | +7.4% | +9.5% | +10.9% |
| Claude Opus 5.6 | +6.2% | +6.8% | +6.2% | +7.0% |
| Claude Sonnet 5.6 | +5.0% | +5.3% | +5.5% | +6.8% |
| Claude Haiku 5.5 | +1.1% | +1.9% | +0.4% | +3.8% |

Claude Fable 5.2 at extra high effort is the first model to beat the simple rule (+2.4 points, 95% interval +1.0 to +3.9, a test planned before these games). The maximum setting was not tested.

### Medium effort, all 30 worlds

The level every model played, 30 games each. The best known policy scores +14.8% here.

| | Score | 95% interval | Games that beat the simple rule | Worse than no change |
|---|---|---|---|---|
| Simple rule | +8.2% | | | 3 of 30 |
| Claude Fable 5.2 | +7.3% | +4.7% to +9.9% | 9 of 30 | 5 of 30 |
| Claude Opus 5.6 | +6.3% | +4.4% to +8.1% | 11 of 30 | 2 of 30 |
| Claude Opus 5.5 | +5.7% | +3.5% to +8.0% | 8 of 30 | 6 of 30 |
| Claude Sonnet 5.6 | +5.6% | +3.9% to +7.3% | 11 of 30 | 3 of 30 |
| Claude Haiku 5.5 | +2.5% | −0.9% to +5.9% | 4 of 30 | 12 of 30 |
| Claude Sonnet 5.5 | +1.9% | −0.6% to +4.4% | 2 of 30 | 14 of 30 |

## What is here

- `data/results.csv`: the score of all 360 games, and the simple rule's score in the same game.
- `data/repeat_games.csv`: ten worlds that Claude Fable 5.2 and Claude Opus 5.6 played a second time at medium effort. Only the first games count for the scores.
- `games/`: three whole games, quarter by quarter, with the ruler’s statements to the country, its decisions and its own reading of the situation: the best and the worst of the 180 medium games against the simple rule, and one with an election.
- The rest is the website.

In `results.csv`, `game` is the number of the simulated world; every model played the same 30 at medium effort, and four of them played the first 15 again at low, high and extra high (`xhigh`).

## Limits

- This is a simulator. In blind tests on Bangladesh and Malawi from 2020 to 2025 it got 4 of 8 outcomes right. The results are not advice about any real country.
- Every score comes from a first attempt. In 20 repeat games, two plays of the same world ended 1.6 points apart on average and 5.1 at most; neither model's average over ten worlds moved by more than 0.4.
- Only Anthropic's models have finished so far; games by models from OpenAI, xAI and DeepSeek are under way. The benchmark was built and reviewed with Claude models.
- The simulator's code is not public yet.

## Licence

Text, data and figures: [CC BY 4.0](LICENSE). Please credit CountryBench. Photos: NASA, taken from the International Space Station (ISS030-E-35487, ISS064-E-15818, ISS005-E-12804, ISS049-E-29113). The Claude mark belongs to Anthropic. CountryBench is an independent project and is not affiliated with Anthropic or NASA.

