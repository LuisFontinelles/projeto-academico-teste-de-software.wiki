# Modelagem TD2 — Tabela de Decisão: POST /doses

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | TD2 |
| **Técnica** | Tabela de Decisão |
| **Endpoint** | POST /doses |
| **Responsável** | Luis Fontinelles |

---

### Objetivo

Verificar o comportamento do sistema para as combinações de validade dos campos obrigatórios do registro de dose: `medicamentoId` e `administradoPor`.

---

### Técnica Aplicada

Tabela de decisão cobrindo as combinações críticas de validade dos campos obrigatórios do endpoint POST /doses.

---

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| R1 — medicamentoId válido (> 0 e existente) | S | N | S | N |
| R2 — administradoPor preenchido | S | S | N | N |
| **Resultado esperado** | **201 Registrado** | **400 ID inválido** | **400 Administrador obrigatório** | **400 ID inválido** |

---

### Casos de Teste Derivados

#### CT01 — Todos os campos válidos (R1 + R2 satisfeitas)

| Campo | Valor |
|-------|-------|
| medicamentoId | 1 |
| administradoPor | Maria Silva |

**Pré-condição:** Medicamento com ID 1 cadastrado.

**Resultado esperado:** `201 — Dose registrada com sucesso`

---

#### CT02 — medicamentoId inválido (R1 violada)

| Campo | Valor |
|-------|-------|
| medicamentoId | 0 |
| administradoPor | Maria Silva |

**Resultado esperado:** `400 — ID do medicamento é obrigatório`

---

#### CT03 — administradoPor vazio (R2 violada)

| Campo | Valor |
|-------|-------|
| medicamentoId | 1 |
| administradoPor | (vazio) |

**Resultado esperado:** `400 — Nome de quem administrou é obrigatório`

---

#### CT04 — Ambos os campos inválidos (R1 + R2 violadas)

| Campo | Valor |
|-------|-------|
| medicamentoId | 0 |
| administradoPor | (vazio) |

**Resultado esperado:** `400 — ID do medicamento é obrigatório` (primeira validação disparada)

---

### Rastreabilidade

| Tipo | Referência |
|------|-----------|
| Requisito | RF5 |
| Modo de falha | F2, F5 |
