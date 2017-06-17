## Installing spaCy

Run command: `pip install -U spacy`

Version used: 1.7.2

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

| **Level**    	| **Precision**	| **Recall** 	| **F-measure**	|
|:------------	|-----------	|--------	|-----------	|
| Categories 	| 51.21%    	| 43.10% 	| 46.81%    	|
| Types      	| 49.76%    	| 39.50% 	| 44.04%    	|
| Subtypes   	| 79.21%    	| 24.88% 	| 37.86%    	|
| Filtered   	| 61.60%    	| 41.16% 	| 49.22%    	|

Note: to ensure correct results in evaluation, I used a [script](https://github.com/arop/ner-re-pt/blob/master/tools/spacy/outputs/check-equal.py) to show if there are any differences in the output and golden data, in terms of tokenization. In case of difference, I manually changed the files.

## Hyperparameter study

For this tool, I decided to check the influence of 1 hyperparameter: **iterations**. The results are the following:

**Iterations** (*default: 10*)

| Value | Categories | Types | Subtypes | Filtered |
| --- | --- | --- | --- | --- | 
| *10* | *45.70%* 	| *44.48%* 	| *39.07%* 	| *46.96%* |
| 20 | 45.71% 		| 44.96% 	| 40.31% 	| 47.63% |
| 30 | 46.07% 		| 45.11% 	| 41.03% 	| 47.65% |
| 40 | 46.20% 		| 45.05% 	| 41.15% 	| 48.42% |
| 50 | 46.14% 		| 45.08% 	| 41.55% 	| 47.84% |
| 60 | 46.33% 		| 45.13% 	| 41.33% 	| 48.38% |
| 70 | 46.57% 		| 45.17% 	| 41.62% 	| 48.73% |
| 80 | 46.43% 		| 45.17% 	| 42.09% 	| 48.57% |
| 90 | 46.51% 		| **45.48%** 	| 42.00% 	| 48.26% |
| 100 | 46.21% 		| 45.48% 	| 42.11% 	| 48.37% |
| 110 | **46.60%** 	| 45.27% 	| **42.46%** 	| **49.30%** |
| 120 | 46.13% 		| 45.48% 	| 41.79% 	| 49.09% |

![spacy iterations graph](https://github.com/arop/ner-re-pt/blob/master/graphs/hyperparameters/spacy/spacy-iter.png)

## Results for SIGARRA News Corpus

**Repeated holdout**

| Iterations | Precision | Recall | F-measure |
| ---------- | --------- | ------ | --------- |
| *10*      | *84.11%*  | *74.75%* | *79.16%* |
| 110        | 83.29%    | 77.52% | 80.30%    |

**Repeated 10-fold cross validation**

| Iterations | Precision | Recall | F-measure |
| ---------- | --------- | ------ | --------- |
| *10*      | *84.85%*  | *75.58%* | *79.95%* |
| 110        | 83.95%    | 78.76% | 81.27%    |

## Resources

Get the generated models in the [[Resources]] page.