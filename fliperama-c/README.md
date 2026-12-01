# Fliperama em C (MeuApp v3.0)

## O que e
É um fliperama com um jogo chamado adivinhe o numero, uma versao em C do fliperama feito em Python.

## Como duplicar e rodar
gcc -Wall fliperama.c -o fliperama
./fliperama

## Arquivos
- fliperama.c: um arquivo que guarda os códigos do jogo, menu, funcoes, etc.
- jogadores.csv: um arquivo que guarda os jogadores e suas partidas.

## Python x C: o que mudou
| O que | No jogadores.py (todas as linhas) | No fliperama.c (a partir da 48) |
| Em vez de ser um arquivo separado para as funções relacionaas aos jogadores e suas partidas, tudo isso fica num arquivo só | arquivo exclusivo para funcoes relacionadas a jogadores | todos os códigos juntos |
| guardar um jogador | jogadores.append(novo) (linha 44) | strcpy(apelidos[qtd], novo) (linha 74) |
| compara apelidos | == (linha 76) | strcmp(...) == 0 (linha 52) |
| abrir um arquivo | exists(ARQUIVO) (linha 134) | fopen == NULL (linha 123) |

## O que o C me obrigou a decidir
Decidir um tamanho máximo para nomes, apelidos, etc, pois ja tem que colocar essa informação no começo de uma função para o computador já guardar espaço na memória.

## Autoavaliação
| Criterio | Conceito que espero | Onde se prova (arquivo e linha) |
|  |  |  |
| 1. Estrutura, compilação e Git |Estrutura|B|a estrutura foi seguida em todo o arquivo |
| 2. Cadastro: menu, funções e vetores |menu|A|linhas 146 a 155|
| 3. Jogo e partidas |Jogo|A|linhas 92 a 120 | 
| 4. Persistencia |Persistência|A|linhas 122 a 144|
| 5. Documentação e comparacao |Documentação|A|README.md|

Usei IA para compreender o que seria essa persistência, além de usar para escrever a diferença dos vetores.