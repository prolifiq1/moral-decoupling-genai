# Separating the Art from the Algorithm

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21891837.svg)](https://doi.org/10.5281/zenodo.21891837)

Code and labels for *Separating the Art from the Algorithm: Detecting Moral
Decoupling in Consumer Discourse About Generative AI* (UK AI 2026, PMLR).

The study measures **moral decoupling** — endorsing a generative AI tool while
keeping the ethical objection to how it was built intact — across 7,371 Reddit
posts from three professional communities with different exposure to the harm:
r/ArtistLounge, r/marketing and r/copywriting.

## Headline results

| | |
|---|---|
| Corpus | 7,371 posts, January 2022 – May 2025 |
| Inter-annotator agreement | κ = 0.654 (stance), 0.621 (argument type) after five calibration rounds |
| Best classifier | RoBERTa-base, macro-F1 0.629 (stance) / 0.823 (argument type) |
| Zero-shot GPT-4o | κ = 0.025–0.058 (stance), 0.110–0.209 (argument type) across two prompt designs |
| Community difference | χ² = 782.57, df = 10, p < .001, Cramér's V = 0.230 |
| Within morally engaged posts | n = 511, χ² = 11.12, p = .004, V = 0.147 |

## Repository contents

```
notebooks/
  01_data_processing_eda.ipynb            corpus construction and exploratory analysis
  02_annotation_iaa.ipynb                 annotation, agreement, zero-shot LLM comparison
  03_models_baselines_transformers.ipynb  TF-IDF baselines and RoBERTa fine-tuning
  04_hypothesis_testing_layers.ipynb      chi-square tests, robustness, supplementary layers
data/annotation/
  pilot_runA_labels.csv                   400-post pilot: human labels and GPT-4o run A
  pilot_runB_vs_human_labels.csv          400-post pilot: human labels and both GPT-4o runs
docs/
  ANNOTATION_GUIDELINES.md                the coding scheme, decision rules and
                                          worked examples issued to both annotators
```

Run the notebooks in order. Each reads the frozen corpus file and writes its
figures to `outputs/`.

## On the data

**Post text is not published here.** The paper argues that public availability
does not amount to consent to research use, and that verbatim quotation leaves
posts searchable back to their authors. Republishing 7,371 posts alongside that
argument would be inconsistent, so the label files carry `corpus_id`, community,
date, score, word count and every annotation, but not the post text.

The corpus is rebuildable. The raw data were downloaded with the
[Arctic Shift download tool](https://arctic-shift.photon-reddit.com/download-tool),
which retrieves posts and comments for a given subreddit over a date range; bulk
dumps are also available through Academic Torrents and the
[arctic_shift](https://github.com/ArthurHeitmann/arctic_shift) monthly dumps. Six
files were retrieved, posts and comments for each of r/ArtistLounge, r/marketing
and r/copywriting, covering January 2022 to May 2025, totalling 1,636,493
records. Notebook 01 documents the full pipeline from there: a 24-term keyword
filter, removal of deleted, removed, bot, low-score and very short posts,
de-duplication on text, and a stratified sample. Running it reproduces the corpus up to archive re-sampling, which is not
bit-for-bit exact; the analysis in the paper reads a frozen canonical file of
7,371 posts.

Researchers who need the text for replication can contact the corresponding
author.

## Annotation

Two annotators independently coded a 400-post pilot across five calibration
rounds, examining the confusion matrices after each pass and rewriting the
guidelines to target the recurring disagreements. Once agreement was
established, the two divided the remaining posts and labelled them under the
calibrated guidelines, so **all 7,371 posts carry human labels** on both primary
dimensions. No predicted label enters any distribution, test or prevalence
figure reported in the paper.

Reliability is measured on the double-coded pilot; posts beyond it were
single-coded, with the same adjudication rule applied to flagged cases.

## Zero-shot LLM comparison

GPT-4o was given the same written guidelines and run over the same pilot under
two prompt designs, both zero-shot with no few-shot exemplars and no
chain-of-thought scaffolding. Both failed, in opposite directions: run A
collapsed to NEUTRAL on 368 of 400 posts, run B over-committed to PRO on 210 of
400. Neither run used the MIXED stance label once, where the human coders used
it 94 times. Agreement on authenticity language, which approximates keyword
matching, was identical in both runs at 0.512.

Section 2.4 of notebook 02 recomputes every one of these figures from the label
files in `data/annotation/`.

## Environment

```
pip install -r requirements.txt
```

Fine-tuning was run on CPU; a GPU will be substantially faster but is not
required to reproduce the reported figures.

## Citation

See `CITATION.cff`, or:

> Onuchukwu Joseph Chimezie and Julius Mboli (2026). Separating the Art from the
> Algorithm: Detecting Moral Decoupling in Consumer Discourse About Generative
> AI. *Proceedings of the Fourth UK AI Conference*, PMLR.

## Ethics

The work was conducted under the University of Hull Faculty of Science and
Engineering ethics process for research on publicly available online data. Only
public posts were used. Usernames and URLs were stripped and each post given an
internal numeric identifier.

## Licence

Code is released under the MIT Licence (see `LICENSE`). Annotation labels are
released under CC BY 4.0.
