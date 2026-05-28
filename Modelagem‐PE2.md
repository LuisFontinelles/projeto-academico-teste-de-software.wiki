# Modelagem PE2 — Partição de Equivalência: campo `administradoPor`

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | PE2 |
| **Técnica** | Partição de Equivalência |
| **Endpoint** | POST /doses |
| **Responsável** | Luis Fontinelles |

---

### Objetivo

Verificar que o sistema exige o preenchimento do campo `administradoPor` ao registrar uma dose, garantindo rastreabilidade de quem administrou o medicamento.

---

### Técnica Aplicada

O campo `administradoPor` foi analisado por particionamento de equivalência, identificando partições válidas e inválidas.

---

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Inválido | Campo `administradoPor` vazio ou ausente | 400 — Nome de quem administrou é obrigatório |
| P2 | Válido | Campo `administradoPor` preenchido com nome | 201 — Dose registrada com sucesso |

---

### Casos de Teste Derivados

#### CT01 — Administrador informado (P2)

| Campo | Valor |
|-------|-------|
| medicamentoId | 1 |
| administradoPor | Maria Silva |

**Resultado esperado:** `201 — Dose registrada com sucesso`

---

#### CT02 — Administrador vazio (P1)

| Campo | Valor |
|-------|-------|
| medicamentoId | 1 |
| administradoPor | (vazio) |

**Resultado esperado:** `400 — Nome de quem administrou é obrigatório`

---

#### CT03 — Administrador ausente (P1)

| Campo | Valor |
|-------|-------|
| medicamentoId | 1 |
| administradoPor | (campo não enviado) |

**Resultado esperado:** `400 — Nome de quem administrou é obrigatório`

---

### Rastreabilidade

| Tipo | Referência |
|------|-----------|
| Requisito | RF5 |
| Modo de falha | F5 |
