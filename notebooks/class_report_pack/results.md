# Will my starter be ready?: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.00491 |
| Success test | passed |
| Training time | 2 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 0.0959 |
| Outside the range: law-learner / example-learner | 0.00286 / 0.531 |
| Smallest model that passes | 13 numbers at 8 bits = 13 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 5.33, 4.17, 3.33 |
| Language model: biggest error / spread of its answers | 7.66 / 2 |
| Time per answer: language model / your model | about 9.14 s / 2.4 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.00489 at the checking points, 0.00489 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| r changed by 20% | the answer moves by 0.534; the model's own score did not warn us |

**What the law leaves out:** temperature, the kind of flour, and how often the starter is fed.
