# Energy Guard

> Projeto Integrador em equipe · Análise e Desenvolvimento de Sistemas · IFRS Erechim

## Problema

Uma conta de energia apresenta o consumo agregado, mas nem sempre permite entender quanto cada equipamento contribui para esse total.

O projeto Energy Guard foi concebido para registrar informações de equipamentos e estimar seu consumo, tornando os resultados mais fáceis de comparar.

## Escopo documentado

- Cadastro de equipamentos, potência, quantidade e tempo médio de uso.
- Estimativa diária e mensal de consumo em kWh.
- Comparação de equipamentos e visualização de indicadores de consumo.
- Organização de requisitos, regras de negócio, modelagem orientada a objetos e persistência.
- Autenticação e visualização de dados por usuário como parte do escopo projetado.

```mermaid
flowchart LR
    A[Dados do equipamento] --> B[Cálculo de consumo]
    B --> C[Agregação por equipamento]
    C --> D[Indicadores e comparação]
```

## Regra de negócio

Exemplo didático de estimativa:

`consumo diário (kWh) = (potência em W × quantidade × horas de uso) / 1000`

Dois equipamentos de 100 W, usados por 5 horas ao dia, representam uma estimativa de 1 kWh por dia. Em 30 dias, 30 kWh. Esse cálculo ilustra o domínio do projeto; não representa um resultado de teste executado no sistema.

## Minha atuação

Participação em Projeto Integrador desenvolvido em equipe, com foco em análise do problema, documentação de requisitos e apresentação da solução acadêmica.

## Disponibilidade

Esta página resume o escopo registrado no documento técnico. A implementação final não foi validada para publicação neste portfólio, portanto os itens acima não são apresentados como funcionalidades comprovadamente testadas. O código e os documentos da equipe não estão distribuídos aqui.

[Voltar ao portfólio](../README.md)
