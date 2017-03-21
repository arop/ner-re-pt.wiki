Welcome to the ner-re-pt wiki!

This wiki documents the development process for my master's thesis. Firstly, the HAREM dataset was used to perform NER using available tools, namely *Stanford NER*, *NLTK*, *OpenNLP* and *spaCy*.

Main repository folders:

* _brat_: annotation tool and annotated SIGARRA's news
* _datasets_: Keeps the datasets used
* _scripts_:
    * _extra_: scripts not yet used
    * _evaluation_: scripts to compute the evaluation of all tools, using the _[conlleval](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/conlleval)_ script
    * _filter-harem_: scripts to manipulate HAREM dataset
        * _harem-to-opennlp_: transform HAREM in opennlp input format
        * _harem-to-standoff_: transform HAREM in standoff format, used in spacy
        * _harem-to-stanford_: transform HAREM in conll format, used in stanfordNER
        * _src_: source files for scripts
        * _run-scripts_: commands to run scripts
* _tools_:
    * _nltk_: folder to keep nltk related data/scripts
    * _open-nlp_: folder to keep open-nlp related data/scripts
    * _spacy_: folder to keep spacy related data/scripts
    * _stanford-ner_: folder to keep stanford NER related data/scripts

All programs were intended to be ran across HAREM with four different categories:

* **Categories**: use only categories
* **Types**: use only types
* **Subtypes**: use only subtypes
* **Filtered**: use filtered categories