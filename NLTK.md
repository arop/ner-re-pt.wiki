## Installing NLTK

1. Install NLTK: run `sudo pip install -U nltk`
1. Install Numpy (optional): run `sudo pip install -U numpy`
1. Test installation: run `python` then type `import nltk`

For more information check [here](http://www.nltk.org/install.html).

## NLTK dataset format

The input dataset for training the NER model must contain a token per line, and having the POS tag and the NER tag with BIO tagging scheme. Example from CoNLL 2002, dutch corpus:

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




