# Desafio de Xadrez - MateCheck (Solução em C)

> Status: Concluído 🚀

Este repositório contém a minha solução para o "Desafio de Xadrez" da MateCheck. Este projeto acadêmico foi focado em aplicar conceitos avançados de controle de fluxo em C, como **funções recursivas** e **estruturas de repetição complexas**.

## 🎯 Nível Realizado

Este código implementa a solução completa para o **Nível Mestre** do desafio.

O programa simula os movimentos de várias peças de xadrez no console, aplicando os seguintes conceitos:
* **Torre e Rainha:** Movimentos implementados usando **funções recursivas**.
* **Cavalo:** Movimento em "L" implementado com um loop `for` que utiliza múltiplas variáveis e condições, aninhado com um loop `while`.
* **Bispo:** Movimento diagonal implementado com loops `while` aninhados, conforme solicitado no desafio.

## 🛠️ Conceitos Aplicados

* **Linguagem C**
* **Funções Recursivas:** O destaque do projeto. Funções que chamam a si mesmas para repetir uma ação (usadas na `movimentoTorre` e `movimentoRainha`).
* **Funções com Parâmetros:** Divisão do código em blocos reutilizáveis (ex: `void movimentoBispo(int casas)`).
* **Loops Complexos:** Uso de um loop `for` com declaração de múltiplas variáveis e condições múltiplas (ex: `for(int h=1, v=2; h > 0 && v > 0; ...)`).
* **Loops Aninhados:** Utilização de `while` dentro de `while` (Bispo) e `while` dentro de `for` (Cavalo).
* **Comando `break`:** Para controlar o fluxo do loop interno.
* **Função `printf`:** Para exibir os movimentos no console.

## ⚙️ Como Executar

Se você quiser testar o projeto:

1.  Clone este repositório:
    ```bash
    git clone https://github.com/camilesoria/tabuleiroXadrez.git
    ```
2.  Navegue até a pasta do projeto e compile o arquivo `.c`:
    ```bash
    gcc xadrez.c -o xadrez
    ```
3.  Execute o programa:
    ```bash
    ./xadrez
    ```

---

## 📜 Descrição Original do Desafio (Fornecida pela Faculdade)

Bem-vindo ao desafio de Xadrez da MateCheck! Este projeto tem como objetivo testar e determinar os limites de utilização do código dentro do jogo utilizando estruturas de repetição e funções avançadas.
A equipe de testes da MateCheck recebeu uma solicitação para determinar os limites de utilização do código dentro do jogo. Para isso, a equipe de programação solicitou o envio de blocos de código contendo loops (estruturas de repetição) para avaliação de desempenho e possibilidades de aplicação.
