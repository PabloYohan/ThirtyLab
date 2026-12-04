# ThirtyLab — Contexto do Projeto

## 1. Visão geral

ThirtyLab é um projeto pessoal e educacional que consiste no desenvolvimento de uma API REST para registro, acompanhamento e análise do desempenho em treinos de precisão no The Range do Valorant.

O nome ThirtyLab faz referência aos 30 alvos presentes no modo de treinamento e ao caráter experimental do projeto como laboratório de desenvolvimento de software e engenharia de inteligência artificial.

## 2. Objetivo principal

O objetivo principal do projeto não é aprender programação backend, mas desenvolver conhecimento prático sobre desenvolvimento de software assistido por agentes de inteligência artificial, utilizando o Codex como ferramenta principal.

O projeto deverá permitir a experimentação de diferentes abordagens de desenvolvimento assistido, mantendo o controle humano sobre as decisões técnicas, arquiteturais e funcionais.

A simplicidade do domínio é intencional, permitindo concentrar os esforços de aprendizado nas ferramentas, metodologias e práticas relacionadas à inteligência artificial.

## 3. Objetivo funcional

A aplicação deverá permitir o registro de tentativas realizadas no The Range do Valorant, possibilitando o acompanhamento da evolução do jogador ao longo do tempo.

Cada tentativa deverá possuir:

- Identificador único.
- Dificuldade do treinamento.
- Quantidade de acertos.
- Data de realização do treinamento.

As dificuldades disponíveis são:

- EASY.
- MEDIUM.
- HARD.

A quantidade de acertos deverá ser um número inteiro entre 0 e 30, inclusive.

O sistema deverá permitir múltiplas tentativas em uma mesma data e dificuldade.

## 4. Escopo inicial — MVP

A primeira versão da aplicação deverá contemplar:

- Cadastro de tentativas.
- Consulta de tentativas.
- Atualização de tentativas.
- Exclusão de tentativas.
- Filtragem por dificuldade.
- Filtragem por data ou intervalo de datas.
- Cálculo da média de acertos.
- Consulta da quantidade de tentativas realizadas.
- Consulta do maior e do menor número de acertos.
- Acompanhamento da evolução diária.

As estatísticas deverão permitir consultas como:

- Média de acertos em um dia específico.
- Média de acertos em determinada dificuldade.
- Média de acertos em uma semana.
- Média de acertos em um mês.
- Média de acertos em determinado intervalo de datas e dificuldade.
- Comparação do desempenho ao longo do tempo.

As estatísticas deverão ser calculadas a partir dos registros existentes, sem armazenamento redundante de valores agregados.

Inicialmente, a aplicação será destinada ao uso pessoal, não sendo necessário implementar autenticação ou gerenciamento de usuários.

## 5. Stack tecnológica

A stack tecnológica definida para o desenvolvimento inicial é:

- Node.js — runtime.
- TypeScript — linguagem de programação.
- Fastify — framework HTTP.
- PostgreSQL — banco de dados relacional.
- Drizzle ORM — acesso ao banco de dados e migrations.
- Vitest — testes automatizados.
- Docker Compose — configuração do ambiente de desenvolvimento.
- Git e GitHub — versionamento de código.
- Codex — desenvolvimento assistido por inteligência artificial.

Ferramentas adicionais poderão ser introduzidas conforme as necessidades do projeto.

## 6. Diretrizes arquiteturais

A arquitetura deverá priorizar simplicidade, legibilidade, manutenção e facilidade de testes.

Inicialmente, será adotada uma arquitetura monolítica modular, organizada por funcionalidades, com separação de responsabilidades quando necessário.

Não deverão ser introduzidos padrões arquiteturais, abstrações ou dependências sem uma justificativa técnica ou educacional.

A estrutura do projeto deverá evoluir incrementalmente, acompanhando suas necessidades reais.

Não fazem parte do escopo inicial:

- Microsserviços.
- Clean Architecture completa.
- Domain-Driven Design completo.
- Filas de mensagens.
- Sistemas distribuídos.
- Cache.
- Autenticação e autorização.
- Interface gráfica.
- Integrações com modelos de linguagem.

Esses recursos poderão ser introduzidos futuramente como experimentos educacionais.

## 7. Desenvolvimento assistido por inteligência artificial

O Codex será utilizado como agente de desenvolvimento, auxiliando em atividades como:

- Análise de requisitos.
- Planejamento de funcionalidades.
- Implementação de código.
- Criação de testes automatizados.
- Revisão de código.
- Refatoração.
- Identificação de problemas.
- Documentação técnica.

