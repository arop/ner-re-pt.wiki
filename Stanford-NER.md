Steps to run Stanford NER with HAREM dataset:

1. First download Stanford NER tool jar from its [webpage](http://nlp.stanford.edu/software/CRF-NER.html#Download).
2. Navigate to the path of the *stanford-ner.jar*.
3. Run command `java -cp stanford-ner.jar edu.stanford.nlp.ie.crf.CRFClassifier -prop file.prop`
    3.1. This command trains and generates a CRF model according to *file.prop*.
    3.2. *file.prop* specifies the training file and the features to be used in the training process.
4. Run command `java -cp stanford-ner.jar edu.stanford.nlp.ie.crf.CRFClassifier -loadClassifier ner-model.ser.gz -testFile file_test.txt`
    4.1. This command classifies the file *file_test.txt* using the CRF model generated in step 3.
    4.2. It also presents the evaluation regarding the **Precision**, **Recall** and **F1** for the multiple classes.

