# Methylphenidate Concentration Prediction with a Law Learning Model trained on First Law of Elimination.: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.014 |
| Success test | passed |
| Training time | 1 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 0.146 |
| Outside the range: law-learner / example-learner | 0.00291 / 0.778 |
| Smallest model that passes | 33 numbers at 16 bits = 66 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 2.87, 2.93, 2.37 |
| Language model: biggest error / spread of its answers | 1.32 / 0.56 |
| Time per answer: language model / your model | about 11.98 s / 2.3 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.0141 at the checking points, 0.0142 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| a changed by 20% | the answer moves by 0.592; the model's own score did not warn us |

**What the law leaves out:** A constant k assumes a fixed average elimination rate across the board, it leaves out variables such as daily organ and metabolic fluctuations, biological sex, and genetic differences.
