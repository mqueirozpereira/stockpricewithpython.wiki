Welcome to the stockpricewithpython wiki!
Estudo de python e machine learning usando modelos já conhecidos para aplicação em mercado financeiro
Estaremos utilizando como base Python + RNN (LSTM + GRU) e um modelo já utilizado que pode ser visto abaixo.
https://www.kaggle.com/taronzakaryan/predicting-stock-price-using-lstm-model-pytorch
que está utilizando licença apache 2.0

RNN
São Redes Neurais Recorrentes (Recurrent Neural Networks) Uma classe de redes neurais artificiaisUsam memória do estado interno para processar sequências

LSTM
Long Short Memory: É uma arquitetura de RNN com conexões de feedback composta por uma célula em que possui uma porta de entrada, uma porta de saída e uma porta de esquecimento. A célula lembra valores em intervalos de tempo e as 3 portas regulam o fluxo de informações

GRU
É uma variação do LTSM, mas sem uma porta de saída, também é usada para resolver o problema da “memória de curto prazo”, comuns em RNNs e contribui para reter as dependências de longo prazo nos dados sequenciais