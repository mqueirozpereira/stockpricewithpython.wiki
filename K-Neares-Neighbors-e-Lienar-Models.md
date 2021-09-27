## K-Neares Neighbors
KNN(K — Nearest Neighbors) é um dos muitos algoritmos ( de aprendizagem supervisionada ) usado no campo de data mining e machine learning, ele é um classificador onde o aprendizado é baseado “no quão similar” é um dado (um vetor) do outro. O treinamento é formado por vetores de n dimensões.

### Como ele funciona?
* O funcionamento do KNN é bem simples, imagine que você tem dados de:
* imagens de bolinhas roxas
* imagens de bolinhas amarelas
* Uma imagem de uma bolinha que você não sabe se é roxa ou amarela, mas tem todos os dados sobre ela.

### Classes de Problemas e Vantagens e Desvantagens
O algoritmo KNN em geral obtém melhores resultados em uma baixa volumetria de dados. Caso tenha um aumento significativo de features no seu modelo, será necessária uma realimentação do seu modelo também em registros, ou seja, quanto mais colunas tivermos mais dados serão necessários, mas muito cuidado overfiting ocorrem quando estamos em uma matriz esparsa. Lembra que comentamos que a base deste modelo são medidas de distância? Então, em algoritmos que se baseiam em distância para classificar ou predizer valores será necessário um cuidado muito grande quando a escalabilidade de seus dados, ou seja, se tiver uma coluna com valores variando entre 1000 e 1000000 e outra coluna no mesmo dataset que tenha seu espaço entre 0 e 10, as distâncias destes será muito grande, gerando um resultado impreciso/incorreto. Para este tipo de algoritmo, indicamos a realização de um pré processo chamando redução de dimensionalidade (Dimensionality reduction), o mais conhecido é o PCA (Principal Component Analysis), que na forma mais simples irá alocar a representatividade dos valores das colunas entre um mesmo range, por exemplo entre 0 e 1. Lembrando que os números são infinitos dentro de suas escalas, permitindo assim esta representação dentro de um mesmo plano, desta forma obteremos resultados mais precisos e mais seguros, quando utilizarmos algoritmos que se baseiam em medidas de distância.

### Exemplo de aplicação
[KNN - Notebook](https://www.kaggle.com/adityapatil673/classification-traits-of-a-poisonous-mushroom/notebook)

fonte: https://inferir.com.br/artigos/algoritimo-knn-para-classificacao/

## Linear Models
Algoritmo supervisionado de machine learning usado para estimar o valor de algo baseado em uma série de outros dados históricos, portanto olhando para o passado você pode “prever” o futuro.
Existem 2 tipos de regressão linear: simples e a múltipla.
* Regressão linear simples : refere-se quando temos somente uma variável independente (X) para fazermos a predição.
* Regressão linear múltipla: refere-se a várias variáveis independentes (X)usadas para fazer a predição.

### Quando aplicar?
Esse tipo de algoritmo é aplicado quando há uma boa correlação linear (positiva ou negativa) entre os dados, ou seja, quando o relacionamento ou associação entre os dados pode ser definido com uma reta.

![Modelo Matemático](https://miro.medium.com/max/1400/0*E-6Yud1vgsM6pV6u)


### Exemplo de aplicação

[Notebook Regressão Linear](https://github.com/lauraDamacenoAlmeida/Enem_2016/blob/master/enem2016.ipynb)