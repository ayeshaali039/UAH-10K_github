# UAH-10K: Urdu Abusive and Hate Speech Corpus

> **Content warning.** This repository contains offensive, abusive and hateful language, including slurs against people and groups. It is released for research on detecting and reducing such content only.

UAH-10K is a three-class corpus of **10,890 Urdu-script social media comments** labelled as **non-toxic**, **abusive** (an insult aimed at one person) or **hate** (an insult aimed at a group such as a party, institution, nation, ethnic group, religion, sect or profession). It accompanies the paper:

> Ayesha Rashid, Sajid Mahmood, Abid Ali, Usman Inayat, Muhammad Fahad Zia, Reema Chaudhary. *Distinguishing Abusive Language from Hate Speech in Urdu: A Re-annotated Benchmark, Linguistic Contrastive Learning, and Explainability-Driven Evaluation.* Submitted to ACM TALLIP, 2026.

## Contents

| Folder | What it contains |
|---|---|
| `data/` | Train, validation and test splits (`id, comment, label, origin, source_id`), all splits in one file, and the data statement |
| `annotation/` | Guideline v2, independent double annotation of the evaluation data, the calibration set, and the provenance of every label |
| `lexicons/` | Urdu slur groups (71 groups, 168 forms) and identity terms (10 categories, 44 terms) used by H-LCL |
| `test_suite/` | Urdu functional test suite: 319 sentences in 15 functionalities with gold labels |
| `code/` | H-LCL training, baselines, confident-learning label check, Shapley explanations, test suite and counterfactual augmentation |
| `notebooks/` | Kaggle notebooks used for the experiments |
| `figures/` | Figures of the paper (PDF) |
| `results/` | Test predictions and summaries of all reported runs |

## Data

| Split | non-toxic | abusive | hate | Total |
|---|---|---|---|---|
| Train | 4,674 | 2,195 | 866 | 7,735 |
| Validation | 679 | 296 | 74 | 1,049 |
| Test | 1,476 | 522 | 108 | 2,106 |

`origin` gives the source: `utc` (the UTC corpus, Rashid et al., 2025), `new` (Facebook comments collected in January 2023), or `ext_*` (additional hate candidates from three further sources; **training split only**). Validation and test contain only `utc` and `new` comments. Labels follow guideline v2 (`annotation/guideline_v2.md`); for UTC comments they can differ from the published UTC labels, and `annotation/label_provenance.csv` records the earlier label and the annotation round that assigned the final one.

All abusive and hate comments in the test and validation splits, and 120 non-toxic test comments, were labelled independently by two annotators (test: Cohen's κ = 0.63 after re-weighting to the test distribution; 92% agreement on abuse vs. hate). See the paper, Section 3, for the full procedure and its limitations.

*Note:* the released files replace a literal `\xa0` sequence in 64 comments with a space. The experiments in the paper used the files before this clean-up; labels and splits are identical.

## Code

```bash
pip install torch transformers scikit-learn pandas numpy
# plain fine-tuning
python code/train_hlcl.py --data data/uah10k_all.csv --model google/muril-base-cased --mode ce --cw_power 0.5 --epochs 20 --out runs/muril_ce
# H-LCL (flat supervised contrastive + linguistic contrastive loss)
python code/train_hlcl.py --data data/uah10k_all.csv --model google/muril-base-cased --mode full --flat --lexdir lexicons --cw_power 0.5 --epochs 20 --out runs/muril_hlcl
```
`data/uah10k_all.csv` contains all three splits with a `split` column, as expected by `train_hlcl.py`. To flag possibly wrong training labels: `python code/confident_learning_flags.py data/uah10k_train.csv flags.csv`.

## Licence

Data, annotations, lexicons and test suite: **CC BY-NC 4.0**. Code: **MIT**. User names, profile identifiers, mentions and URLs were removed; only comment text is released. Do not use the data to generate abusive content or to identify individuals.

## Citation

```bibtex
@article{rashid2026uah10k,
  title   = {Distinguishing Abusive Language from Hate Speech in Urdu: A Re-annotated Benchmark, Linguistic Contrastive Learning, and Explainability-Driven Evaluation},
  author  = {Rashid, Ayesha and Mahmood, Sajid and Ali, Abid and Inayat, Usman and Zia, Muhammad Fahad and Chaudhary, Reema},
  journal = {ACM Transactions on Asian and Low-Resource Language Information Processing},
  year    = {2026},
  note    = {Under review}
}
@article{rashid2025utc,
  title   = {Urdu Toxicity Detection: A Multi-Stage and Multi-Label Classification Approach},
  author  = {Rashid, Ayesha and Mahmood, Sajid and Inayat, Usman and Zia, Muhammad Fahad},
  journal = {AI}, volume = {6}, number = {8}, pages = {194}, year = {2025},
  doi     = {10.3390/ai6080194}
}
```
Contact: Usman Inayat (usman.inayat@umt.edu.pk).
