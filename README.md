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

## 📊 Trecho do código
```
# Exemplo de uso
modelo = AlgoritmoNeuralNetworkDSA(taxa_aprendizado=0.01, num_iteracoes=1000)
modelo.fit(X_treino, y_treino)
previsoes = modelo.predict(X_teste)
print(previsoes)
```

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
