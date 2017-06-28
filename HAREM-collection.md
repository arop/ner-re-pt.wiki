All of HAREM's resources can be downloaded [here](http://www.linguateca.pt/HAREM/PacoteRecursosSegundoHAREM.zip), which includes the dataset and the golden collection, all of the participants results and extra programs available in the HAREM conference.

It is comprised of 129 annotated documents. With texts in both native Portuguese (pt-PT, ~60%) and brazilian Portuguese (pt-BR, ~40%).

## HAREM categories, types and subtypes
* **ABSTRACAO**: DISCIPLINA, ESTADO, IDEIA, NOME, OUTRO
* **ACONTECIMENTO**: EFEMERIDE, EVENTO, ORGANIZADO, OUTRO
* **COISA**: CLASSE, MEMBROCLASSE, OBJECTO, SUBSTANCIA, OUTRO
* **LOCAL**: FISICO (*ILHA*, *AGUACURSO*, *PLANETA*, *REGIAO*, *RELEVO*, *AGUAMASSA*, *OUTRO*), HUMANO (*RUA*, *PAIS*, *DIVISAO*, *REGIAO*, *CONSTRUCAO*, *OUTRO*), VIRTUAL (*COMSOCIAL*, *SITIO*, *OBRA*, *OUTRO*), OUTRO
* **OBRA**: ARTE, PLANO, REPRODUZIDA, OUTRO
* **ORGANIZACAO**: ADMINISTRACAO, EMPRESA, INSTITUICAO, OUTRO
* **PESSOA**: CARGO, GRUPOCARGO, GRUPOIND, GRUPOMEMBRO, INDIVIDUAL, MEMBRO, POVO, OUTRO
* **TEMPO**: DURACAO, FREQUENCIA, GENERICO, TEMPO_CALEND (*HORA*, *INTERVALO*, *DATA*, *OUTRO*), OUTRO
* **VALOR**: CLASSIFICACAO, MOEDA, QUANTIDADE, OUTRO
* **OUTRO**

Table form [here](http://www.linguateca.pt/aval_conjunta/HAREM/tabela.html).

Examples for each one [here](http://www.linguateca.pt/aval_conjunta/HAREM/ExemplarioSegundoHAREM.pdf).

## HAREM collection filter method

Used [lxml](http://lxml.de/) for XML related methods.

1. Strip tags from unnecessary categories, types and subtypes (for filtered level)
    1. Removed categories: ['OBRA','COISA','ABSTRACCAO','OUTRO']
    1. Removed types: ['CARGO','GRUPOCARGO','GRUPOMEMBRO','MEMBRO','GRUPOIND','POVO', 'EFEMERIDE','VIRTUAL']
    1. Removed subtypes: ['REGIAO','OUTRO','AGUAMASSA','AGUACURSO','RELEVO','PLANETA','ADMINISTRACAO']
1. For the remaining elements, remove unnecessary attributes
    1. Removed: ['TIPO','SUBTIPO','COREL','TIPOREL','ID','COMENT']
1. Stripped OMITIDO tag and everything inside it
1. Deal with multiple category, type or subtype assignments 
    1. Select the first option in each alternative
1. Deal with the ALT tag ([script](https://github.com/arop/ner-re-pt/blob/master/scripts/filter-harem/src/filter_alt_tags.py))
    1. Select all ALT tags
    1. For the ALT tags which don't have entities inside, select the first alternative
    1. For the rest, calculate the number of entities inside each alternative and select the alternative which has the highest number of entities
    1. Strip all ALT tags
1. Output to file

Other processes:
* Remove unwanted spaces ([script](https://github.com/arop/ner-re-pt/blob/master/scripts/filter-harem/src/remove_unwanted_spaces.py))
* Split dataset between train and test sets ([script](https://github.com/arop/ner-re-pt/blob/master/scripts/filter-harem/src/split_train_test.py))
* To output dataset with only categories, only types or only subtypes, set the category to the desired level
* Replace `&` with `&amp;`

Check [scripts for filtration folder](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/src). Use [these commands](https://github.com/arop/ner-re-pt/tree/master/scripts/filter-harem/run-scripts) to run the scripts.