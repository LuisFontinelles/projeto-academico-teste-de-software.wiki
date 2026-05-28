# Modelagem BVA1 — Análise de Valor de Borda: campo `medicamentoId`

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | BVA1 |
| **Técnica** | Análise de Valor de Borda |
| **Endpoint** | POST /doses |
| **Responsável** | Luis Fontinelles |

---

### Objetivo

Verificar o comportamento do sistema nos valores limites do campo `medicamentoId`, identificando se valores inválidos (zero, negativos, inexistentes) são corretamente rejeitados.

---

### Técnica Aplicada

O campo `medicamentoId` aceita apenas IDs inteiros positivos de medicamentos cadastrados. A análise de valor de borda examina os limites inferior (1 = primeiro ID válido) e valores abaixo dele.

---

### Valores de Borda

| Valor | Tipo | Descrição | Resultado Esperado |
|-------|------|-----------|-------------------|
| 0 | Limite inferior inválido | Abaixo do menor ID possível | 400 — ID do medicamento é obrigatório / inválido |
| 1 | Limite inferior válido | Primeiro ID possível (se existir) | 201 — Dose registrada com sucesso |
| 9999 | Valor fora do domínio | ID inexistente no sistema | 400/404 — Medicamento não encontrado |

---

### Casos de Teste Derivados

#### CT01 — medicamentoId válido (limite inferior válido)

| Campo | Valor |
|-------|-------|
| medicamentoId | 1 |
| administradoPor | João |

**Pré-condição:** Medicamento com ID 1 deve estar cadastrado.

**Resultado esperado:** `201 — Dose registrada com sucesso`

---

#### CT02 — medicamentoId = 0 (limite inferior inválido)

| Campo | Valor |
|-------|-------|
| medicamentoId | 0 |
| administradoPor | João |

**Resultado esperado:** `400 — ID do medicamento é obrigatório`

---

#### CT03 — medicamentoId inexistente

| Campo | Valor |
|-------|-------|
| medicamentoId | 9999 |
| administradoPor | João |

**Resultado esperado:** `400 — Medicamento não encontrado`

---

### Rastreabilidade

| Tipo | Referência |
|------|-----------|
| Requisito | RF5 |
| Modo de falha | F2 |
