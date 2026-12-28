# Destiny RPG

> Projeto final proposto para Mobile · React Native e Expo · IFRS Erechim

## Conceito

Aplicativo móvel pensado para ajudar mestres de RPG a preparar aventuras. O usuário seleciona cenário e dificuldade; a proposta combina informações narrativas previamente cadastradas com a consulta a uma API de criaturas.

## Abordagem técnica documentada

- React Native e Expo para interface e navegação de conteúdo.
- Estado de interface com `useState` e `useEffect`.
- Consulta HTTP GET com `fetch` à D&D 5e SRD API, selecionada após comparação com Open5e.
- Composição da aventura a partir de cenário, dificuldade, objetivo e dados de criatura.
- Histórico local planejado com AsyncStorage, pesquisa e remoção de aventuras.

```mermaid
flowchart TD
    A[Cenário e dificuldade] --> B[Gerador de aventura]
    B --> C[Consulta à API]
    C --> D[Aventura composta]
    D --> E[Histórico local planejado]
```

## O que a proposta demonstra

Planejamento de integração com API, tratamento de estado e de dados assíncronos, persistência local e design de uma aplicação móvel orientada a um caso de uso.

## Disponibilidade

O material disponível para esta página é a especificação acadêmica. A versão final do código não foi localizada para publicação; por isso, as funcionalidades são descritas como proposta técnica, sem alegar que foram executadas ou validadas neste portfólio.

[Voltar ao portfólio](../README.md)
