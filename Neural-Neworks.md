# Definição

As redes neurais, são um subconjunto do aprendizado de máquina e estão no centro dos algoritmos de aprendizado profundo. Seu nome e estrutura são inspirados no cérebro humano, imitando a forma como os neurônios biológicos sinalizam e transmitem informação uns para os outros

As redes neurais são compostas por camadas, uma camada de entrada, uma ou mais camadas internas e uma camada de saída. Cada nó, também chamado neurônio artificial, se conecta a outro,  possuem um peso e limites associados. Se a saída de qualquer nó individual estiver acima do valor limite especificado, esse nó será ativado, enviando dados para a próxima camada da rede. Caso contrário, nenhum dado é passado para a próxima camada da rede. O funcionamento de uma rede neural é representado na imagem a seguir: 

![](https://1.cms.s81c.com/sites/default/files/2021-01-06/ICLH_Diagram_Batch_01_03-DeepNeuralNetwork-WHITEBG.png)


## Funcionamento

Em redes neurais, cada nó individual possui seu próprio modelo de regressão linear, composto de dados de entrada, pesos, um viés (ou limite) e uma saída. De acordo com a seguinte fórmula:

![](https://1.cms.s81c.com/sites/default/files/2021-01-06/ICLH_Diagram_Batch_01_05A-Equations-WHITEBG_0.png)

Após a definição da camada de entrada, os pesos são atribuídos. Esses pesos ajudam a determinar a importância de uma variável, com as maiores contribuindo de forma mais significativa para a produção em comparação com outras entradas. Todas as entradas são multiplicadas por seus respectivos pesos e somadas. Posteriormente, o resultado passa por uma função de ativação, que determina a saída. Se essa saída exceder um determinado limite, ela ativa o nó, passando os dados para a próxima camada da rede. Isso resulta na saída de um nó se tornando a entrada do próximo nó. Este processo de passagem de dados de uma camada para a próxima define a rede como feedforward.

Notebook: [Neural Network](https://jupyter.brynmawr.edu/services/public/dblank/BioCS115%20Computing%20through%20Biology/2016-Spring/Notebooks/Artificial_Neural_Networks.ipynb)


