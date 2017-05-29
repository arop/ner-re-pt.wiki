This wiki documents the development process for my master's thesis, named **Named entity extraction from web text in Portuguese**.

First, the HAREM dataset was used to perform NER using available tools, namely *Stanford NER*, *NLTK*, *OpenNLP* and *spaCy*. Repeated 10-fold cross validation was used to evaluate all tools, all results are present in this wiki.

After evaluation all tools with the baseline configuration, I performed a Hyperparameter study for each tool, this time using repeated holdout cross-validation.

I manually annotated a subset of SIGARRA news, generating a Portuguese corpus with 905 annotated news. And finally, I trained models with each tool with this dataset.

## Main repository folders

* _[brat](https://github.com/arop/ner-re-pt/tree/master/brat)_: annotation tool and annotated SIGARRA's news
* _[datasets](https://github.com/arop/ner-re-pt/tree/master/datasets)_: Keeps the datasets used
* _[scripts](https://github.com/arop/ner-re-pt/tree/master/scripts)_:
    * _[extra](https://github.com/arop/ner-re-pt/tree/master/scripts/extra)_: some extra scripts not directly used
    * _[evaluation](https://github.com/arop/ner-re-pt/tree/master/scripts/evaluation)_: scripts to compute the evaluation of all tools, using the _[conlleval](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/conlleval)_ script
    * _[filter-harem](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem)_: scripts to manipulate HAREM dataset
        * _[harem-to-opennlp](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-opennlp)_: transform HAREM in OpenNLP input format
        * _[harem-to-standoff](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-standoff)_: transform HAREM in standoff format, used in spaCy
        * _[harem-to-stanford](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-stanford)_: transform HAREM in conll format, used in Stanford CoreNLP
        * _[src](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/src)_: source files for scripts
        * _[run-scripts](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/run-scripts)_: commands to run scripts
    * _[filter-sigarra](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-sigarra)_: scripts to manipulate SIGARRA dataset
        * _[sigarra-to-opennlp](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-sigarra/sigarra-to-opennlp)_: transform SIGARRA in OpenNLP input format
        * _[sigarra-to-standoff](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-sigarra/sigarra-to-standoff)_: transform SIGARRA in standoff format, used in spaCy
        * _[src](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-sigarra/src)_: source files for scripts
        * _[run-scripts](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-sigarra/run-scripts)_: commands to run scripts
* _[tools](https://github.com/arop/ner-re-pt/tree/master/tools)_:
    * _[nltk](https://github.com/arop/ner-re-pt/tree/master/tools/nltk)_: folder to keep NLTK related data/scripts
    * _[open-nlp](https://github.com/arop/ner-re-pt/tree/master/tools/open-nlp)_: folder to keep OpenNLP related data/scripts
    * _[spacy](https://github.com/arop/ner-re-pt/tree/master/tools/spacy)_: folder to keep spaCy related data/scripts
    * _[stanford-ner](https://github.com/arop/ner-re-pt/tree/master/tools/stanford-ner)_: folder to keep Stanford CoreNLP related data/scripts

All programs were intended to be ran across HAREM with four different categories:

* **Categories**: use only categories
* **Types**: use only types
* **Subtypes**: use only subtypes
* **Filtered**: use filtered categories

## Results for HAREM

Taking into account only the categories, the results, ordered by _F-measure_, were:
* **Stanford CoreNLP**: 56.10%
* **OpenNLP**: 53.63%
* **SpaCy**: 46.81%
* **NLTK**: 30.97%

Results for categories:

| Tool | Precision | Recall | F-measure |
| --- | --- | --- | --- |
| Stanford CoreNLP | 58.84% | 53.60% | 56.10% |
| OpenNLP | 55.43% | 51.94% | 53.63% |
| SpaCy | 51.21% | 43.10% | 46.81% |
| NLTK | 30.58% | 31.38% | 30.97% |

F-measure for all levels:

| Tool | Categories | Types | Subtypes | Filtered |
| --- | --- | --- | --- | --- | 
| Stanford CoreNLP | 56.10% | - | - | 61.10% |
| OpenNLP | 53.63% | 48.53% | 50.74% | 57.44% |
| SpaCy | 46.81% | 44.04% | 37.86% | 49.22% |
| NLTK | 30.97% | 28.82% | 21.91% | 32.12% |

## Performance

Average training time:

| Tool | Categories | Types | Subtypes | Filtered | All |
| --- | --- | --- | --- | --- | --- |
| Stanford CoreNLP | 11m40s | - | - | 5m09s | 11h13m |
| OpenNLP | 22s | 52s | 44s | 16s | 1h30 |
| SpaCy | 3m17s | 5m19s | 5m20s | 2m55s | 11h14m |
| NLTK | 2s + 1m56s + 5m55s | 2s + 5m23s + 5m54s | 2s + 4m25s + 5m52s | 2s + 1m12s + 5m58s | 24h30m |

**Notes:** The *All* column represents the amount of training time for every fold + repeats combined for all levels. It is important to note that Stanford CoreNLP only ran for *categories* and *filtered* level. And NLTK ran 3 different algorithms for each level, hence the high value for the *All* column.

## Results for SIGARRA News Corpus

| Tool | Precision | Recall | F-measure |
| --- | --- | --- | --- |
| Stanford CoreNLP | 90.26% | 83.31% | 86.64% |
| OpenNLP | 87.87% | 78.98% | 83.19% |
| SpaCy | 83.29% | 77.52% | 80.30% |
| NLTK | 60.50% | 69.53% | 64.70% |