# 🧠 Rede Neural Simples do Zero

Este projeto implementa uma **rede neural do zero em Python**, sem utilizar bibliotecas prontas de Machine Learning.  
O objetivo principal foi **entender na prática como pesos, bias, forward pass e backpropagation funcionam**, acompanhando o comportamento das **matrizes** durante o treinamento.

---

## 🎓 Contexto
Este projeto faz parte dos estudos da **Formação Cientista de Dados 4.0** da **DSA (Data Science Academy)**,  
dentro do curso **"Matemática e Estatística Aplicada Para Data Science, Machine Learning e IA"**.  

📌 Por isso, **não usamos bibliotecas prontas de ML** como TensorFlow, Keras ou PyTorch.  
A ideia era explorar cada cálculo de forma manual, para entender em profundidade:
- Como os **dados de entrada (X)** interagem com os **pesos e bias**
- Como acontece a **propagação para frente (forward pass)**
- Como calcular o **erro**
- Como aplicar o **backpropagation** e o **gradiente descendente**

---

## 🔧 Tecnologias
- Python 3.10+
- NumPy (para manipulação de arrays e operações matriciais)

---

## 📊 Trecho do código: "Escrever o Algoritmo"
```
# Classe para definição do algoritmo, a 'caixa' onde guardaremos a rede neural
class AlgoritmoNeuralNetworkDSA:

    """
    def __init__ > é o construtor → sempre que você cria um objeto da classe, esse método é executado automaticamente.
    Ele recebe dois parâmetros principais:
    *taxa_aprendizado → controla o tamanho dos passos na atualização dos pesos (quanto maior, mais rápido aprende, mas pode ficar instável).
    *num_iteracoes → quantas vezes o algoritmo vai repetir o processo de aprendizado (treinamento).
    """

    # Método1:  construtor (inicializa atributos da classe quando um objeto for criado)
    def __init__(self, taxa_aprendizado, num_iteracoes):
        
        # Inicializa os atributos da classe com os valores passados como argumento 
        self.taxa_aprendizado = taxa_aprendizado
        self.num_iteracoes = num_iteracoes
        
        # Inicializa os coeficientes com None (isso é o que o modelo irá aprender)
        self.pesos = None
        self.bias = None

        """
        Isso significa: “ainda não temos valores, mas vamos aprender depois”.
        Durante o treinamento, esses valores vão sendo ajustados até que a rede aprenda a resolver o problema.
        """
```
---
## 📊 Trecho do código: "Treinamento do Modelo"
```
# Define os hiperparâmetros (controlam o processo de treinamento)
taxa_aprendizado = 0.01
num_iteracoes = 1000

# Cria o modelo a partir da classe (cria instância da classe, ou seja, um objeto)
modelo_dsa = AlgoritmoNeuralNetworkDSA(taxa_aprendizado, num_iteracoes)

# Treina o modelo
modelo_dsa.fit(X_treino, y_treino)
```
---
## 📊 Exemplo de saída
```
Treinamento do Modelo na Iteração 999
Previsão antes da função de ativação: [-0.93972712  0.07985784  0.38995234 -1.64921759  2.42912227  3.21221041]
Previsão depois da função de ativação: [0.28095547 0.51995386 0.59627123 0.16121472 0.91902124 0.9612912 ]
Erro do modelo: [ 0.28095547  0.51995386 -0.40372877  0.16121472 -0.08097876 -0.0387088 ]
Valores de pesos: [ 1.25669221 -0.47321303]
Valor de bias: -1.0140559767214115

Treinamento Concluído!
```
## 🎯 Conclusão 
Este projeto foi desenvolvido **com fins educacionais**.  
O intuito não foi atingir alta performance ou acurácia, mas sim **construir entendimento sólido da base matemática que sustenta as redes neurais**.
