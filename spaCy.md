## Installing spaCy

Run command: `pip install -U spacy`

For more information, check [here](https://spacy.io/docs/usage/).

## HAREM to spacy input

spacy requires standoff format for training. Main steps to convert from OpenNLP format to standoff:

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

Note: the input file for converting OpenNLP to standoff, was subjected to sentence segmentation using nltk prior to this algorithm. Check [folder](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/harem-to-standoff) for more information.