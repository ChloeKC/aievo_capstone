# aievo_capstone
AI Evolution Capstone Project 2026

## Project overview

1. Audit scientific sources and numerical assumptions.
2. Centralise parameters and their provenance in scientific_parameters.py.
3. Extract the existing notebook code into reusable modules.
4. Create run_project.py.
5. Update README with local and Colab instructions.
6. Test the complete workflow from a fresh environment.
7. AI use log

## Research question and objectives

## Project architecture and methodology

## Repository structure

aievo_capstone/

    ├── README.md

    ├── requirements.txt

    ├── references.md


    ├── run_project.py


    ├── src/

        │   ├── __init__.py

        │   ├── scientific_parameters.py

        │   ├── data_generation.py

        │   ├── law_learner.py

        │   ├── evaluation.py

        │   ├── llm_comparison.py

        │   └── reporting.py

    ├── notebooks/

        │   ├── capstone_step1.ipynb

        │   ├── capstone_step2.ipynb

        │   ├── capstone_step3.ipynb

        │   ├── capstone_step4.ipynb

        │   └── capstone_step5.ipynb


    ├── results/

        │   ├── results.json

        │   ├── results.md

        │   └── llm_runs.csv


    └── figures/

## Requirements

## Running in Google Colab

## Running locally

    pip install -r requirements.txt
    python run_project.py

## Reproducibility and validation results

## Limitations
| Claim / parameter	Value |	Source type	Source / URL |	How used |
|---|---|---|
| Elimination constant | 0.231 h⁻¹	Scientific / illustrative |	To be verified	Model input |
| Initial concentration | 16.2 ng/mL | Model assumption | Project configuration |	Initial condition |
| Evaluation time |	10 h |	Project design | Test configuration | Validation |
| Model maximum error |	0.014 |	Experimental |	Generated results |	Performance evaluation |
| LLM response | Individual outputs	| Experimental	| Saved LLM log	| Comparison |

## References

## Checks

| Check | Result |
|---|---|
| New points | Biggest error 0.00655 at the checking points, 0.00659 at 1,000 new points |
| Must always be true | Holds at 100.0% of 2,000 moments |
| 20% wrong-law test | The answer moves by 0.596; the model's own score did not warn us |

**What the law leaves out:** A constant k law assumes a fixed average elimination rate across the board, it omits variables such as how organ function fluctuates through the day and biological sex/genetic nuances.
