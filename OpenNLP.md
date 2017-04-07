## Steps to run OpenNLP

1. Download OpenNLP [here](https://opennlp.apache.org/).
1. Run command to train model ([script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/train/run-open-nlp-train.sh)): `opennlp TokenNameFinderTrainer -model <model.bin> -lang <pt> -data <training_data.txt> -encoding <UTF-8>`
    1. *model.bin* - Output model name
    1. *pt* - Language of the model
    1. *training_data.txt* - Input dataset, in the right format, for training the NER model
    1. *UTF-8* - Encoding of the model
1. Run command to perform NER ([script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/train/run-open-nlp-ner.sh)): `opennlp TokenNameFinder <model.bin> < <corpus_test.txt> > <output file>`
    1. *model.bin* - Input model name
    1. *corpus_test.txt* - Input dataset, in the right format, for evaluating the NER model (**Note:** it has to be in **UTF-8**)
    1. *output file* - Output file for the tagged text
1. Run command to evaluate NER ([script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/train/run-open-nlp-test.sh)): `opennlp TokenNameFinderEvaluator -encoding <UTF-8> -model <model.bin> -data <corpus_test.txt>`
    1. *model.bin* - Input model name
    1. *corpus_test.txt* - Input dataset, in the right format, for evaluating the NER model
    1. *UTF-8* - Encoding of the model

Check [folder](https://github.com/arop/ner-re-pt/tree/master/tools/open-nlp) for more information.

## OpenNLP dataset format

File with sentences separated with a new line character. Entities separated with a `<Start:tag-name>` and `<END>` tags. Example:

> `<START:person> Pierre Vinken <END> , 61 years old , will join the board as a nonexecutive director Nov. 29 .`

> `Mr . <START:person> Vinken <END> is chairman of Elsevier N.V. , the Dutch publishing group .`

> `<START:person> Rudolph Agnew <END> , 55 years old and former chairman of Consolidated Gold Fields PLC , was named a director of this British industrial conglomerate . `

## Convert HAREM dataset to OpenNLP format

### Step 1 - Change tags

Using `re` *python* library, replace `<EM>` tags with appropriate `<START>` tags, and `</EM>` tags with `<END>` tags:

`newdata = re.sub(r"<EM CATEG=\"(\w+)\">", r"<START:\1>", newdata)`

`newdata = newdata.replace("</EM>","<END>")`

Check [folder](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-opennlp) for this process.

### Step 2 - Sentence segmentation

After replacing the tags, sentence segmentation has to be performed. NLTK was used for this effect, in [this script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/src/sentence-segmentation.py). 

Since the segmentation was not perfect, I had to join faulty segmentations using [this script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/src/join-faulty-sentences.py).

Then, since the _start_ and _end_ tags __must__ have a space before and after the tag (or else it **won't** work), I did that using [this script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/src/clean-doc.py). 

Finally, in order to provide the input for the OpenNLP's _TokenNameFinder_, I removed the tags from the test set, check the script [here](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/src/output-no-tags.py).

## OpenNLP to Conll

In order to evaluate the results using the _[conlleval](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/src/output-no-tags.py)_ script, I had to convert the OpenNLP's output to Conll. Check [here](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/src/tokenize_from_opennlp_format.py) for the script.

## Average results

Check [this folder](https://github.com/arop/ner-re-pt/tree/master/scripts/evaluation/results/open-nlp) for all results.

Results after 4 repeats: 

* **Categories**: 
    * Precision: 52.47%
    * Recall: 49.03%
    * F-measure: 50.66%

* **Types**:
    * Precision: 46.95%
    * Recall: 40.67%
    * F-measure: 43.54%

* **Subtypes**:
    * Precision: 68.25%
    * Recall: 36.07%
    * F-measure: 46.97%

* **Filtered**:
    * Precision: 65.40%
    * Recall: 45.64%
    * F-measure: 53.59%

Note: to ensure correct results in evaluation, I used a [script](https://github.com/arop/ner-re-pt/blob/master/tools/open-nlp/outputs/check-equal.py) to show if there are any differences in the output and golden data, in terms of tokenization. In case of difference, I manually changed the files.