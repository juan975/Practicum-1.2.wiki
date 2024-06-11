![](https://miro.medium.com/v2/resize:fit:1400/1*-dNH8WI8Oy3etClaRvRCgw.png)

Es especialmente conocido por su amplia colección de corpus y recursos lingüísticos. Ofrece acceso a una variedad de corpus etiquetados y recursos léxicos que pueden ser útiles para tareas de procesamiento de lenguaje natural, como análisis de sentimientos, clasificación de texto, y más. Además, NLTK proporciona herramientas para el procesamiento de texto, tokenización, análisis gramatical, entre otros.

## Natural Language Toolkit (NLTK)

NLTK es una plataforma líder para crear programas Python para trabajar con datos del lenguaje humano. Proporciona interfaces fáciles de usar para [más de 50 corpus y recursos léxicos](https://www.nltk.org/nltk_data/) como WordNet, junto con un conjunto de bibliotecas de procesamiento de texto para clasificación, tokenización, derivación, etiquetado, análisis y razonamiento semántico, contenedores para bibliotecas de PNL de potencia industrial, y un [foro de discusión](https://groups.google.com/group/nltk-users) activo .

## Algunas cosas simples que puedes hacer con NLTK
Tokenizar y etiquetar algún texto:

´´´python
>>> import nltk
>>> sentence = """At eight o'clock on Thursday morning
... Arthur didn't feel very good."""
>>> tokens = nltk.word_tokenize(sentence)
>>> tokens
['At', 'eight', "o'clock", 'on', 'Thursday', 'morning',
'Arthur', 'did', "n't", 'feel', 'very', 'good', '.']
>>> tagged = nltk.pos_tag(tokens)
>>> tagged[0:6]
[('At', 'IN'), ('eight', 'CD'), ("o'clock", 'JJ'), ('on', 'IN'),
('Thursday', 'NNP'), ('morning', 'NN')]
´´´

Identificar entidades nombradas:
´´´
>>> entities = nltk.chunk.ne_chunk(tagged)
>>> entities
Tree('S', [('At', 'IN'), ('eight', 'CD'), ("o'clock", 'JJ'),
           ('on', 'IN'), ('Thursday', 'NNP'), ('morning', 'NN'),
       Tree('PERSON', [('Arthur', 'NNP')]),
           ('did', 'VBD'), ("n't", 'RB'), ('feel', 'VB'),
           ('very', 'RB'), ('good', 'JJ'), ('.', '.')])
´´´

Mostrar un árbol de análisis:
´´´
>>> from nltk.corpus import treebank
>>> t = treebank.parsed_sents('wsj_0001.mrg')[0]
>>> t.draw()
´´´