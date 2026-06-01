# Relatório de Execução — Teste de API 2

## Endpoint Testado

`GET /idosos`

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
| CT01 — Listagem válida (Usuário Autenticado) | 200 — Lista de idosos retornada com sucesso | 200 — Lista de idosos retornada com sucesso | ✅ Aprovado |
| CT02 — Estrutura de Contrato (Array) | 200 — Dados encapsulados em formato de lista | 200 — Dados encapsulados em formato de lista | ✅ Aprovado |
| CT03 — Integridade de Campos Críticos | 200 — Presença das propriedades essenciais do idoso | 200 — Presença das propriedades essenciais do idoso | ✅ Aprovado |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

---

## Evidências

### CT01 / CT02 / CT03 — Consulta com Sucesso e Validação de Campos

**Métricas da Resposta:**
* **Status HTTP:** 200 OK
* **Tempo de Resposta:** 8 ms
* **Tamanho do Payload:** 659 B

**Response Body:**
```json
[
  {
    "id": 1,
    "nome": "catarina",
    "dataNascimento": "1950-10-09",
    "idade": 75,
    "responsavelNome": "joao",
    "responsavelDataNascimento": "2002-10-05",
    "responsavelTelefone": "12312893789",
    "contatoUrgenciaNome": "joao",
    "contatoUrgenciaTelefone": "12312893789",
    "contatoUrgenciaRelacao": null,
    "dependenciaFuncional": false,
    "dependenciaCognitiva": false,
    "observacoes": "acamada",
    "criadoEm": "2026-06-01T22:29:30.491Z"
  }
]