# Modelagem PE1 — Partição de Equivalência: campo `nome`

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | PE1 |
| **Técnica** | Partição de Equivalência |
| **Endpoint** | POST /medicamentos |
| **Responsável** | Luis Fontinelles |

---

### Objetivo

Verificar que o sistema aceita apenas cadastros de medicamento com nome preenchido, rejeitando valores ausentes ou vazios.

---

### Técnica Aplicada

O campo `nome` foi analisado por particionamento de equivalência, dividindo os valores possíveis em partições válidas e inválidas.

---

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Inválido | Campo `nome` vazio ou ausente | 400 — Nome do medicamento é obrigatório |
| P2 | Válido | Campo `nome` preenchido com string não vazia | 201 — Medicamento cadastrado com sucesso |

---

### Casos de Teste Derivados

#### CT01 — Nome válido (P2)

| Campo | Valor |
|-------|-------|
| nome | Losartana |
| dosagem | 50mg |
| horario | 08:00 |

**Resultado esperado:** `201 — Medicamento cadastrado com sucesso`

---

#### CT02 — Nome vazio (P1)

| Campo | Valor |
|-------|-------|
| nome | (vazio) |
| dosagem | 50mg |
| horario | 08:00 |

**Resultado esperado:** `400 — Nome do medicamento é obrigatório`

---

#### CT03 — Nome ausente (P1)

| Campo | Valor |
|-------|-------|
| nome | (campo não enviado) |
| dosagem | 50mg |
| horario | 08:00 |

**Resultado esperado:** `400 — Nome do medicamento é obrigatório`

---

### Rastreabilidade

| Tipo | Referência |
|------|-----------|
| Requisito | RF1 |
| Modo de falha | F3 |
