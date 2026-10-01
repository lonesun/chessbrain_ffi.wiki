Think of any chess game (on any device) that you have played before. Whether it has been on local computer software, in a virtual reality environment, on a phone app, in a web browser, or on a video game console, the fundamental experience has always been one-and-the-same. **A knight always moves as a knight, and a pawn always moves as a pawn.**

You might have guessed, at one point in the past, that each software company that releases a chess game meticulously crafts their own game's unique underlying "chess intelligence", but the reality is just as interesting. It is undoubtedly true that there must be a team which _does_ meticulously craft the underlying chess computations, but you might be surprised to find out that once this happens, then it (or any other number of engines) simply becomes another available engine within the industry.

Some notable events in this regard are included in a non-exhaustive list below.

```plaintext
# Significant Historical Events
- (__ _______, 1997) IBM's 'Deep Blue' chess engine defeats world chess champion Garry Kasparov
- (__ _______, ____) The Advanced Software Company (TASC)'s 'ChessMachine' released as a standalone chess computer
- (__ _______, ____) 'Gideon' engine wins its first World Computer Chess Championship
- (__ _______, ____) 'Gideon' engine wins its second World Computer Chess Championship
- (__ _______, ____) 'The King' engine becomes popularised by the Chessmaster computer game series
```
Why a chess engine crowned with a title like _The King_, but that somehow still falls short of the promethean name _Gideon_ standing above it in class and champion status, became the de-facto golden software standard in the consumer market may have had to do with making the game of Chess more palatable as a past-time for the average person. A potential enjoyer of Chess who might have otherwise given up in defeat had they been confronted with a too masterful AI opponent, proving that even back then, computer and data scientists understood the necessity of balancing the ceiling-less agility of computer computation against the human-organic capacity to get a useful brain exercise out of it. But at the same time, a diversity of available engines gave everyone the means more or less to enjoy the game of Chess to whatever extent suited their personal preference.

# What is Stockfish?

**Stockfish** is, going off of the GitHub repo and website [stockfishchess.org](https://stockfishchess.org), a "free, open-source, and cross-platform chess engine, trusted by grandmasters and leading chess platforms worldwide", that uses neural networks trained on [data provided by the Leela Chess Zero project](https://storage.lczero.org/files/training_data/).

Looking underneath the hood, Stockfish shows some impressive credentials and milestones...