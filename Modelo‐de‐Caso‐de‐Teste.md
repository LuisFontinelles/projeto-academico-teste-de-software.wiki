# Modelo de Caso de Teste

Template padrão utilizado pelo grupo CareSenior para documentação de casos de teste. Todas as páginas de modelagem devem seguir este modelo.

---

## Template

### Identificação

| Campo | Valor |
|-------|-------|
| **ID** | Identificador único (ex: PE1, BVA2, TD1) |
| **Técnica** | Partição de Equivalência / Análise de Valor de Borda / Tabela de Decisão |
| **Endpoint / Interface** | Rota da API ou tela testada |
| **Responsável** | Nome do integrante |

---

### Objetivo

Descrever o que o caso de teste valida e por que é relevante.

---

### Técnica Aplicada

Descrever brevemente como a técnica foi aplicada para derivar os casos de teste.

---

### Partições / Valores / Regras

Tabela com as partições (PE), valores de borda (BVA) ou regras de decisão (TD) identificadas.

---

### Casos de Teste Derivados

Para cada caso de teste:

#### CT0X — Descrição

| Campo | Valor |
|-------|-------|
| Campo testado | Valor utilizado |

**Resultado esperado:** descrição do comportamento esperado

---

### Rastreabilidade

| Tipo | Referência |
|------|-----------|
| Requisito | RF# |
| Modo de falha | F# (se aplicável) |
