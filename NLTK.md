## Installing NLTK

1. Install NLTK: run `sudo pip install -U nltk`
1. Install Numpy (optional): run `sudo pip install -U numpy`
1. Test installation: run `python` then type `import nltk`

For more information check [here](http://www.nltk.org/install.html).

## NLTK dataset format

The input dataset for training the NER model must contain a token per line, and having the POS tag and the NER tag with BIO tagging scheme. Leave blank line to separate sentences. Example from CoNLL 2002, dutch corpus:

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
    1. Tokenize dataset using *nltk.tokenize.word_tokenizer* 
    1. Use the resulting tokenized text, perform POS tagging
        1. Train POS model using *floresta* corpus from *nltk.corpus*
        1. Tag resulting file from step 2
1. Tokenize keeping the entities
    1. Tokenize dataset using *nltk.tokenize.word_tokenizer* 
    1. Join tokenized entity tags
    1. Transform dataset, matching the entity tags using regex, giving tags to each token
        1. For token after entity tag give *B-tag*
        1. For token after first entity token (previous step) give *I-tag*
        1. Give *O* tag for other tokens
1. Join POS tagged file with entity tagged file
    1. Iterate through both files simultaneously
    1. For each line set *token POS-tag BIO-entity-tag*

*Notes*: In order to get sentence segmentation, first it was performed sentence segmentation using *nltk* in the OpenNLP format. Then the file was used where a special tag (--SENTENCE--) was added and then replaced with a blank line.

## Train NER model with NLTK

To train a NER chunking model, [NLTK trainer](https://github.com/japerk/nltk-trainer) was used.

Steps:

1. Download [NLTK trainer](https://github.com/japerk/nltk-trainer)
1. Put training data in *nltk-data* folder
1. Run command for training using *train_chunker.py*:
    1. `python train_chunker.py <path-to-training-file> [--fileids <fileids>] [--reader <reader>] [--classifier <classifier] [--fraction <fraction>]`
        1. *path-to-training-file*: specifies path to training file (or files) relative to *nltk-data* folder. (file has to be in UTF-8 encoding)
        1. *fileids*: regex expression to match the files inside the *path-to-training-file*, (if no expression is given, all files will be used)
        1. *reader*: specify the reader for the corpus. In my case, since the corpus was in the Conll2002 iob format I chose *nltk.corpus.reader.conll.ConllChunkCorpusReader*. Note: For this reader I had to specify manually the categories used in the *\_\_init\_\_.py* file from *nltk-trainer*
        1. *classifier*: specify the classifier to use, options: *Maxent*, *DecisionTree*, *NaiveBayes*
        1. *fraction*: specifies the fraction of the corpus to use for training (default=1.0)

Note: conversion from 'ISO-8859-1' to 'UTF-8' encoding: `iconv -f ISO-8859-1 -t UTF-8 <input> > <output>`

Check [folder](https://github.com/arop/ner-re-pt/tree/master/tools/nltk) for more information.

## Average results:

* **Categories**:
    * NaiveBayes:
        * IOB accuracy: 81.7%
        * Precision: 32.8% 
        * Recall: 35.7%
        * F-measure: 34.2%
    * Maxent:
        * IOB accuracy: 80.3%
        * Precision: 2.7% 
        * Recall: 0.2%
        * F-measure: 0.4%
    * DecisionTree:
        * IOB accuracy: 83.4%
        * Precision: 20.2% 
        * Recall: 18.2%
        * F-measure: 19.4%

* **Types**:
    * NaiveBayes:
        * IOB accuracy: 82.3%
        * Precision: 32.2% 
        * Recall: 32.9%
        * F-measure: 32.5%
    * Maxent:
        * IOB accuracy: 80.9%
        * Precision: 9.1% 
        * Recall: 1.0%
        * F-measure: 1.8%
    * DecisionTree:
        * IOB accuracy: 84.2%
        * Precision: 20.2% 
        * Recall: 19.1%
        * F-measure: 19.6%

* **SubTypes**:
    * NaiveBayes:
        * IOB accuracy: 90.5%
        * Precision: 25.9% 
        * Recall: 32.9%
        * F-measure: 29.0%
    * Maxent:
        * IOB accuracy: 89.3%
        * Precision: 1.1% 
        * Recall: 1.4%
        * F-measure: 1.2%
    * DecisionTree:
        * IOB accuracy: 90.3%
        * Precision: 30.6% 
        * Recall: 31.5%
        * F-measure: 31.0%

* **Filtered**:
    * NaiveBayes:
        * IOB accuracy: 84.7%
        * Precision: 34.5% 
        * Recall: 43.9%
        * F-measure: 38.6%
    * Maxent:
        * IOB accuracy: 85.6%
        * Precision: 1.6% 
        * Recall: 0.1%
        * F-measure: 0.2%
    * DecisionTree:
        * IOB accuracy: 88.2%
        * Precision: 25.6% 
        * Recall: 23.2%
        * F-measure: 24.3%