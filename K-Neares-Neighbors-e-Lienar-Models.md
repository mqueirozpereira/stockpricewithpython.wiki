## K-Neares Neighbors
KNN(K — Nearest Neighbors) é um dos muitos algoritmos ( de aprendizagem supervisionada ) usado no campo de data mining e machine learning, ele é um classificador onde o aprendizado é baseado “no quão similar” é um dado (um vetor) do outro. O treinamento é formado por vetores de n dimensões.

### Como ele funciona?
* O funcionamento do KNN é bem simples, imagine que você tem dados de:
* imagens de bolinhas roxas
* imagens de bolinhas amarelas
* Uma imagem de uma bolinha que você não sabe se é roxa ou amarela, mas tem todos os dados sobre ela.

### Classes de Problemas e Vantagens e Desvantagens
O algoritmo KNN em geral obtém melhores resultados em uma baixa volumetria de dados. Caso tenha um aumento significativo de features no seu modelo, será necessária uma realimentação do seu modelo também em registros, ou seja, quanto mais colunas tivermos mais dados serão necessários, mas muito cuidado overfiting ocorrem quando estamos em uma matriz esparsa. Lembra que comentamos que a base deste modelo são medidas de distância? Então, em algoritmos que se baseiam em distância para classificar ou predizer valores será necessário um cuidado muito grande quando a escalabilidade de seus dados, ou seja, se tiver uma coluna com valores variando entre 1000 e 1000000 e outra coluna no mesmo dataset que tenha seu espaço entre 0 e 10, as distâncias destes será muito grande, gerando um resultado impreciso/incorreto. Para este tipo de algoritmo, indicamos a realização de um pré processo chamando redução de dimensionalidade (Dimensionality reduction), o mais conhecido é o PCA (Principal Component Analysis), que na forma mais simples irá alocar a representatividade dos valores das colunas entre um mesmo range, por exemplo entre 0 e 1. Lembrando que os números são infinitos dentro de suas escalas, permitindo assim esta representação dentro de um mesmo plano, desta forma obteremos resultados mais precisos e mais seguros, quando utilizarmos algoritmos que se baseiam em medidas de distância.

### Fazendo previsões com o KNN
A KNN faz previsões usando o conjunto de dados de treinamento diretamente.

As previsões são feitas para uma nova instância (x) pesquisando todo o conjunto de treinamento para as K instâncias mais semelhantes (os vizinhos) e resumindo a variável de saída para essas instâncias de K. Para a regressão, essa pode ser a variável de saída média; na classificação, esse pode ser o valor de classe do modo (ou mais comum).

Para determinar quais das instâncias do K no conjunto de dados de treinamento são mais semelhantes a uma nova entrada, uma medida de distância é usada. Para variáveis ​​de entrada de valor real, a medida de distância mais popular é a distância euclidiana .

A distância euclidiana é calculada como a raiz quadrada da soma das diferenças quadráticas entre um novo ponto (x) e um ponto existente (xi) em todos os atributos de entrada j.

_**Distância Euclidiana (x, xi) = sqrt (soma ((xj – xij) ^ 2))**_

Outras medidas populares de distância incluem:

* Distância de Hamming: Calcula a distância entre os vetores binários
* Manhattan Distance: Calcula a distância entre vetores reais usando a soma de sua diferença absoluta. Também chamado de City Block Distance
* Distância Minkowski: Generalização da distância Euclidiana e Manhattan


![](https://upload.wikimedia.org/wikipedia/commons/1/10/Iris_Flowers_Clustering_kMeans.svg)

### Exemplo de aplicação
[KNN - Notebook](https://www.kaggle.com/adityapatil673/classification-traits-of-a-poisonous-mushroom/notebook)

fontes: 
* https://inferir.com.br/artigos/algoritimo-knn-para-classificacao/
* https://portaldatascience.com/o-algoritmo-k-nearest-neighbors-knn-em-machine-learning/

## Linear Models
Algoritmo supervisionado de machine learning usado para estimar o valor de algo baseado em uma série de outros dados históricos, portanto olhando para o passado você pode “prever” o futuro.
Existem 2 tipos de regressão linear: simples e a múltipla.
* Regressão linear simples : refere-se quando temos somente uma variável independente (X) para fazermos a predição.
* Regressão linear múltipla: refere-se a várias variáveis independentes (X)usadas para fazer a predição.

### Quando aplicar?
Esse tipo de algoritmo é aplicado quando há uma boa correlação linear (positiva ou negativa) entre os dados, ou seja, quando o relacionamento ou associação entre os dados pode ser definido com uma reta.

**Mas o que é correlação?**
É uma medida estatística utilizada para calcular a associação entre os pontos.
Correlação Linear de Pearson: mede a correlação linear entre a nuvem de pontos. O resultado varia entre -1 e 1:
-1: Correlação linear perfeita negativa
1: Correlação linear perfeita positiva
0: Não tem correlação linear

![](https://miro.medium.com/max/700/1*7hpPonf1E0rUJ6xETLySKQ.png)


### Modelo Matemático

![Modelo Matemático](https://miro.medium.com/max/1400/0*E-6Yud1vgsM6pV6u)


### Exemplo de aplicação

[Notebook Regressão Linear](https://github.com/lauraDamacenoAlmeida/Enem_2016/blob/master/enem2016.ipynb)