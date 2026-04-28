# 🚜 FarmTech Solutions - Visão Computacional (Fase 6)

**Desenvolvido por:** Lucas Barzon  
**RM:** 567914  
**Curso:** Inteligência Artificial - FIAP 2025  

## 🎯 Sobre o Projeto
Este repositório contém a Prova de Conceito (PoC) desenvolvida para o case da **FarmTech Solutions**. O objetivo do projeto é demonstrar a viabilidade da aplicação de modelos de Visão Computacional para identificar, localizar e classificar peças automotivas específicas.

Neste projeto, trabalhamos com duas classes de objetos:
* **Produto A:** Sonda Lambda (caracterizada pelo cabo laranja).
* **Produto B:** Bico Injetor (caracterizado pelo corpo cilíndrico metálico).

## 📊 Arquiteturas Avaliadas
O projeto foi dividido em duas abordagens para fins de comparação técnica:

1. **YOLOv5 (Detecção de Objetos):** Modelo treinado por 60 épocas. Apresentou extrema precisão na localização espacial dos objetos (bounding boxes) e é altamente tolerante a ruídos de fundo, sendo a solução ideal para aplicação em tempo real nas esteiras da FarmTech.
2. **CNN Customizada (Classificação):** Rede Neural Convolucional construída do zero utilizando TensorFlow/Keras. Treinada por 15 épocas, obteve 100% de acurácia na validação como classificadora binária, embora seja mais sensível a variações drásticas de fundo nas imagens.

## 🎥 Vídeo de Apresentação 
Confira o vídeo de apresentação do projeto, onde explico a metodologia, a construção do dataset autoral e mostro os resultados da inferência na prática:

👉 **[https://youtu.be/zNVeTLJYAMk]**

## 🛠️ Tecnologias Utilizadas
* Python
* Google Colab (com aceleração de hardware via GPU T4)
* YOLOv5 (Ultralytics)
* TensorFlow / Keras (CNN)
* Make Sense AI (Anotação de *Bounding Boxes*)
