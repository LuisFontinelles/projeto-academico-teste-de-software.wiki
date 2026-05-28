# Análise e Controle de Risco de Produto

## Escopo

Análise FMEA do produto **CareSenior** — sistema de gerenciamento de medicamentos para cuidado familiar compartilhado de idosos. A análise cobre os comportamentos especificados nos requisitos funcionais RF1 a RF7, identificando modos de falha de produto (não de processo ou operação).

---

## Tabela FMEA

| # | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação de Controle |
|---|--------|---------------|--------|-------|---|---|---|-----|-----------------|
| F1 | Cadastrar medicamento | Sistema aceitar horário em formato inválido (ex: 99:99) | Medicamento cadastrado sem horário válido; dose não é alertada no momento correto, comprometendo a saúde do idoso | Ausência de validação de formato HH:MM no endpoint POST /medicamentos | 8 | 4 | 2 | 64 | TF1 — Teste de validação de formato de horário |
| F2 | Registrar dose | Sistema aceitar medicamentoId inexistente ou zero | Dose registrada sem vínculo real a medicamento; histórico de administração inconsistente | Ausência de verificação de existência do medicamento antes de registrar a dose | 7 | 5 | 3 | 105 | TF2 — Teste de valor limite para medicamentoId |
| F3 | Cadastrar medicamento | Sistema aceitar cadastro com nome vazio | Medicamento sem identificação; cuidador não consegue distinguir qual remédio deve ser administrado | Ausência de validação de campo obrigatório `nome` | 7 | 5 | 2 | 70 | TF3 — Teste de campo obrigatório nome |
| F4 | Cadastrar medicamento | Sistema aceitar cadastro com dosagem vazia | Dose administrada incorretamente ou em quantidade errada por falta de informação | Ausência de validação de campo obrigatório `dosagem` | 9 | 5 | 2 | 90 | TF4 — Teste de campo obrigatório dosagem |
| F5 | Registrar dose | Sistema aceitar registro de dose sem informar administradoPor | Impossibilidade de rastrear quem administrou a dose; perda de responsabilidade e auditoria | Ausência de validação de campo obrigatório `administradoPor` | 6 | 5 | 2 | 60 | TF5 — Teste de campo obrigatório administradoPor |
| F6 | Listar doses pendentes | Sistema retornar dose como pendente para medicamento já administrado no dia | Cuidador administra dose duplicada; risco direto à saúde do idoso por overdose | Lógica de verificação de administração diária incorreta ou ausente | 9 | 3 | 4 | 108 | TF6 — Teste de dose pendente após administração no mesmo dia |
| F7 | Registrar dose | Sistema aceitar data de dose em formato inválido (ex: 28-05-2026) | Dose registrada com data incorreta; histórico de administração inconsistente e relatórios incorretos | Ausência de validação de formato YYYY-MM-DD no campo `data` | 5 | 4 | 2 | 40 | TF7 — Teste de formato de data |

**Legenda:**
- **S** — Severidade (1–10): impacto do efeito caso a falha ocorra
- **O** — Ocorrência (1–10): probabilidade de a causa ocorrer
- **D** — Detecção (1–10): dificuldade de detectar a falha antes de chegar ao usuário (1 = fácil detectar)
- **RPN** = S × O × D (Risk Priority Number)

---

## Matriz FMEA — Severidade × Ocorrência

A matriz abaixo posiciona cada modo de falha conforme sua Severidade (eixo vertical) e Ocorrência (eixo horizontal). Modos de falha no quadrante superior direito são os de maior prioridade.

```
Severidade
  10 |         |         |         |         |
   9 |         |         |  F4     |  F6     |
   8 |         |         |  F1     |         |
   7 |         |         |  F3     |  F2     |
   6 |         |         |  F5     |         |
   5 |         |         |         |  F7     |
   4 |         |         |         |         |
   3 |         |         |         |         |
   2 |         |         |         |         |
   1 |         |         |         |         |
     +----+----+----+----+----+----+----+----+
              1    2    3    4    5    6   Ocorrência
```

| Zona | RPN | Modos de Falha | Prioridade |
|------|-----|----------------|------------|
| 🔴 Crítico | RPN ≥ 100 | F6 (108), F2 (105) | Alta — ação imediata |
| 🟡 Significativo | RPN 60–99 | F4 (90), F3 (70), F1 (64), F5 (60) | Média — planejar ação |
| 🟢 Baixo | RPN < 60 | F7 (40) | Baixa — monitorar |
