# Modelagem BVA2 — Análise de Valor de Borda: campo `horario`

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | BVA2 |
| **Técnica** | Análise de Valor de Borda |
| **Endpoint** | POST /medicamentos |
| **Responsável** | Luis Fontinelles |

---

### Objetivo

Verificar o comportamento do sistema nos valores limites do campo `horario` (formato HH:MM), identificando se horários no limite do intervalo válido (00:00 a 23:59) são corretamente aceitos ou rejeitados.

---

### Técnica Aplicada

O campo `horario` deve estar no formato HH:MM, onde HH ∈ [00, 23] e MM ∈ [00, 59]. A análise de valor de borda examina os limites do intervalo de horas e minutos.

---

### Valores de Borda

| Valor | Tipo | Descrição | Resultado Esperado |
|-------|------|-----------|-------------------|
| 00:00 | Limite inferior válido | Menor horário possível | 201 — Medicamento cadastrado com sucesso |
| 23:59 | Limite superior válido | Maior horário possível | 201 — Medicamento cadastrado com sucesso |
| 24:00 | Limite superior inválido | Hora fora do intervalo | 400 — Horário inválido |
| 99:99 | Valor fora do domínio | Completamente inválido | 400 — Horário inválido |

---

### Casos de Teste Derivados

#### CT01 — Horário 00:00 (limite inferior válido)

| Campo | Valor |
|-------|-------|
| nome | Losartana |
| dosagem | 50mg |
| horario | 00:00 |

**Resultado esperado:** `201 — Medicamento cadastrado com sucesso`

---

#### CT02 — Horário 23:59 (limite superior válido)

| Campo | Valor |
|-------|-------|
| nome | Atenolol |
| dosagem | 25mg |
| horario | 23:59 |

**Resultado esperado:** `201 — Medicamento cadastrado com sucesso`

---

#### CT03 — Horário 24:00 (limite superior inválido)

| Campo | Valor |
|-------|-------|
| nome | Rivotril |
| dosagem | 2mg |
| horario | 24:00 |

**Resultado esperado:** `400 — Horário inválido. Use o formato HH:MM`

---

#### CT04 — Horário 99:99 (completamente inválido)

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
| Modo de falha | F1 |