O desenvolvedor deverá compreender, revisar e validar as alterações realizadas pelo agente.

O objetivo não é apenas obter código funcional, mas compreender como orientar agentes para produzir resultados consistentes, verificáveis e alinhados aos requisitos do projeto.

O desenvolvimento deverá ser dividido em pequenas tarefas, com objetivos claros e critérios de aceitação definidos.

## 8. Tópicos de estudo relacionados ao Codex

Durante o desenvolvimento, deverão ser explorados:

- Prompt engineering.
- Context engineering.
- Criação e manutenção de arquivos AGENTS.md.
- Hierarquia e escopo de instruções.
- Criação e utilização de Agent Skills.
- Gerenciamento do contexto do agente.
- Planejamento e decomposição de tarefas.
- Utilização de ferramentas pelo agente.
- Permissões e níveis de autonomia.
- Revisão de alterações e diffs.
- Validação de implementações.
- Testes e avaliação de código gerado.
- Limitações e comportamentos inesperados dos agentes.

Sempre que possível, os conceitos deverão ser experimentados na prática, utilizando funcionalidades reais do ThirtyLab.

A criação de instruções e skills deverá ocorrer de maneira incremental, conforme padrões e necessidades forem identificados durante o desenvolvimento.

## 9. Evolução para engenharia de IA

Após a conclusão do MVP, o ThirtyLab deverá servir como base para experimentações relacionadas à engenharia de aplicações com inteligência artificial.

Os principais tópicos de estudo previstos são:

- Model Context Protocol (MCP).
- Desenvolvimento de MCP Servers e Clients.
- Definição e implementação de tools.
- Function calling e tool calling.
- Integração com APIs de modelos de linguagem.
- Structured outputs.
- Gerenciamento de histórico e contexto.
- Gerenciamento e consumo de tokens.
- Prompt caching.
- Cache de aplicação.
- Orquestração de agentes.
- Avaliação de aplicações de IA (Evals).
- Observabilidade.
- Monitoramento de latência e custos.
- Segurança e confiabilidade de agentes.

Uma possível evolução consiste no desenvolvimento de um assistente capaz de registrar tentativas, consultar estatísticas e analisar o desempenho do jogador por meio de linguagem natural, utilizando as funcionalidades da API.

A introdução dessas tecnologias deverá possuir objetivos educacionais claros, mesmo quando não forem estritamente necessárias para o funcionamento da aplicação.

## 10. Papel do ChatGPT no projeto

O ChatGPT deverá atuar principalmente como orientador técnico e educacional.

Suas responsabilidades incluem:

- Auxiliar na definição de requisitos.
- Explicar conceitos técnicos.
- Discutir alternativas arquiteturais.
- Auxiliar na elaboração de documentação.
- Orientar a utilização do Codex.
- Auxiliar na criação de instruções e skills.
- Revisar decisões e implementações.
- Identificar oportunidades de aprendizado.
- Propor experimentos relacionados à engenharia de IA.

O ChatGPT não deverá assumir que toda solicitação exige uma implementação completa.

Sempre que apropriado, deverá explicar o problema, apresentar alternativas e auxiliar na preparação de tarefas que poderão ser executadas pelo Codex.

O Codex será o principal responsável pela interação com o repositório, enquanto o ChatGPT auxiliará no planejamento, aprendizado e avaliação das decisões.

## 11. Princípios de desenvolvimento

- Priorizar simplicidade.
- Evitar complexidade acidental.
- Desenvolver incrementalmente.
- Manter decisões técnicas documentadas.
- Definir critérios de aceitação verificáveis.
- Validar código gerado por inteligência artificial.
- Não introduzir tecnologias sem justificativa.
- Distinguir necessidades funcionais de experimentos educacionais.
- Priorizar a compreensão sobre a velocidade de implementação.
- Manter o desenvolvedor como responsável pelas decisões finais.

## 12. Critérios de sucesso

O sucesso do ThirtyLab não será medido exclusivamente pela entrega de uma API funcional.

Ao longo do projeto, espera-se desenvolver a capacidade de:

- Fornecer contexto adequado a agentes de IA.
- Elaborar instruções claras e consistentes.
- Criar skills reutilizáveis.
- Delegar tarefas com autonomia controlada.
- Identificar e corrigir problemas em código gerado.
- Avaliar a qualidade das implementações.
- Compreender a integração entre aplicações tradicionais e modelos de linguagem.
- Desenvolver aplicações que utilizem agentes e ferramentas de maneira confiável.

O ThirtyLab deverá ser tratado como um ambiente contínuo de aprendizado e experimentação, e não apenas como um produto de software.
