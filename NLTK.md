## Installing NLTK

1. Install NLTK: run `sudo pip install -U nltk`
1. Install Numpy (optional): run `sudo pip install -U numpy`
1. Test installation: run `python` then type `import nltk`

For more information check [here](http://www.nltk.org/install.html).

## NLTK dataset format

The input dataset for training the NER model must contain a token per line, and having the POS tag and the NER tag with IBO. Example from CoNLL 2002, dutch corpus:

> "Eddy Bonte is woordvoerder van Hogeschool."

> Eddy N B-PER

> Bonte N I-PER

> is V O

> woordvoerder N O

> van Prep O

> diezelfde Pron O

> Hogeschool N B-ORG

> . Punc O