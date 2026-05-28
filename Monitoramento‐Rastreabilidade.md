# Monitoramento: Rastreabilidade

Matriz de rastreabilidade relacionando testes de aceite e testes de controle de falha aos requisitos funcionais e modos de falha do sistema CareSenior.

---

## Índices

### Requisitos Funcionais
| # | Descrição |
|---|-----------|
| RF1 | Cadastrar medicamento (nome, dosagem, horário) |
| RF2 | Listar medicamentos |
| RF3 | Atualizar medicamento |
| RF4 | Remover medicamento |
| RF5 | Registrar dose administrada |
| RF6 | Listar doses administradas |
| RF7 | Listar doses pendentes |

### Modos de Falha
| # | Descrição |
|---|-----------|
| F1 | Sistema aceitar horário em formato inválido |
| F2 | Sistema aceitar medicamentoId inexistente ou zero |
| F3 | Sistema aceitar nome vazio no cadastro |
| F4 | Sistema aceitar dosagem vazia no cadastro |
| F5 | Sistema aceitar administradoPor vazio |
| F6 | Sistema retornar dose pendente para medicamento já administrado no dia |
| F7 | Sistema aceitar data de dose em formato inválido |

---

## Testes de Aceite

| # | Descrição |
|---|-----------|
| T1 | Cadastrar medicamento com todos os campos válidos |
| T2 | Rejeitar cadastro de medicamento com nome vazio |
| T3 | Rejeitar cadastro de medicamento com dosagem vazia |
| T4 | Rejeitar cadastro de medicamento com horário inválido |
| T5 | Registrar dose com todos os campos válidos |

## Testes de Controle de Falha

| # | Descrição |
|---|-----------|
| TF1 | Rejeitar horário em formato inválido |
| TF2 | Rejeitar medicamentoId com valor zero (limite inferior) |
| TF3 | Rejeitar cadastro com nome vazio |
| TF4 | Rejeitar cadastro com dosagem vazia |
| TF5 | Rejeitar registro de dose com administradoPor vazio |

---

## Matriz de Rastreabilidade

| Teste | RF1 | RF2 | RF3 | RF4 | RF5 | RF6 | RF7 | F1 | F2 | F3 | F4 | F5 | F6 | F7 |
|-------|-----|-----|-----|-----|-----|-----|-----|----|----|----|----|----|----|-----|
| T1    | A   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  |
| T2    | A   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  |
| T3    | A   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  |
| T4    | A   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | -  | -  | -  |
| T5    | -   | -   | -   | -   | A   | -   | -   | -  | -  | -  | -  | -  | -  | -  |
| TF1   | -   | -   | -   | -   | -   | -   | -   | A  | -  | -  | -  | -  | -  | -  |
| TF2   | -   | -   | -   | -   | -   | -   | -   | -  | A  | -  | -  | -  | -  | -  |
| TF3   | -   | -   | -   | -   | -   | -   | -   | -  | -  | A  | -  | -  | -  | -  |
| TF4   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | A  | -  | -  | -  |
| TF5   | -   | -   | -   | -   | -   | -   | -   | -  | -  | -  | -  | A  | -  | -  |

**Legenda de estados:**
| Estado | Significado |
|--------|-------------|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |
