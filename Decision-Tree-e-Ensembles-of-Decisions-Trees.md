### O que é?

Árvore de Decisão Indutiva é um dos métodos de aprendizado simbólico mais amplamente utilizados e práticos para inferência indutiva.
É um método para aproximar funções discretas robustas a dados com ruído e que permite o aprendizado de expressões disjuntas. É descrito
um algoritmo extensamente estudado, o ID3, o qual dá preferência às árvores pequenas, evitando árvores grandes. Esta característica faz
uma espécie de generalização sobre os exemplos de aprendizado.
Este método de aprendizagem está entre os mais populares algoritmos de inferência indutiva e foi aplicado amplamente nas mais diversas
tarefas, como, por exemplo, diagnosticar casos médicos e avaliar o risco de crédito de candidatos a empréstimo.

### Como Funciona?

As árvores de decisão classificam instâncias partindo da raiz da árvore para algum nodo folha que fornece a classe da instância. Cada
nodo da árvore especifica o teste de algum atributo da instância, e cada arco alternativo que desce daquele nodo corresponde a um dos
possíveis valores deste atributo. Uma instância é classificada começando no nodo raiz da árvore e testa o atributo relacionado a este nodo e
segue o arco que corresponde ao valor do atributo na instância em questão. Este processo é repetido então para a sub-árvore abaixo até
chegar a um nodo folha

![](https://didatica.tech/wp-content/uploads/2020/07/image-3.png)

### Classe de problemas

Aprendizado utilizando árvore de decisão geralmente é mais indicado para problemas com as seguintes características:
* Instâncias são representadas através de pares atributo-valor. Instâncias são descritas por um conjunto fixo de atributos (por
exemplo: Temperatura) e seus respectivos valores (por exemplo: Quente). A situação mais fácil de aprendizado utilizando
árvore de decisão é quando cada atributo assume um número pequeno de possíveis valores disjuntos (por exemplo, Quente,
Moderado, Frio). Porém, extensões para o algoritmo básico permitem atribuir valores reais, por exemplo, representando
Temperatura numericamente.
* A função tem valores discretos. A árvore de decisão classifica com valores lógicos (Verdadeiro: sim ou Falso: não) para cada
exemplo. Métodos de árvore de decisão podem ser facilmente estendidos para funções com mais de dois valores possíveis. Uma
extensão mais significativa permite utilizar funções reais, entretanto a aplicação de árvores de decisão neste tipo de caso é
menos comum.
* Permitem descrições disjuntas. Como notado acima, árvores decisão naturalmente representam expressões disjuntas.
* Os dados de treinamento podem conter erros. As árvores de decisão são robustas a erros, tanto erros nas classificações dos
exemplos de treinamento, quanto erros nos valores dos atributos que descrevem estes exemplos.
* Os dados de treinamento podem conter valores de atributo indefinidos. Podem ser usados métodos de árvore de decisão até
mesmo quando alguns exemplos de treinamento têm valores desconhecidos (por exemplo, se a Umidade do dia é conhecida
somente em alguns dos exemplos de treinamento).
Muitos problemas práticos possuem estas características. Aprendizado utilizando árvore de decisão foi aplicado então a problemas como
classificar os pacientes médicos pela doença, causa de maus funcionamentos de equipamentos, e a probabilidade de candidatos a
empréstimo ficarem inadimplentes. Tais problemas, nos quais a tarefa é classificar exemplos em possíveis categorias discretas, são
frequentemente chamados de problemas de classificação.

Prós e Contras
Prós
* As árvores de decisão são fáceis de interpretar e visualizar.
* Ele pode capturar facilmente padrões não lineares.
* Requer menos pré-processamento de dados do usuário, por exemplo, não há necessidade de normalizar colunas.
* Pode ser usado para engenharia de recursos, como previsão de valores ausentes, adequado para seleção de variáveis.
* A árvore de decisão não tem suposições sobre a distribuição devido à natureza não paramétrica do algoritmo. (Fonte)
Contras
* Sensível a dados ruidosos. Ele pode sobrecarregar dados ruidosos.
* A pequena variação (ou variação) nos dados pode resultar em uma árvore de decisão diferente. Isso pode ser reduzido por algoritmos de bagging e boosting.
* As árvores de decisão são influenciadas pelo conjunto de dados de desequilíbrio, portanto, é recomendável equilibrar o conjunto de dados antes de criar a árvore de decisão.

fontes
* https://www.cin.ufpe.br/~pacm/SI/ArvoreDecisaoIndutiva.pdf