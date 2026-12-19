# Modelling the Elimination of Methylphenidate Using a Law-Learning Neural Network

**Research question:** Can a neural network learn the post-peak elimination of immediate-release methylphenidate from a mathematical law alone, without measured training data, and predict plasma concentration over time within a predefined five-minute-equivalent tolerance?

**Author:** Chloe Croydon - Student number 20119102  
**Module:** The Evolution of Machine Learning and AI

**Repository:** https://github.com/ChloeKC/aievo_capstone

## Repository structure

aievo_capstone/

    ├── README.md

    ├── AI_USE_LOG.md

    ├── requirements.txt

    ├── references.md

    ├── notebooks/

        │   ├── capstone_step1.ipynb

        │   ├── capstone_step2.ipynb

        │   ├── capstone_step3.ipynb

        │   ├── capstone_step4.ipynb

        │   └── capstone_step5.ipynb


    ├── results/

        │   ├── results.md

        │   └── llm_runs.csv


    └── figures/

## The law

This project models the post-peak elimination phase of immediate-release methylphenidate using the first-order elimination law, the concentration decreases at a rate proportional to the concentration remaining in the blood.

\[
\frac{dC}{dt}=-kC
\]

The exact solution used as the answer sheet is:

\[
C(t)=C_0e^{-kt}
\]

The project uses the following assumptions:

| Parameter | Value | Meaning |
|---|---:|---|
| Initial concentration, \(C_0\) | 4.3 ng/mL | Project starting concentration at time zero (the peak reference point) |
| Elimination constant, \(k\) | 0.231 h⁻¹ | Approximate first-order elimination constant |
| Time unit | Hours | Time is measured from the peak reference point |
| Simulation end | 24 hours | End of the modelled interval |

The value of \(k\) is approximately \(\ln(2)/3\), corresponding to an assumed three-hour half-life. These values are modelling assumptions, not individualized prediction or a complete clinical pharmacokinetic model. The law does not represent absorption, changing distribution, multiple concentration compartments, individual variation, or other physiological and medication-related factors.

## How to run it

### Option 1: Google Colab

1. Open the repository and navigate to `notebooks/`.
2. Upload the notebook you want to run to Google Colab using **File → Upload notebook**.
3. Run the cells from top to bottom.
4. Where a notebook installs dependencies, allow that cell to finish before continuing.
5. The final notebook generates the project results and report-pack outputs.

### Option 2: Run locally

Use Python 3 and a virtual environment. From the project root:

```bash
python -m venv .venv
```

Activate it, then install the project dependencies:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
Open the notebooks with Jupyter or JupyterLab and run the cells in order. If you are using a different environment, make sure the dependencies in `requirements.txt` are installed there.

The notebooks use a fixed random seed where specified to support reproducibility. Small numerical or timing differences may still occur across hardware, software versions, or environments. Generated figures and tables are written to the project results/report-pack locations defined by the notebooks.

## Notebook guide

| Notebook | Purpose |
|---|---|
| `notebooks/capstone_step1.ipynb` | Defines the law, parameters, initial condition, and exact-solution answer sheet |
| `notebooks/capstone_step2.ipynb` | Trains the law-learning model using the mathematical law rather than measured concentration data |
| `notebooks/capstone_step3.ipynb` | Compares the law-learning model with the example-learner |
| `notebooks/capstone_step4.ipynb` | Runs the model checks and robustness tests |
| `notebooks/capstone_step5.ipynb` | Consolidates the final experiment, evaluation, comparisons, checks, and report-pack outputs |

Run the notebooks in numerical order. Step 5 relies on the earlier project work and is the main place to review the consolidated final results.

## Results

The latest Step 5 run recorded the following results:

| Measure | Law-learning model | Example-learner |
|---|---:|---:|
| Biggest error against the answer sheet | 0.00573 ng/mL | 0.0378 ng/mL |
| Model size | 1,153 numbers | See Step 5 output |
| Time per answer | Approximately 3.3 μs | See Step 5 output |

The law-learning model's biggest error at the reported checking points was 0.00573 ng/mL. On 1,000 additional points, the reported biggest error was approximately 0.0058 ng/mL.

**Answer to the research question:** In the latest recorded run, the law-learning model reproduced the exact-law answer sheet with a maximum reported error of 0.00573 ng/mL at the checking points.

**Smallest model reported to pass the success test:** 13 numbers stored at 16 bits each (26 bytes).

### Success test

The project defines its five-minute-equivalent concentration tolerance at the selected check time:

\[
\text{tolerance}=k\,C(t)\,\frac{5}{60}
\]

For the final parameter values and the check at 10 hours, this is approximately 0.00822 ng/mL. The success test is therefore based on whether the model's concentration prediction is within this predefined tolerance of the exact-law answer sheet. The notebook contains the executable test and its recorded result.

## Checks

| Check | Latest recorded result |
|---|---|
| New points | Maximum error approximately 0.0058 ng/mL across 1,000 new points |
| Something that must always be true | The concentration remained non-negative and non-increasing in 100% of 2,000 tested moments |
| 20% wrong-law test | Changing \(k\) by 20% moved the answer by approximately 0.156 ng/mL; the model's own score did not warn about this change |

The last check is an important limitation: a good fit to the original law does not, by itself, guarantee that the model will detect a changed or incorrect law.

## Limits and interpretation

This is a computational demonstration of learning a specified mathematical relationship. It is not a clinical dosing tool in it's current form. The model learns the behaviour of the assumed equation; it does not learn the full biological processes governing methylphenidate concentration in individual people.

In particular, the first-order elimination law assumes a constant elimination rate and a simplified post-peak phase. It does not model the absorption phase, the delay between taking a dose and reaching peak concentration, repeated dosing, formulation-specific release, individual pharmacokinetic differences, or clinical factors that may affect concentration. The initial concentration and elimination constant are project assumptions informed by published information.

The 20% parameter-change check also shows that the model's reported score may not be a sufficient warning when the underlying law changes. Results should therefore be interpreted alongside the checks and limitations, not as evidence of clinical accuracy.

## How I used AI tools

See [AI_USE_LOG.md](AI_USE_LOG.md) for the project AI-use record.

## References

