# machine-learning-final-01
Primeiro projeto final do curso Machine Leaning da DIO

Este projeto foi criado com intuito de realizar uma comparação de dois modelos, sendo uma treinada do zero e outra com o modelo de ImagenNet. 

1. Primeiro, foi instalado um novo datasets contendo imagens de cachorros e gatos,
e foi criado duas categorias: Cat (gato) e Cachorro (dog) para o treinamento.

2. Após isso, os dados foram aleatoreamente misturados e dividos em:
- 70% para o treinamento
- 15% para validação
- 15% para o teste

3. Os dados foram separados por label e processados para ter certeza que está na float32 e normalizado entre 0 e 1
  
4. Então, foi 4 camadas de treinamento com 256 neuronios na ultima camada, com 1.2 milhão de pesos e vieses (parâmetros).

5. Com isso, resultou-se em um modelo com 10 épocas com lote de 128 (para evitar a sobrecarga de RAM). A perda de validação foi de 58% e acurácia foi de 70%

6. Após isso, foi utilizado o modelo pronto de ImageNet para treinar um novo modelo,
com 10 épocas e lote de 32, obteve-se 45% de perda e 80% de acurácia, com 134 milhões de parâmetros (sendo a maioria não-treinável). 
