## Installing NLTK

1. Install NLTK: run `sudo pip install -U nltk`
1. Install Numpy (optional): run `sudo pip install -U numpy`
1. Test installation: run `python` then type `import nltk`

For more information check [here](http://www.nltk.org/install.html).

## NLTK dataset format

The input dataset for training the NER model must contain a token per line, and having the POS tag and the NER tag with IOB tagging scheme. Leave blank line to separate sentences. Example from CoNLL 2002, dutch corpus:

> "Eddy Bonte is woordvoerder van Hogeschool."

> Eddy N B-PER

> Bonte N I-PER

> is V O

> woordvoerder N O

> van Prep O

> diezelfde Pron O

> Hogeschool N B-ORG

> . Punc O


## Convert HAREM dataset in NLTK input

In order to train a NER model in NLTK, the HAREM dataset had to be converted to the right format. 

Steps: 

1. Tokenize and POS tagging
    1. Remove all tags from HAREM dataset, in order to tokenize file
    1. Tokenize dataset using *nltk.tokenize.word_tokenizer* ([script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/src/tokenize_from_opennlp_format.py))
    1. Use the resulting tokenized text, perform POS tagging
        1. Train POS model using *floresta* corpus from *nltk.corpus* ([script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/src/create_pos_tagger_model.py))
        1. Tag resulting file from step 2 ([script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/src/pos-tagging-docs.py))
1. Tokenize keeping the entities
    1. Tokenize dataset using *nltk.tokenize.word_tokenizer* ([script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/src/tokenize_from_opennlp_format.py))
    1. Join tokenized entity tags
    1. Transform dataset, matching the entity tags using regex, giving tags to each token
        1. For token after entity tag give *B-tag*
        1. For token after first entity token (previous step), or after an Inside (I) token, give *I-tag*
        1. Give *O* tag for other tokens
1. Join POS tagged file with entity tagged file ([script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/src/join-pos-categories.py))
    1. Iterate through both files simultaneously
    1. For each line set *token POS-tag IOB-entity-tag*

The tokenizing with and without categories was done simultaneously.
Also, the golden test data was created in the conll format ([script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/src/out-conll-gold.py))

*Notes*: In order to get sentence segmentation, first it was performed sentence segmentation using *nltk* in the OpenNLP format. Then the file was used where a special tag (--SENTENCE--) was added and then replaced with a blank line.

## Train NER model with NLTK

To train a NER chunking model, [NLTK trainer](https://github.com/japerk/nltk-trainer) was used.

Steps:

1. Download [NLTK trainer](https://github.com/japerk/nltk-trainer)
1. (*Opcional*) Put training data in *nltk-data* folder
1. Run command for training using [*train_chunker.py*](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/train/train_chunker.py) ([command script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/train/run-nltk-train-conll.sh)):
    1. `python train_chunker.py <path-to-training-file> [--fileids <fileids>] [--reader <reader>] [--classifier <classifier]`
        1. *path-to-training-file*: specifies path to training file (or files) relative to *nltk-data* folder or current path. (file has to be in UTF-8 encoding)
        1. *fileids*: regex expression to match the files inside the *path-to-training-file*, (if no expression is given, all files will be used)
        1. *reader*: specify the reader for the corpus. In my case, since the corpus was in the Conll2002 iob format I chose *nltk.corpus.reader.conll.ConllChunkCorpusReader*. Note: For this reader I had to specify the categories used in the *[\_\_init\_\_.py](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/train/nltk_trainer/__init__.py)* file from *nltk-trainer*, using [script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/train/change_categories.py)
        1. *classifier*: specify the classifier to use, options: *Maxent*, *DecisionTree*, *NaiveBayes*

*Note*: conversion from 'ISO-8859-1' to 'UTF-8' encoding: `iconv -f ISO-8859-1 -t UTF-8 <input> > <output>`

Check [folder](https://github.com/arop/ner-re-pt/tree/master/tools/nltk) for more information.

## Perform NER 

Steps:

1. Load chunker model using *pickle*; `pickle.load(open(model_path))`
1. Load input dataset (already tokenized and POS-tagged, done in training step)
1. Perform NER; `chunker.parse(tagged)`
1. The parser returns the result in a tree format, which was converted to the CoNLL format using `nltk.chunk.util.tree2conlltags(ner_result)`
1. Output to file

Check script [here](https://github.com/arop/ner-re-pt/tree/master/tools/nltk/train/test_chunker.py).

## Average results:

Check all results [here](https://github.com/arop/ner-re-pt/tree/master/scripts/evaluation/results/nltk).

Results after 4 repeats:

* **Categories**: 
    * NaiveBayes:
        * Precision: 27.57% 
        * Recall: 28.31%
        * F-measure: 27.87%
    * Maxent:
        * Precision: 19.02% 
        * Recall: 0.51%
        * F-measure: 0.98%
    * DecisionTree:
        * Precision: 23.57% 
        * Recall: 22.17%
        * F-measure: 22.67%

* **Types**: 
    * NaiveBayes:
        * Precision: 27.34% 
        * Recall: 25.54%
        * F-measure: 26.36%
    * Maxent:
        * Precision: 7.38% 
        * Recall: 0.78%
        * F-measure: 1.41%
    * DecisionTree:
        * Precision: 19.86% 
        * Recall: 21.34%
        * F-measure: 20.35%

* **SubTypes**: 
    * NaiveBayes:
        * Precision: 19.59% 
        * Recall: 20.50%
        * F-measure: 19.78%
    * Maxent:
        * Precision: 0.17% 
        * Recall: 0.12%
        * F-measure: 0.13%
    * DecisionTree:
        * Precision: 23.16% 
        * Recall: 31.27%
        * F-measure: 25.87%

* **Filtered**:
    * NaiveBayes:
        * Precision: 27.62% 
        * Recall: 33.34%
        * F-measure: 30.09%
    * Maxent:
        * Precision: 14.44% 
        * Recall: 0.24%
        * F-measure: 0.48%
    * DecisionTree:
        * Precision: 27.36% 
        * Recall: 26.95%
        * F-measure: 27.02%

Note: to ensure correct results in evaluation, I used a [script](https://github.com/arop/ner-re-pt/blob/master/tools/nltk/outputs/check-equal.py) to show if there are any differences in the output and golden data, in terms of tokenization. In case of difference, I manually changed the files.