# Modelagem

Índice de todos os casos de teste modelados para o sistema CareSenior. Os casos seguem o [Modelo de Caso de Teste](Modelo-de-Caso-de-Teste) definido pelo grupo.

---

## Partição de Equivalência (PE)

| ID | Endpoint / Interface | Campo Testado | Página |
|----|---------------------|---------------|--------|
| PE1 | POST /medicamentos | `nome` | [Modelagem-PE1](Modelagem-PE1) |
| PE2 | POST /doses | `administradoPor` | [Modelagem-PE2](Modelagem-PE2) |

---

## Análise de Valor de Borda (BVA)

| ID | Endpoint / Interface | Campo Testado | Página |
|----|---------------------|---------------|--------|
| BVA1 | POST /doses | `medicamentoId` | [Modelagem-BVA1](Modelagem-BVA1) |
| BVA2 | POST /medicamentos | `horario` | [Modelagem-BVA2](Modelagem-BVA2) |

---

## Tabela de Decisão (TD)

| ID | Endpoint / Interface | Escopo | Página |
|----|---------------------|--------|--------|
| TD1 | POST /medicamentos | Combinações de campos obrigatórios | [Modelagem-TD1](Modelagem-TD1) |
| TD2 | POST /doses | Combinações de campos obrigatórios | [Modelagem-TD2](Modelagem-TD2) |
