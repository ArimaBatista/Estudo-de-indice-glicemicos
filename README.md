# Previsão de Indice Glicemico Usando RNN
> [Apresentação](https://docs.google.com/presentation/d/16VHUA-MX_YEL5D2wMfLCC8STs2UrNPr1oYFlts7RJgk/edit?usp=sharing)
## Introdução
Segundo a Sociedade de Diabetes do Brasil existem cerca de 13 milhões de Brasileiros com Diabetes, esse número representa cerca de 6,9% da população do nosso país essa doença se caracteriza pelo problema do organismo de regular a glicose no sangue, com isso em mente vamos tentar predizer o índice glicêmico de uma pessoa através de índices glicêmicos anteriores para isso vamos usar ferramentas de aprendizado de máquina como modelo de RNN.
## Origem dos Dados
Vamos explorar [o conjunto de dados aberto D1NAMO: um conjunto de dados multimodal para pesquisa sobre o gerenciamento não invasivo do diabetes tipo 1](https://www.sciencedirect.com/science/article/pii/S2352914818301059#abs0010) onde possui dados de alimentação glicose, batimentos cardíacos e respiração e outros dados tanto de pessoas com diabetes do tipo 1 e pessoas sem diabetes.   
> [!NOTE]   
> [Baixe os dados](https://zenodo.org/record/1421616)
## Maquina Usada
* Sistema Operacional Ubuntu 24  
* Memoria ram ddr4 16GB  
* Processador xeon 2699 v3  
* Placa de video NVIDEA 2060 SUPER  
* Uso de inteligência artifical DEEPSEAK  
## Preparando o Ambinte de Desenvolvimento
python -m venv nome_do_ambiente
pip install matplotlib  
pip install pandas  
pip install numpy  
pip install scikit-learn  
pip install tensorflow  
pip install statsmodels  
pip install seaborn  
## Treinamento da RNN
### Observando os Dados
Vamos dar uma olhada com mais atenção nos dados de um dos pacientes com diabetes com mais atenção aos dados de glicose no sangue ao longo do tempo no documento [auxiliar](visualizacao-dados.ipynb)
![alt text](data/combinacaodadopaciente.png)   
Podemos observar que os dados estão bem distribuídos fazendo uma linha contínua e tendendo a seguir um determinado padrão e que temos alguns pacientes com mais ou menos dados.
### Usando RNN 
Vamos treinar 5 modelos e ver qual performa sendo eles:
* [Modelo A](Model-A.ipynb) (treinado somente com os dados do primeiro paciente)
* [Modelo B](Model-B.ipynb) (Treinado com os dados do paciente 1 a 9)
* [Modelo C](Model-C.ipynb) (Treinado com os paciente com mais de 800 registros)
* [Modelo D](Model-D.ipynb) (Treinado com os paciente com mais de 800 e continuos)
* [Modelo E](Model-E.ipynb) (Treinado com os paciente com mais de 1200)
> [!NOTE]   
> Vamos focar nos principais resultados caso queira pode clicar no link deles para explorar melhor o treino/resultado.
#### Resumo dos Resultados
##### Modelo A   
![alt text](data/modelo-a.png)
SMAPE: 4.13%   
MAE: 0.32   
RMSE: 0.47   
##### Modelo B
![alt text](data/modelo-b.png)
SMAPE: 22.18%   
MAE: 2.16   
RMSE: 2.89   
##### Modelo C
![alt text](data/modelo-c.png)
SMAPE: 21.24%   
MAE: 2.03   
RMSE: 2.78   
##### Modelo D
![alt text](data/modelo-d.png)
SMAPE: 18.39%   
MAE: 1.75   
RMSE: 2.33   
##### Modelo E
![alt text](data/modelo-e.png)
SMAPE: 5.02%   
MAE: 0.39   
RMSE: 0.62   
