# Rabbit Jumper — Fio Partido

> Projeto individual de Jogos Digitais · IFRS Erechim · GDevelop 5 · Entrega acadêmica (Demo Day, novembro de 2026)

## O projeto

Jogo de plataforma 2D, com perspectiva lateral e foco em navegação, coleta, sobrevivência e pontuação arcade. O objetivo é aprender a mecânica na abertura, alcançar pontos de retorno e avançar o máximo possível.

## Desenvolvimento

A versão de entrega documenta a evolução do protótipo em etapas: movimento e salto, coletáveis e vidas, animações, regras de jogo, feedback e revisão de jogabilidade.

- Controles de movimento e salto pelo teclado.
- Abertura guiada por um objetivo de coleta; a travessia continua em ciclos após a introdução.
- Obstáculos, inimigos, pontuação e checkpoints.
- Perda de vidas, retorno ao último checkpoint e tela de resultado.
- Feedback visual para objetivos, dano, coletáveis e progresso.

```mermaid
flowchart LR
    A[Movimento e salto] --> B[Coleta e pontuação]
    B --> C[Obstáculos e inimigos]
    C --> D[Checkpoint]
    D --> A
    C --> E[Perda das vidas]
    E --> F[Resultado e nova partida]
```

## Minha atuação

Desenvolvimento individual do projeto acadêmico, implementação por eventos no GDevelop, definição das mecânicas, organização das etapas de produção e documentação para a apresentação.

## O que este trabalho demonstra

Lógica de programação orientada a eventos, controle de estados, interação entre objetos, regras de pontuação, ciclo de jogo, interface de feedback e evolução iterativa de um protótipo.

## Disponibilidade

Esta página é uma apresentação do trabalho entregue, não um download do jogo. O código, os arquivos do projeto e os recursos audiovisuais não estão incluídos nesta publicação. A redistribuição de recursos deve respeitar seus créditos e licenças.

[Voltar ao portfólio](../README.md)
