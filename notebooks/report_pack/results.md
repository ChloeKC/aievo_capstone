# Modelling the Elimination of Methylphenidate Using a Law-Learning Neural Network.: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.00573 |
| Success test | passed |
| Training time | 2 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 0.0378 |
| Outside the range: law-learner / example-learner | 0.00168 / 0.199 |
| Smallest model that passes | 13 numbers at 16 bits = 26 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 0.86, 0.097, 0.42 |
| Language model: biggest error / spread of its answers | 0.433 / 0.763 |
| Time per answer: language model / your model | about 15.11 s / 3.3 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.00574 at the checking points, 0.0058 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| k changed by 20% | the answer moves by 0.156; the model's own score did not warn us |

**What the law leaves out:** A constant k assumes a fixed average elimination rate across the board, it leaves out variables such as food intake, daily organ and metabolic fluctuations, biological sex, and genetic differences.
