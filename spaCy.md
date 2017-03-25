## Installing spaCy

Run command: `pip install -U spacy`

For more information, check [here](https://spacy.io/docs/usage/).

## HAREM to spacy input

Spacy requires standoff format for training. Since I previously converted HAREM to the [OpenNLP](https://github.com/arop/ner-re-pt/wiki/OpenNLP) format, I used it to convert to standoff. Main steps to convert from OpenNLP format to standoff:

For each sentence:

1. Search until \<START:tag\> tag
1. Save starting position
1. Delete matched tag
1. Search for \<END\> tag
1. Save end position
1. Delete matched tag
1. Save `standoff = (beginPos, endPos, tag)`
1. Repeat from step 1 until no matches occur
1. Output to a tab separated file

Note: the input file for converting OpenNLP to standoff, was subjected to sentence segmentation using [NLTK](https://github.com/arop/ner-re-pt/wiki/NLTK) prior to this algorithm. Check [folder](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-standoff) for more information.

## Training for NER

I used a [template script](https://github.com/explosion/spaCy/blob/master/examples/training/train_ner.py) as a baseline to train a NER model. Check actual script [here](https://github.com/arop/ner-re-pt/blob/master/tools/spacy/src/ner-train-spacy.py). 

The main changes were:
* The main algorithm for NER was changed from `EntityRecognizer` to `BeamEntityRecognizer` (since release 1.7)
* Gathering the training data from a standoff file and a text file and saving it to a list, in order to use it for training
* Changing the language from _en_ to _pt_
    * Since release 1.7 and because spacy does not yet have a portuguese pipeline, the load command is: `nlp = spacy.get_lang_class('pt')(path=None)`

## Performing NER

The data for performing NER, either the untagged text and the golden standard, was also converted from OpenNLP to standoff. The main steps to perform NER are:

* Load NER model
* Get testing data from files to a list
* Get the *same tokenization*
* Tag the untagged text
* Output both the golden data and the tagged text to CoNLL format

Check script [here](https://github.com/arop/ner-re-pt/blob/master/tools/spacy/src/ner-test-spacy.py).

## Average results

Check [this folder](https://github.com/arop/ner-re-pt/tree/master/scripts/evaluation/results/spacy) for all results.

Results after 4 repeats:

* **Categories:**
    * Precision: 49.39%
    * Recall: 40.03%
    * F-measure: 44.18%

* **Types:**
    * Precision: 47.63%
    * Recall: 36.59%
    * F-measure: 41.35%

* **Subtypes:**
    * Precision: 75.67%
    * Recall: 22.55%
    * F-measure: 34.49%

* **Filtered:**
    * Precision: 58.46%
    * Recall: 37.47%
    * F-measure: 45.56%

Note: to ensure correct results in evaluation, I used a [script](https://github.com/arop/ner-re-pt/blob/master/tools/spacy/outputs/check-equal.py) to show if there are any differences in the output and golden data, in terms of tokenization. In case of difference, I manually changed the files.

