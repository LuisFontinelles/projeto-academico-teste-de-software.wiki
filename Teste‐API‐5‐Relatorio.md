# Relatório de Execução — Teste de API 5

## Endpoint Testado

`GET /medicamentos`

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3001 |
| Data de execução | 01/06/2026 |

---

## Casos de Teste e Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Listagem Vazia (Agenda sem medicamentos) | 200 — Retornar lista vazia com sucesso | 200 — Retornar lista vazia com sucesso | ✅ Aprovado |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2 | 2 | 0 |

---

## Evidências

### CT01 — Listagem Vazia (Agenda sem medicamentos)

**Métricas da Resposta:**
* **Status HTTP:** 200 OK
* **Tempo de Resposta:** 8 ms
* **Tamanho do Payload:** 267 B

**Response Body:**
```json
[]