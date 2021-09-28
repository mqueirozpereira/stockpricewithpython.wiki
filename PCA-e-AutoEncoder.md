## PCA
### O que é?
PCA é um dos algoritmos de redução dimensionalidade muito popular e funciona encontrando os eixos que respondem pela grande quantidade de variância nos dados que são ortogonais entre si.

### Como ele funciona
	o eixo i^th é chamado de componente principal e possui algumas etapas que são:
	Padronização de dados;
	obter vetores próprios e os valores próprios da matriz de covariância ou matriz de correlação, ou ainda executar a decomposição de valores singulares com:
	A = 〖USV〗^H, em que, se temos uma matriz 1D que contém os valores singulares de A,U e V^H são unitários, a maioria das implementações de PCA executa SVD para melhorar a eficiência computacional

## AutoRender
### O que é?
AutoRender é um tipo especial de rede neural, em que há o treinamento para copiar sua entrada para a saída. Primeiramente, é feito o trabalho de mapear a entrada para um espaço latente de dimensão reduzida, sendo que em seguida, codifica de volta para a representação latente para a saída. Uma das características é aprender a compactar dados, e desse modo reduzir o erro de reconstrução.

Classes de Problemas e Vantagens e Desvantagens
### Como Funciona
Suponha que tenhamos um conjunto de dados de imagens em escala de cinza, de modo que cada imagem tenha uma intensidade uniforme. Como cérebro humano, é possível perceber que todos os elementos deste conjunto de dados podem ser descritos em termos de um único parâmetro numérico, que é esse valor de intensidade. Isso é algo pelo qual o PCA funcionaria bem, porque cada uma das dimensões (podemos pensar em cada pixel como uma dimensão diferente) está perfeitamente linearmente correlacionada.
Suponha, em vez disso, que tenhamos um conjunto de dados de imagens em bitmap em preto e branco de 128x128px de círculos centralizados. Como cérebro humano, seria possível perceber rapidamente que todos os elementos deste conjunto de dados podem ser totalmente descritos por um único parâmetro numérico, que é o raio do círculo. Esse é um nível de redução muito impressionante em relação às 16384 dimensões binárias e, talvez mais importante, é uma propriedade semanticamente significativa dos dados. No entanto, o PCA provavelmente não será capaz de encontrar esse padrão.
Autoencoders e PCA estão relacionados, analisando a partir de um codificador automático com uma única camada oculta totalmente conectada, uma função de ativação linear e uma função quadrada de custo de erro treina pesos que abrangem o mesmo subespaço que o abrangido pelos vetores de carregamento do componente principal, mas que não são idênticos aos vetores de carregamento.

### Exemplo
[Exemplo de PCA e AutoEncoder](https://github.com/llabhishekll/blog-PCA-using-autoencoder/blob/master/Readme.md)