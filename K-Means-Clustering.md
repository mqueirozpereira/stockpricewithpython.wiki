### O que é

O processo para agrupamento de dados se baseia no conceito de similaridade, ou seja, a ideia principal é encontrar itens semelhantes de acordo com seus atributos.

Por exemplo, dado um determinado registro em um conjunto de dados, é calculada uma distância entre os valores dos seus atributos com os demais, tendo como objetivo encontrar similaridade entre esses registros levando em consideração o fato de que determina a similaridade entre os registros é o cálculo de distância.
Existem diversos métodos para o cálculo de distância entre os dados e saber qual deve ser utilizado vai depender da sua aplicação, à medida que os dados foram gerados entre outros detalhes.
O agrupamento é uma técnica bastante útil para diversos cenários e uma aplicação interessante é quando se deseja encontrar estruturas similares em um conjunto de dados onde não possui classes.
Essa informação pode ser utilizada por outra técnica ou algoritmo que precise dessa informação de classes ou rótulos para gerar um modelo, somada com o agrupamento de dados temos uma técnica base para identificar valores anômalos ou outliers.
De forma bem simples, alguns métodos fazem um agrupamento nos dados e concentram em identificar os pontos que mais se distanciam do grupo.
### Formas
Existem diferentes tipos de grupos ou cluster e cada um é adequado para um determinado cenário.
* Exclusive Cluster ou Grupo Exclusivo se refere a um tipo de agrupamento onde os registros são exclusivos ,ou seja, cada registro pertence a um único grupo.
* Overlapping Cluster ou Cluster Sobreposto se refere a um tipo de agrupamento onde os registros podem pertencer a mais de um grupo ou cluster, diferente do Exclusive Cluster conforme já explicamos onde os registros pertencem a somente um grupo.
* Hierarchial Cluster ou Cluster hierárquico se refere a um tipo de agrupamento onde possui uma hierarquia entre os grupos. Os registros podem ser agrupados em grupos que podem conter subgrupos contendo outros registros.

### Como funciona

O K-means é um algoritmo do tipo não supervisionado, ou seja, que não trabalha com dados rotulados, em que o objetivo desse algoritmo é encontrar similaridades entre os dados e agrupá-los conforme o número de cluster passado pelo argumento k.
Este utiliza um método simples e eficiente baseado no conceito de distância conforme explicado acima.
O algoritmo de forma iterativa atribui os pontos de dados ao grupo que representa a menor distância, ou seja, ao grupo de dados que seja mais similar.
O processo executado pelo K-Means é composto por quatro etapas:
* Inicialização: nesta fase o algoritmo gera de forma aleatória k centroids, onde o número de centroids é representado ao parâmetro k. Estes centroids são pontos de dados que serão utilizados, como o nome sugere, de pontos centrais dos clusters.
* Atribuição do Cluster: Nesta etapa é calculado a distância entre todos os pontos de dados e cada um dos centroids. Cada registro será atribuído ao centroid ou cluster que tem a menor distância. O cálculo de distância é utilizado através da distância Euclidiana. Finalizando esta etapa com os dados divididos conforme o número de centroids estipulado pelo argumento k.
* Movimentação dos Centróids: Uma vez que os pontos de dados foram atribuídos aos clusters conforme sua distância, o próximo passo é recalcular o valor dos centróides. Nesta etapa é calculada a média dos valores dos pontos de dados de cada cluster e o valor médio será o novo centróide. O termo movimentação se refere a alteração da localização do centróide em um plano se pensarmos em um gráfico.
* Otimização do k-médias: Podemos chamar esse algoritmo de K-médias, alias, tem gente que só conhece com esse nome. Eu prefiro K-means mesmo. Na fase final da execução do K-means as fases Atribuição ao Cluster e Movimentação de Centroids são repetidas até o cluster se tornar estático ou algum critério de parada tenha sido atingido. O cluster se torna estático quando nenhum dos pontos de dados alteram de cluster. Um critério de parada pode ser o número de iterações máximas que o algoritmo irá fazer durante a fase de otimização.

### Problemas, vantagens e desvantagens

Um problema muito comum encontrado, é quanto a escolha do número de clusters que precisamos dividir nossos dados.É de extrema importância a correta escolha do número de cluster para a viabilidade do projeto. Como já mencionamos, o resultado do agrupamento muitas vezes é base para outras técnicas ou é utilizado como informação de treino para modelos supervisionados. Quando temos um problema bem definido a escolha do número de clusters irá se basear nos requisitos do negócio, imagine a seguinte situação: Estamos com um dataset que contém dados de medidas de roupas e precisamos agrupar os registros com medidas similares. O objetivo é criar clusters que se referem aos tamanhos Pequeno, Médio e Grande (P, M e G). Neste caso está claro o nosso valor para o argumento k que será 3 pois são os tamanhos que desejamos identificar e precisam está bem separados uns dos outros. Outro cenário bem comum é quando não sabemos exatamente o número de clusters que precisamos agrupar os dados. Diante disso existem diversos métodos para tentar encontrar o número ótimo para o valor de k.
Existe também um método chamado elbow que tenta resolver o problema de melhor escolha do argumento k. Apesar do nome não ser muito intuitivo (elbow na tradução simples seria alguma coisa como método do cotovelo) e basicamente o que o método faz é testar a variância dos dados em relação ao número de clusters.Ele testa até o momento que conforme o número de clusters aumenta não representa um valor significativo de ganho. 

### Exemplo de um notebook
[Notebook](https://github.com/tugrulhkarabulut/K-Means-Clustering)