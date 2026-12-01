# Loan process AI redesign

How I would assess a bank's loan application process, redesign it with AI, and check whether the change pays off.

Built in the open on a real event log: BPI Challenge 2017, loan applications at a Dutch financial institute in 2016. It shows the method on public data and stated assumptions. It is not a client result.

## The question

When AI saves time in a process, where do the saved hours go, and when do they turn into money? Hours on their own are worth nothing. They become money only when someone decides where they go and it shows in a business number. Everything here is measured by process and team, never by person.

## Stages

| Stage | What it answers | Status |
| --- | --- | --- |
| 1. Current process | How long an application takes, where it waits, where it goes back for rework | in progress |
| 2. Target process with AI | What AI does, where a person must check, who is accountable (BPMN, responsibility matrix) | not started |
| 3. Simulation | Where freed-up time goes, and what happens when human checks weaken over time | not started |
| 4. Value tracking | From a change in the process to a business number, with a baseline | not started |
| 5. Business case | One page for an executive: cost, value, payback, roadmap | not started |

Each stage is finished before the next one starts, and each one gets its own write-up.

## Data

van Dongen, B. (2017). *BPI Challenge 2017* [Data set]. 4TU.ResearchData. https://doi.org/10.4121/uuid:5f3067df-f10b-45da-b98b-86ae4c7a310b

The raw file is not in this repository. See `data/README.md` for how to get it. Money figures are in NZD and use New Zealand sources, checked on the date of each write-up.

## Run it

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open the notebooks in `notebooks/` in VS Code, in order.

## Structure

```
data/        raw and processed data (not in git)
notebooks/   one notebook per working session
docs/        diagrams and write-ups
```

Olga Mykhailenko, Auckland
