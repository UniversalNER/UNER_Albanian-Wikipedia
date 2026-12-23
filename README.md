# UNER_Albanian-Wikipedia

Named-entity annotation of new Albanian Wikipedia passages under the
[Universal NER (UNER)](https://www.universalner.org/) guidelines, as part of the UNER project.
It is the second Albanian UNER dataset, after `UNER_Albanian-AlbNER`.

## Data

| split | sentences | passages | tokens | PER | ORG | LOC | names |
|---|---|---|---|---|---|---|---|
| train | 702 | 253 | 15,107 | 275 | 210 | 497 | 982 |
| test | 300 | 100 | 6,721 | 96 | 87 | 251 | 434 |
| **total** | **1,002** | **353** | **21,828** | **371** | **297** | **748** | **1,416** |

Files: `sq_wiki-{train,test}.iob2`, in the layout of the other UNER datasets: one token per
line with five tab-separated columns: token id, token, UNER label (IOB2), original label
(always `-`, as the text had no earlier annotation), annotator. Each passage starts with
`# newdoc id`, each sentence with `# sent_id` and `# text` (the sentence as written in
Wikipedia).

The annotator column is `-` on words outside a name. On names it gives who settled the
label: an annotator id, `both` where the two annotators agreed, or `notes` where the label
was set afterwards to follow the written rules. The annotator ids are `megi` (Megi Nuhaj)
and `alex` (Alex Thomo).

Labels: PER, ORG, LOC, the UNER entity types. The type OTH, used while annotating
(nationalities, languages, named events), is removed from the released files.

There is no dev split; a dev set can be taken from the training passages.

## Source

The text is from the Albanian Wikipedia (snapshot of 2 November 2026, 163,097 articles).
Passages of up to four consecutive sentences were drawn at random, one per article, with a
fixed seed. To avoid overlap with the other Albanian datasets, the sampling script was set to
skip any article sharing a run of 8 consecutive words with a sentence of AlbNER or of the
UD_Albanian-TSA treebank; none of the articles tried did. Train and test are split by passage.
Sentences were split and tokenized in the style of Universal Dependencies.

`sources.tsv` gives, for every passage, the article title, the revision id and time, and a
link to that revision: the attribution required by Wikipedia's licence.

Changes after sampling: one sentence rejoined after a split at an abbreviation, one word
written in Devanagari rejoined into one token, and two pairs of words written together in
the Wikipedia text split into two tokens. The `# text` lines keep the text as written.

## Annotation

The annotations were made by Megi Nuhaj and Alex Thomo, both Albanian speakers, under the
UNER guidelines and the written Albanian rules in `albanian-notes.md` (final version,
shared with `UNER_Albanian-AlbNER`).

- **Test (300 sentences):** labelled by hand by both annotators, separately, with whole
  passages shown and no automatic draft; every disagreement was decided by the two
  annotators together and logged. Four names that both had left untagged were tagged
  afterwards, when the rule for them was agreed ("8 Nëntori", "Tefta Tashko", and "Plakë"
  twice). Two spans were corrected after an error analysis of the baseline
  systems: Haxhi [Bektash]PER Veliu, where both annotators had included the title "Veli", and
  [Knezhevina Serbia]LOC (a book title naming the Principality of Serbia), where both had tagged
  only "Serbia".
- **Train (702 sentences):** 53 sentences were labelled by both annotators in a calibration
  round and adjudicated. The other 649 were drafted by a language model (Claude Opus 5.5,
  given the rules and the passage as context) and then corrected in full by one annotator.
  The correction changed 0.18% of the words (26 of 14,083) in 13 sentences; two more labels
  were changed later, when a rule was agreed. The test set received no draft.

## Inter-annotator agreement

Entity-level F1 between the two annotators, computed as UNER does (exact span and type, OTH
left out):

| split | sentences labelled by both | PER | ORG | LOC | together |
|---|---|---|---|---|---|
| train | 53 (calibration) | 0.963 | 0.980 | 0.974 | 0.974 |
| test | 300 | 0.953 | 0.910 | 0.948 | 0.942 (0.915–0.964) |

The interval is a 95% bootstrap interval with passages resampled, since sentences of one
passage are not independent.

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like most UNER
datasets and like the Wikipedia text it is drawn from. See
`sources.tsv` for the authors' attribution (the revision history behind each link).

## Citation

If you use this dataset, please cite the dataset and the Universal NER paper. A paper describing the Albanian UNER
datasets is in preparation; its citation will replace the first one below.

This dataset:

```
@misc{nuhaj2026unerwikipedia,
  title={{UNER\_Albanian-Wikipedia}: Named Entity Annotation of {Albanian} {Wikipedia} under the {Universal NER} Guidelines},
  author={Megi Nuhaj and Alex Thomo},
  year={2026},
  url={https://github.com/UniversalNER/UNER_Albanian-Wikipedia}
}
```

Universal NER:

```
@inproceedings{
  mayhew2024universal,
  title={{Universal NER}: A Gold-Standard Multilingual Named Entity Recognition Benchmark},
  author={Stephen Mayhew and Terra Blevins and Shuheng Liu and Marek Šuppa and Hila Gonen and Joseph Marvin Imperial and Börje F. Karlsson and Peiqin Lin and Nikola Ljubešić and LJ Miranda and Barbara Plank and Arij Riabi and Yuval Pinter},
  booktitle={Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL)},
  year={2024},
  url={https://aclanthology.org/2024.naacl-long.243/}
}
```
