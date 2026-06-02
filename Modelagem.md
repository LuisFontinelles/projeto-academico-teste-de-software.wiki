# Modelagem

Índice de todos os casos de teste modelados para o sistema CareSenior. Os casos seguem o [Modelo de Caso de Teste](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelo%E2%80%90de%E2%80%90Caso%E2%80%90de%E2%80%90Teste) definido pelo grupo.

---

## Partição de Equivalência (PE)

| ID | Endpoint / Interface | Campo Testado | Autor | Página |
|----|---------------------|---------------|-------|--------|
| PE1 | POST /medicamentos | `nome` | Luis | [Modelagem-PE1](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90PE1) |
| PE2 | POST /doses | `administradoPor` | Luis | [Modelagem-PE2](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90PE2) |
| PE3 | GET /idosos | `nome` | João Victor | [Modelagem-API-3](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90API%E2%80%903) |
| PE4 | GET /medicamentos | `nome` | Moziel | [Modelagem-PE4](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90PE4) |

---

## Análise de Valor de Borda (BVA)

| ID | Endpoint / Interface | Campo Testado | Autor | Página |
|----|---------------------|---------------|-------|--------|
| BVA1 | POST /doses | `medicamentoId` | Luis | [Modelagem-BVA1](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90BVA1) |
| BVA2 | POST /medicamentos | `horario` | Luis | [Modelagem-BVA2](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90BVA2) |
| BVA3 | POST /idosos | `dataNascimento, responsavelDataNascimento` | João Victor | [Modelagem-API-4](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90API%E2%80%904) |
| BVA3 | GET /medicamentos/historico | `status` | Moziel | [Modelagem-BVA3](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90PE3) |

---

## Tabela de Decisão (TD)

| ID | Endpoint / Interface | Escopo | Autor | Página |
|----|---------------------|--------|-------|--------|
| TD1 | POST /medicamentos | Combinações de campos obrigatórios |  | [Modelagem-TD1](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90TD1) |
| TD2 | POST /doses | Combinações de campos obrigatórios |  | [Modelagem-TD2](https://github.com/LuisFontinelles/projeto-academico-teste-de-software/wiki/Modelagem%E2%80%90TD2) |