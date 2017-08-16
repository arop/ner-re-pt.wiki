This wiki documents the development process for [my master's thesis](http://hdl.handle.net/10216/106094), named **Named entity extraction from Portuguese web text**.

First, the HAREM dataset was used to perform NER using available tools, namely [[Stanford CoreNLP]], [[NLTK]], [[OpenNLP]] and [[spaCy]]. Repeated 10-fold cross validation was used to evaluate all tools, all results are present in this wiki. More info on the [[HAREM collection]] on its page.

After evaluation all tools with the baseline configuration, I performed a Hyperparameter study for each tool, this time using repeated holdout cross-validation.

I manually annotated a subset of SIGARRA news, generating a Portuguese corpus with 905 annotated news. And finally, I trained models with each tool with this dataset. More info on the [[SIGARRA News Corpus]] on its page.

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

All tools were intended to be ran across HAREM with four different entity levels:

* **Categories**: use only categories
* **Types**: use only types
* **Subtypes**: use only subtypes
* **Filtered**: use filtered categories (subset of categories)

