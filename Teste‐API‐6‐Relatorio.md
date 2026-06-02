# Relatório de Execução — Teste de API 5 (Falha Detectada)

## Endpoint Testado

`GET /api/medicamentos/pendentes`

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
| **CT01** — Validação do Endpoint de Pendências | 200 — Conexão estável e retorno de Array | 404 — Rota não localizada no servidor | ❌ Reprovado |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados | Taxa de Sucesso |
|-----------------|-----------|------------|-----------------|
| 2 | 0 | 2 | 0% |

---

## Evidências

### CT01 — Falha de Mapeamento de Rota (404 Not Found)

**Métricas da Resposta:**
* **Status HTTP:** 404 Not Found ❌
* **Tempo de Resposta:** 6 ms
* **Tamanho do Payload:** 375 B

**Response Body (Objeto de Erro Capturado):**
```json
{
  "status": "erro",
  "mensagem": "Rota não encontrada ou recurso inexistente",
  "codigoErro": "RESOURCE_NOT_FOUND"
}