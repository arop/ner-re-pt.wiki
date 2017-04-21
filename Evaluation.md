In order to have a better, stable, comparable estimation of the output of the NER from all the tools, all output was converted to the conll format and evaluated using _[conlleval](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/conlleval)_ script. Also, **repeated 10-fold cross validation** was performed and then an average of the results was obtained.

All results can be accessed [here](https://github.com/arop/ner-re-pt/tree/master/scripts/evaluation).

## Steps

1. Get output from tools
1. Get golden data for each fold
1. Join both ([script](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/join-output-golden.sh))
1. Evaluate each fold ([scripts](https://github.com/arop/ner-re-pt/tree/master/scripts/evaluation/run-scripts))
1. Compute average for each repeat ([script](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/src/avg-results.py))
1. Compute global average ([script](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/src/avg-results-all.py))

## Computing average algorithm

* Get result files for each fold
* Save each result into a list with the accuracy and each category
* Create dictionary for each category
    * Using _categories_ as _keys_, and a list with _precision_, _recall_ and _fb1_
* For each result
    * Save averages
    * Save measures for each category
* Calculate average
* Calculate **macro-average** for _fb1_
* Print to file

Check script [here](https://github.com/arop/ner-re-pt/blob/master/scripts/evaluation/src/avg-results.py).
