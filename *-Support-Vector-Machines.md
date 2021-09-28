No contexto de Machine Learning, Support-Vector Machines, ou Máquinas de Vetor de Suporte (SVM/MVS, consistem em um conjunto de métodos de _aprendizado supervisionado_ utilizados na analise dos dados e reconhecimento de padrões, amplamente utilizados para classificação e análise de regressão.

Resumidamente o algoritmo busca a melhor fronteira de separação entre as classes definidas para um conjunto de dados linearmente separáveis. O algoritmo possui diversas fronteiras de separação possíveis, denominadas _hiperplanos_. Assiml o SVM busca o melhor hiperplano para um data set. Essa situação é ilustrada a seguir:

![](https://miro.medium.com/max/597/0*lR3EWco0ZmPLoGrD)


A dimensão do hiperplano é diretamente proporcional ao dimensão do conjunto de dados, tal que:

_h = n -1_

Assiml em um dataser bidimensional o hiperplano é uma reta, em um tridimensional é um plano.

Além de realizar a classificação linear, os SVMs podem realizar com eficiência uma classificação não linear usando o que é chamado de "kernel trick", neste método o algoritmo atua mapeando implicitamente suas entradas em espaços de recursos de alta dimensão.

Características:

* Em caso de outlier o SVM buca a melhor classificação e, quando necessário, desconsidera o outlier;
* Apresenta bom desempenho em domínios complicados, em que exista uma clara margem de separação;
* Não apresenta bom desempenho em conjuntos de dados muito grandes, pois opera com cálculos matriciais - aumentando a complexidade computacional com o volume de dados; Não apresenta bom desempenho em conjunto de dados com grande quantidade de ruídos;
   

Exemplo de Notebook: [SVM](https://github.com/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/05.07-Support-Vector-Machines.ipynb)