# Machine learning & software engineering

I build learning agents and web applications. I like problems where I can check what a model learned against a known solution and measure the cost of its mistakes.

## [Blackjack Lab](https://github.com/Janchik-53/blackjack-reinforcement-learning) · Reinforcement learning

**Can an agent learn more from the same number of hands?** I pooled experience for actions that have identical consequences across two game states. At 300,000 hands per run, this reduced the gap to optimal play by **35.5%** compared with standard Monte Carlo control. The modified agent won 98 of 100 paired comparisons on expected return.

I compared four agents in JavaScript and independently checked all 400 final policies with a Python solver. SARSA chose the optimal action in more states, but shared Monte Carlo earned a higher expected return because mistakes differ in frequency and cost.

[Learning curves](https://github.com/Janchik-53/blackjack-reinforcement-learning/blob/main/results/study.svg) · [Error analysis](https://github.com/Janchik-53/blackjack-reinforcement-learning/blob/main/notebooks/errors.ipynb) · [Python implementation](https://github.com/Janchik-53/blackjack-reinforcement-learning/tree/main/research)

## [ChessPortal](https://github.com/Janchik-53/Chessportal) · Real-time systems

I built a multiplayer chess platform with timed games, Elo matchmaking and position training. ASP.NET Core and SignalR handle live play. I integrated Stockfish through WebAssembly so players can review moves in the browser.

[Match screenshot](https://github.com/Janchik-53/Chessportal/blob/HEAD/docs/match.png) · [Source and setup](https://github.com/Janchik-53/Chessportal#readme)

## [Credit risk scoring](https://github.com/Janchik-53/fintech-risk-scoring-ml) · In progress

I am working through credit default prediction with tabular data, from exploratory analysis and feature encoding to implementing logistic regression from scratch in Python.