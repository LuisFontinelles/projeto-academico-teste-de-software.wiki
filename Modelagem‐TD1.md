# Modelagem TD1 — Tabela de Decisão: POST /medicamentos

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | TD1 |
| **Técnica** | Tabela de Decisão |
| **Endpoint** | POST /medicamentos |
| **Responsável** | Luis Fontinelles |

---

### Objetivo

Verificar o comportamento do sistema para as combinações de validade dos três campos obrigatórios do cadastro de medicamento: `nome`, `dosagem` e `horario`.

---

### Técnica Aplicada

Tabela de decisão cobrindo as combinações críticas de validade dos campos obrigatórios. Cada coluna representa um caso de teste (regra de decisão).

---

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 — Nome preenchido | S | N | S | S |
| R2 — Dosagem preenchida | S | S | N | S |
| R3 — Horário válido (HH:MM) | S | S | S | N |
| **Resultado esperado** | **201 Cadastrado** | **400 Nome obrigatório** | **400 Dosagem obrigatória** | **400 Horário inválido** |

---

### Casos de Teste Derivados

#### CT01 — Todos os campos válidos (R1 + R2 + R3 satisfeitas)

| Campo | Valor |
|-------|-------|
| nome | Losartana |
| dosagem | 50mg |
| horario | 08:00 |

**Resultado esperado:** `201 — Medicamento cadastrado com sucesso`

---

#### CT02 — Nome ausente (R1 violada)

| Campo | Valor |
|-------|-------|
| nome | (vazio) |
| dosagem | 50mg |
| horario | 08:00 |

**Resultado esperado:** `400 — Nome do medicamento é obrigatório`

---

#### CT03 — Dosagem ausente (R2 violada)

| Campo | Valor |
|-------|-------|
| nome | Atenolol |
| dosagem | (vazio) |
| horario | 08:00 |

**Resultado esperado:** `400 — Dosagem é obrigatória`

---

#### CT04 — Horário inválido (R3 violada)

| Campo | Valor |
|-------|-------|
| nome | Rivotril |
| dosagem | 2mg |
| horario | 99:99 |

**Resultado esperado:** `400 — Horário inválido. Use o formato HH:MM`

---

### Rastreabilidade

| Tipo | Referência |
|------|-----------|
| Requisito | RF1 |
| Modo de falha | F1, F3, F4 |
