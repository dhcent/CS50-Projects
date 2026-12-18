# CS50 AI Projects

Ten Python projects from [Harvard’s CS50 Introduction to Artificial Intelligence with Python](https://cs50.harvard.edu/ai/). I originally shared this repository so my teacher, Mr. McBurnie, could follow my progress.

One way to explore the projects is to compare the two game agents. **Tic-Tac-Toe** looks ahead to see how an opponent could respond. **Nim** learns which moves work by playing against itself.

## Project index

| Project | Problem | Main techniques |
| --- | --- | --- |
| [Degrees](./degrees/) | Find the shortest chain of co-stars | Breadth-first search, graph traversal |
| [Tic-Tac-Toe](./tictactoe/) | Choose an optimal move | Minimax, recursion |
| [Knights](./knights/) | Determine who is telling the truth | Propositional logic, model checking |
| [Minesweeper](./minesweeper/) | Infer which cells are safe | Knowledge representation, set operations |
| [PageRank](./pagerank/) | Rank pages by their links | Markov chains, sampling, iteration |
| [Heredity](./heredity/) | Estimate gene and trait probabilities | Bayesian networks, exact inference |
| [Crossword](./crossword/) | Fit words into overlapping slots | Constraint propagation, backtracking |
| [Shopping](./shopping/) | Predict whether a visitor will buy something | Nearest-neighbor classification |
| [Nim](./nim/nim/) | Learn a strategy through self-play | Q-learning, epsilon-greedy exploration |
| [Traffic](./traffic/) | Identify traffic signs in photos | Image preprocessing, neural networks |

## Search

### Degrees

Each actor is a node in a graph. Two actors share an edge if they appeared in a movie together. The goal is to return the shortest chain between two actors, including the movie that connects each pair.

**Breadth-first search (BFS)** uses a first-in, first-out queue to explore direct co-stars before moving on to actors two connections away. Since every connection costs one step, the first path to the target is a shortest path. Tracking visited actors avoids cycles, and storing each actor’s predecessor and connecting movie lets us reconstruct the chain.

### Tic-Tac-Toe

**Minimax** evaluates a move by considering the strongest response available to the opponent. The search generates a new board for each legal move and continues recursively until someone wins or the board fills up.

From X’s perspective, a win scores `+1`, a draw scores `0`, and a loss scores `-1`. X takes the maximum score among its options and O takes the minimum. Passing those scores back up the game tree reveals when forcing a draw is the best available move.

## Knowledge and logic

### Knights

Knights always tell the truth and knaves always lie. Each person gets two logical symbols, with a rule requiring exactly one of them to be true. A speaker’s identity then determines whether their statement must be true or false.

**Model checking** examines possible assignments of truth values. A conclusion follows only if it holds in every assignment consistent with the rules and statements. For example, a person who says “I am both a knight and a knave” must be a knave because the rules make that statement impossible.

### Minesweeper

A clue becomes a constraint on a set of unknown cells. For instance, `{A, B, C} = 1` means that exactly one of those three cells contains a mine.

**Subset inference** lets the agent combine clues. If it also knows that `{A, B} = 1`, the mine is already accounted for, so C must be safe. Each discovery updates the remaining constraints. A count of zero makes every remaining cell safe, while a count equal to the set size marks every cell as a mine.

## Probability

### PageRank

PageRank estimates how often a random visitor would land on each page. At every step, the visitor either follows a link or jumps to a random page. A page with no outgoing links gives every page an equal chance of being visited next.

The project estimates the same distribution in two ways.

- **Monte Carlo sampling** simulates a long sequence of visits and counts the fraction spent on each page.
- **Iterative PageRank** starts with equal ranks and repeatedly redistributes each page’s rank across its outgoing links, accounting for random jumps, until the ranks stabilize.

### Heredity

A **Bayesian network** connects each person’s gene count to their parents’ gene counts and to the probability of showing a trait. The inheritance model also allows for mutation, so a child can receive a gene copy even when a parent has none.

**Exact inference by enumeration** considers possible family-wide combinations of genes and traits, discards combinations that contradict known observations, and calculates a joint probability for each remaining case. Summing those probabilities for each person and normalizing gives separate distributions for gene count and trait expression.

## Constraint satisfaction

### Crossword

Each across or down slot is a variable, and its domain is the set of words that could fill it. A solution has to use distinct words of the right lengths and match letters at every intersection.

1. **Node consistency** removes words with the wrong length.
2. **Arc consistency (AC-3)** removes a word when no candidate in a crossing slot can match its shared letter. Every change can trigger another round of checks at nearby intersections.
3. **Backtracking search** tries an assignment and reverses it if the remaining slots become impossible to fill.

The **minimum remaining values** heuristic picks the slot with the fewest candidates, breaking ties by choosing the slot with more neighbors. The **least-constraining value** heuristic tries the word that eliminates the fewest options for other slots first.

## Machine learning

### Shopping

The goal is to predict whether a browsing session ends in a purchase. Preparing the data involves converting features such as the month, visitor type, and weekend flag into numeric values and separating the purchase label from the inputs.

A **1-nearest-neighbor classifier** predicts the label of the most similar training session. On held-out sessions, **sensitivity** measures the fraction of buyers correctly identified, and **specificity** measures the fraction of non-buyers correctly identified. Looking at both exposes a model that gets high accuracy simply by predicting that almost nobody buys.

### Nim

A state records the number of objects in each pile. An action specifies a pile and how many objects to remove. The player who takes the last object loses.

Through **self-play**, the agent builds a table of values for state-action pairs. **Q-learning** adjusts each value toward the reward received plus the best estimated future value. An **epsilon-greedy** policy usually chooses the highest-valued move but occasionally tries a random legal move, giving the agent a chance to discover better strategies.

## Neural networks

### Traffic

The task is to classify photos into 43 traffic sign categories. **OpenCV** reads each image and resizes it to a common 30 × 30 pixel grid. The folder containing the image supplies its category label.

A **TensorFlow/Keras** neural network learns to map the color pixels to a score for each category. A convolutional approach can learn local features such as edges and curves, then combine them into patterns that distinguish similar signs. Evaluating on held-out images tests whether the model recognizes signs in photos it has never seen during training.
