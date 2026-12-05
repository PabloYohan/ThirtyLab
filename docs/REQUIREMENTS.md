# ThirtyLab — Software Requirements Specification

## 1. Introdução

### 1.1. Propósito

### 1.2. Escopo

## 2. Requisitos funcionais

### RF001 — Registro de Tentativa

### RF002 - Consulta de uma Tentativa

### RF003 - Listar as tentativas

### RF004 - Atualizar uma tentativa

### RF005 - Excluir uma tentativa

### RF006 - Filtrar tentativas por dificuldade

### RF007 - Filtrar tentativas por período

### RF008 - Calcular média de acertos

### RF009 - Consultar a quantidade de tentativas realizadas

### RF0010 - Consultar o maior e menor numero de acertos

### RF0011 - Consultar a evolução diária de desempenho

## 3. Requisitos não funcionais

### RNF001 — A API deverá utilizar JSON para comunicação.

### RNF002 — Os dados deverão permanecer disponíveis após reinicializações da aplicação.

### RNF003 — A API deverá possuir documentação OpenAPI.

### RNF004 — As principais regras de negócio deverão possuir testes automatizados.

### RNF005 — A aplicação deverá apresentar respostas de erro padronizadas.

### RNF006 — O ambiente de desenvolvimento deverá ser reproduzível.

### RNF007 — Credenciais e informações sensíveis não deverão ser versionadas.

## 4. Regras de negócio

### RN01 — A quantidade de acertos deve ser um número inteiro entre 0 e 30.

### RN02 — A dificuldade deve ser EASY, MEDIUM ou HARD.

### RN03 — Toda tentativa deve possuir uma data de realização.

### RN04 — A data de realização não pode estar no futuro.

### RN05 — É permitido registrar múltiplas tentativas no mesmo dia e dificuldade.

### RN06 — Uma tentativa com zero acertos é válida.

### RN07 — A média deve ser calculada sobre as tentativas que atendam aos filtros informados.

### RN08 — A ausência de tentativas não deve ser interpretada como média igual a zero.

## 5. Critérios de aceitação

### CA01 — Tentativa válida

### CA02 — Limite inferior	

### CA03 — Limite superior	

### CA04 — Acertos negativos	

### CA05 — Acertos acima do limite	

### CA06 — Dificuldade inválida	

### CA07 — Data futura

## 6. Fora do escopo