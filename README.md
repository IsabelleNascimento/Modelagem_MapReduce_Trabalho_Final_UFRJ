# 🔄 Estudo de Modelagem MapReduce — Pós-Graduação UFRJ

Este repositório contém o trabalho final desenvolvido durante a Pós-Graduação / MBA em Engenharia de Dados pela **UFRJ** (Universidade Federal do Rio de Janeiro), focado no estudo prático e conceitual do paradigma de processamento distribuído **MapReduce**.

---

## 📌 Visão Geral do Projeto

O objetivo deste projeto é demonstrar a aplicação do modelo MapReduce para o processamento de volumes de dados, dividindo tarefas complexas em etapas paralelas de mapeamento (`Map`) e redução (`Reduce`).

* **Instituição:** Universidade Federal do Rio de Janeiro (UFRJ)
* **Curso:** MBA / Pós-Graduação em Engenharia de Dados
* **Formato:** Jupyter Notebook (`.ipynb`)

---

## 🛠️ Tecnologias & Conceitos Utilizados

* **Linguagem:** Python
* **Conceitos de Big Data:** MapReduce, Processamento Distribuído, Mapeamento/Redução, Chave-Valor (`Key-Value Pairs`)
* **Ambiente de Execução:** Jupyter Notebook / Google Colab

---

## ⚙️ Arquitetura e Funcionamento do MapReduce

1. **Inundação / Entradas (Input):** Leitura do conjunto de dados e divisão em partições.
2. **Etapa Mapper:** Processamento dos dados de entrada para geração de pares intermediários de `<chave, valor>`.
3. **Shuffle & Sort:** Agrupamento e ordenação de todos os valores associados à mesma chave intermediária.
4. **Etapa Reducer:** Agregação dos valores agrupados para consolidação do resultado final.

---

## 🚀 Como Executar o Notebook

1. Clone o repositório:
   ```bash
   git clone [https://github.com/IsabelleNascimento/Modelagem_MapReduce_Trabalho_Final_UFRJ.git](https://github.com/IsabelleNascimento/Modelagem_MapReduce_Trabalho_Final_UFRJ.git)
