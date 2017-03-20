## Steps to run OpenNLP

1. Download OpenNLP [here](https://opennlp.apache.org/)
1. Run command to train model: `opennlp TokenNameFinderTrainer -model <model.bin> -lang <pt> -data <training_data.txt> -encoding <UTF-8>`
    1. *model.bin* - Output model name
    1. *pt* - Language of the model
    1. *training_data.txt* - Input dataset, in the right format, for training the NER model
    1. *UTF-8* - Encoding of the model
1. Run command to perform NER: `opennlp TokenNameFinderEvaluator -encoding <UTF-8> -model <model.bin> -data <corpus_test.txt>`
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

Using `re` *python* library, replace `<EM>` tags with appropriate `<START>` tags, and `</EM>` tags with `<END>` tags:

`newdata = re.sub(r"<EM CATEG=\"(\w+)\">", r"<START:\1>", newdata)`

`newdata = newdata.replace("</EM>","<END>")`

Check [folder](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-opennlp) for this process.

__NOTES__: _start_ and end tags __must__ have a space before and after the tag, or else it won't work.

## Average results

* **Categories**: 
    * Precision: 63.96%
    * Recall: 55.32%
    * F-measure: 59.31%

* **Types**:
    * Precision: 57.80%
    * Recall: 45.41%
    * F-measure: 50.85%

* **Subtypes**:
    * Precision: 78.39%
    * Recall: 34.38%
    * F-measure: 47.57%

* **Filtered**:
    * Precision: 78.19%
    * Recall: 49.84%
    * F-measure: 60.80%