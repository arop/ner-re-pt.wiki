## Steps to run Stanford NER with HAREM dataset

1. First download Stanford NER tool jar from its [webpage](http://nlp.stanford.edu/software/CRF-NER.html#Download).
1. Navigate to the path of the *stanford-ner.jar*.
1. Run command `java -cp stanford-ner.jar edu.stanford.nlp.ie.crf.CRFClassifier -prop <file.prop>`
    1. This command trains and generates a CRF model according to *file.prop*.
    1. *file.prop* specifies the training file and the features to be used in the training process.
1. Run command `java -cp stanford-ner.jar edu.stanford.nlp.ie.crf.CRFClassifier -loadClassifier <ner-model.ser.gz> -testFile <file_test.txt>`
    1. This command classifies the file *file_test.txt* using the CRF model generated in step 3.
    1. It also presents the evaluation regarding the **Precision**, **Recall** and **F1** for the multiple classes.

Check [folder](https://github.com/arop/ner-re-pt/tree/master/tools/stanford-ner) for more information.

## Stanford dataset format

File with each line having a token and the respective entity type, being `O` the tokens which are not an entity. Example:
> "I complained to Microsoft about Bill Gates."

> `I	O`

> `complained	O`

> `to	O`

> `Microsoft	ORGANIZATION`

> `about	O`

> `Bill	PERSON`

> `Gates	PERSON`

> `.	O`

## Convert HAREM dataset in Stanford NER input

In order to be able to run Stanford NER with the HAREM dataset as input, the dataset has to be converted in the correct format.
For conversion, used **corpus-processor**. [Download](https://github.com/dasdad/corpus-processor)

Steps:

1. Install ruby
1. Install corpus-processor ruby-gem
1. Change categories to be recognised ([example](https://github.com/arop/ner-re-pt/blob/master/scripts/filter-harem/harem-to-conll/ymls/cats.yml))
1. Run command: `corpus-processor process <input-file> <output-file> --categories=<file.yml>`

Check [folder](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-stanford) for more information.

## Average results

* **Categories**: 
    * Precision: 54.05%
    * Recall: 52.03%
    * F-measure: 53.02%

* **Filtered**:
    * Precision: 65.13%
    * Recall: 57.03%
    * F-measure: 60.81%

* **Types**:
    * Precision: 25.25%
    * Recall: 36.16%
    * F-measure: 29.74%

* **Subtypes**:
    * Precision: 26.46%
    * Recall: 22.74%
    * F-measure: 24.46%

**Note**: Since _types_ and _subtypes_ were too computationally demanding to run, a different _prop_ file was used in order to decrease the number of features and thus reduce the number of computational variables.