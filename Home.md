Welcome to the licenses wiki!

## Implicidade da licença

Sobre os [*reports*](https://github.com/digital-guard/licenses/tree/master/reports), diversos países adotam o princípio [*Ignorantia juris non excusat*](https://en.wikipedia.org/wiki/Ignorantia_juris_non_excusat). Neste contexto,  a noção lógica de "licença implícita"  se equipara funcionalmente à noção de "licença explícita". Fazemos essa equiparação através da atribuição de uma [família de licença](https://github.com/digital-guard/licenses/blob/master/data/families.csv) na conclusão de cada relatório. Eventualmente se a equiparação funcional com CC0 for integral, podemos usar PDM. 

Exemplo da legislação brasileira, que adota o princípio: conforme do Art. 3º da [Lei daIntrodução de 1942](https://www.lexml.gov.br/urn/urn:lex:br:federal:decreto.lei:1942-09-04;4657), "Ninguém se escusa de cumprir a lei, alegando que não a conhece". 

## Nomenclatura dos arquivos em data/report

Explicando a sintaxe dos arquivos através de exemplos.
 
Conteúdo do relatório:
* `implied-*.md` licença implícita de *datasets*, o relatório destaca as evidências e fornece a interpretação jurídica da licença equivalente. 
* `implied-lex*.md` *datasets* (direta ou indiretamente) contidos em *documentos legislativos* (lex).
* `implied-govWorks*.md` *datasets* (direta ou indiretamente) produzidos por agentes da administração pública (agentes governamentais).
 
Jurisdição abordada no relatório:
* `implied-*-BR-*.md`: país Brasil (esfera federal ou geral para todas as esferas).
* `implied-*-IT-*.md`: país Itália.
* `implied-*-BR-SP-*.md`: estado SP do país Brasil.
* `implied-*-BR-SP-Campinas*.md`: município Campinas do estado SP do país Brasil.
* `implied-*-BR_estadual-*.md`: país Brasil, esfera estadual (genérica para todos os estados).
* `implied-*-BR_municipal-*.md`: país Brasil, esfera municipal (genérica para todos os municípios).

Versão do relatório: apesar de controlada por git, o número principal (v1, v2, etc.) fica registrado para citações diretas, e dupla convivência das versões antigas e novas. O endoço, interpretação, etc. é relativo à versão maior.
* `implied-*-v1.md`: versão 1.X.Y.
* `implied-*-v2.md`: versão 2.X.Y.

## Atribuição implícita 

É atribuída uma família, não uma licença. Para o usuário final o que vale é o "efeito da licença", independente de ser explícita, implícita, dada pelo autor ou dada por quem interpretou a Lei. Se for atribuída licença, a equivalência é relativa aos "efeitos para o usuário final" não ao processo ou origem da atribuição.

### CC0-family considerations

&nbsp;&nbsp; (from [Augusto Herrmann's comments](https://github.com/ppKrauss/licenses/issues/7#issue-155037695))

The reports in this repository on implied licenses argue that, when some legislation puts content in some form of *public domain*, it is to be considered *equivalent to [CC0](https://creativecommons.org/choose/zero/)*.

This is, however, not how Creative Commons Zero is supposed to work. While the end result may be quite similar, the process is very different. In order for some work to be licensed under CC0, the licensor must first be legally the holder of some form of copyright over said work. For cases where copyright over the work is non-existent, or otherwise the work is in the public domain by law or by definition, one must use instead the [Public Domain Mark](https://creativecommons.org/publicdomain/mark/1.0/). The party using the Public Domain Mark is not an author, licensor or holder of the work, and is labelled as just an "identifier" instead, i.e. someone has done some sort of analysis on the provenance of said work and has determined that is is indeed in the public domain.

This difference is documented in the [Creative Commons FAQ](https://wiki.creativecommons.org/wiki/CC0_FAQ#What_is_the_difference_between_CC0_and_the_Public_Domain_Mark_.28.22PDM.22.29.3F) and they also have a [chart comparing CC0 to PDM](https://wiki.creativecommons.org/wiki/CC0_PDM_comparison_chart).

In conclusion, considering Creative Commons own orientation, implied licenses where some work is determined to be in the public domain because of some legislation should be deemed equivalent to the PDM, not CC0.


