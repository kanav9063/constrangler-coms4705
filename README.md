# Constrangler

**Say Less, Do Less? Measuring, Explaining and Mitigating What Output Rules Cost LLM Agents**

Columbia COMS 4705 · Kanav Arora, Josef Sarfati Korich and Pranav Y Mantri

[**Read the paper**](Constrangler.pdf) · [**Download the Overleaf ZIP**](https://github.com/kanav9063/constrangler-coms4705/raw/refs/heads/main/Constrangler-Overleaf.zip) · [**Get the paper and code together**](https://github.com/kanav9063/constrangler-coms4705/archive/refs/heads/main.zip)

When someone asks for a shorter reply, does the model change how it solves the task? In a phone repair experiment, customers read about 90 words per conversation under two ways of enforcing a ten-word limit. Claude Haiku failed **62 of 320** attempts when it shortened its own replies and **10 of 320** when a separate editor shortened them.

## Read or edit the report

[Browse the LaTeX](paper/main.tex) or import `Constrangler-Overleaf.zip` using **New Project → Upload Project** in Overleaf. Choose `main.tex` and pdfLaTeX. The ZIP includes the course style, bibliography, sections and three figures. For a local build, run `latexmk -pdf main.tex` inside `paper/`.

## Reproduce the communication study

Run this from the top level with Python 3.10 or newer. It works offline with the standard library.

```bash
python3 communication/reproduce.py
```

Open `communication/build/results.md` for a summary. The script checks the data files and rebuilds the results from scored records. It makes no model calls. For the intervals, team figures and full test suite, use Python 3.12.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r communication/requirements.txt
.venv/bin/python communication/reproduce.py --all
.venv/bin/python tools/figures.py
(cd communication && ../.venv/bin/python -m unittest discover -s tests -v)
```

The [figure script](tools/figures.py) writes the three report figures to `build/figures/`. The [communication study](communication/) also contains its own set of figures and tables. Use the map below for the numbering in the team paper.

| Team paper | Evidence and calculations |
| --- | --- |
| Table 1 · Eleven settings | [Matched results](communication/docs/tables/table1_settings.csv) · [Matching code](communication/commshift/benchmarks.py). Use the `cap10` rows. The report expresses loss as baseline minus rule, so reverse the sign and order of the interval endpoints. |
| Figure 1 and Table 2 · Who shortens the reply? | [Haiku and Flash-Lite comparisons](communication/docs/tables/table3_workflow.csv) · [Message routing](communication/experiments/telecom/routing.py) |
| Figure 2 · Does telling the solver matter? | [Sixteen Gemma conditions](communication/docs/tables/table8_notices.csv) · [Analysis](communication/commshift/telecom.py) |
| Section 5.3 · Replaying a private lookup | [Probabilities and intervention](communication/docs/tables/figure3_lookup.csv) · [Activation code](communication/experiments/activation/route_packet.py) |
| Figure 3 · When does a speed test help? | [Assigned exchanges](communication/docs/tables/table4_exchanges.csv) · [New phone faults](communication/docs/tables/figure4_switches.csv) |
| Table 3 · What can a perfect program recover? | [Audited outcomes and bounds](communication/docs/tables/table5_programs.csv) · [Grading code](communication/commshift/coding.py) |

The included code covers the communication experiments. Section 6 reports a separate SWE-bench work-note study. Section 7 has a [companion implementation for the naming restriction](https://github.com/PranavMantri/constrangler). The two teammates’ run archives are outside this package.

[Source snapshot](https://github.com/kanav9063/communication-tax/tree/5f0739cac72386b4284933d6da62a22a75c01707) · [Data dictionary](communication/data/README.md) · [Experiment setup](communication/docs/experiments.md) · [Benchmark credits](communication/docs/sources.md)
