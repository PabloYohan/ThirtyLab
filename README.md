# ThirtyLab
ThirtyLab é uma API REST para registro e acompanhamento do desempenho em treinos de precisão no The Range do Valorant.

O projeto possui dois objetivos principais: acompanhar a evolução do jogador e servir como um ambiente de aprendizado sobre desenvolvimento de software assistido por inteligência artificial.

## Funcionalidades

- Registrar tentativas de treino.
- Consultar, editar e excluir tentativas.
- Filtrar tentativas por data, período e dificuldade.
- Calcular a média de acertos por dia, semana ou mês.
- Consultar a melhor e a pior tentativa.
- Acompanhar a evolução do desempenho ao longo do tempo.

## Regras de negócio

Cada tentativa deverá possuir:

- Um identificador único.
- Uma dificuldade: `EASY`, `MEDIUM` ou `HARD`.
- Uma quantidade inteira de acertos entre 0 e 30.
- A data de realização do treino.

É permitido registrar múltiplas tentativas no mesmo dia e na mesma dificuldade. As estatísticas serão calculadas a partir das tentativas registradas.

## Stack tecnológica

- Node.js
- TypeScript
- Fastify
- PostgreSQL
- Drizzle ORM
- Vitest
- Docker Compose

## Objetivos de aprendizado

O projeto será utilizado como um laboratório de desenvolvimento assistido por IA, utilizando o Codex como ferramenta de apoio durante o ciclo de desenvolvimento de software.

Os principais tópicos de estudo serão:

- Engenharia de contexto.
- Criação e manutenção de arquivos `AGENTS.md`.
- Desenvolvimento e utilização de Agent Skills.
- Especificação e decomposição de tarefas.
- Planejamento e implementação assistida por agentes.
- Revisão e validação de código gerado por IA.
- Testes automatizados.
- Documentação técnica.

O agente deverá atuar como um auxiliador no desenvolvimento, mantendo a participação humana nas decisões técnicas e arquiteturais.

## Evoluções futuras

Após a conclusão da API inicial, o projeto poderá ser expandido para explorar conceitos de engenharia de aplicações com inteligência artificial:

- Model Context Protocol (MCP).
- Desenvolvimento de MCP Servers.
- Tool calling.
- Integração com Large Language Models (LLMs).
- Gerenciamento de contexto e tokens.
- Estratégias de cache.
- Evals.
- Observabilidade e monitoramento de custos.

## Princípios do projeto

- Priorizar simplicidade e legibilidade.
- Evitar abstrações prematuras.
- Introduzir tecnologias conforme a necessidade ou objetivo de aprendizado.
- Manter decisões técnicas documentadas.
- Validar as implementações realizadas por agentes de IA.
- Evoluir o projeto de maneira incremental.

## Status

Projeto em fase inicial de planejamento.

---

Projeto pessoal e educacional, sem afiliação oficial com a Riot Games ou Valorant.
