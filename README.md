# Probability and statistics for machine learning

My notes and small programs while I learn the mathematics behind machine learning from the beginning. I started in August 2026.

![Chance of a shared birthday against the number of people: formula and simulation](results/day02_birthday_problem_comparison.png)

| Day | Topic | Notes | Program |
|---|---|---|---|
| 1 | Counting and combinatorics | [PDF](notes-pdf/day01_counting_and_combinatorics.pdf) | |
| 2 | Sample spaces, the birthday problem | [PDF](notes-pdf/day02_sample_spaces_and_birthday_problem.pdf) | [formula against simulation](scripts/day02_birthday_problem.py) |
| 3 | Conditional and total probability | [PDF](notes-pdf/day03_conditional_probability_and_law_of_total_probability.pdf) | |
| 4 | Bayes' theorem, independence | [PDF](notes-pdf/day04_bayes_theorem_and_independence.pdf) | |
| 5 | Random variables, Bernoulli, binomial | [PDF](notes-pdf/day05_random_variables_bernoulli_binomial.pdf) | [samplers from uniform numbers](scripts/day05_bernoulli_binomial.py) |

Only these five days are here so far.

## Run the programs

```sh
git clone https://github.com/Sushan-Adhikari/statistics-probability-ml
cd statistics-probability-ml
pip install numpy matplotlib
python scripts/day02_birthday_problem.py    # asks for the number of people
python scripts/day05_bernoulli_binomial.py  # asks for the probability and the number of trials
```
