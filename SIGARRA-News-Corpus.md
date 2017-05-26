I manually annotated a subset of SIGARRA news, from its different domains, using the [brat](http://brat.nlplab.org) tool.

## Description

SIGARRA is the information system of the University of Porto (UP), where every organic unit has its own domain. SIGARRA has a news section so I manually annotated some them using the [BRAT tool](http://brat.nlplab.org/). First, the news were gathered from the information system and saved to a *csv* file with the attributes being: news id, title, subtitle, source url, content and published date. The gathered news go from 2016-12-14 to 2017-03-01.

Entity classes: *Hora* (Hour), *Evento* (Event), *Organizacao* (Organization), *Curso* (Course), *Pessoa* (Person), *Localizacao* (Location), *Data* (Date) and *UnidadeOrganica* (Organic Unit).

### Entities by SIGARRA domain

![Entities by SIGARRA domain](https://github.com/arop/ner-re-pt/blob/master/graphs/sigarra/entities-by-uo.png)

### Number of characters in news by SIGARRA domain

![Number of characters in news by SIGARRA domain](https://github.com/arop/ner-re-pt/blob/master/graphs/sigarra/boxplot-chars.png)

### Number of news by SIGARRA domain

![Number of news by SIGARRA domain](https://github.com/arop/ner-re-pt/blob/master/graphs/sigarra/number-news.png)