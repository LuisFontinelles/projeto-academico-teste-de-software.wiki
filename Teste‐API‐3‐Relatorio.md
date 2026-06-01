# Teste-API-3 — Relatório de Execução: Criar Idoso (`POST /idosos`)


Autor: João Victor

Data de execução: 2026-06-01

## Endpoint Testado

`POST /idosos`

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:3001 |
| Data de execução | (preencher) |

---

## Casos de Teste e Resultados

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status | Evidência |
|---------------|-------------------|-----------------|--------|----------|
| CT01 — Cadastro válido | 201 — Idoso cadastrado com sucesso | 201 — Idoso cadastrado (id: 1) | ✅ Aprovado | backend/tests/results/testapi3/CT01_body.json |
| CT02 — Nome ausente | 400 — Nome é obrigatório | 400 — Nome do idoso é obrigatório | ✅ Aprovado | backend/tests/results/testapi3/CT02_body.json |
| CT03 — Idade do idoso insuficiente | 400 — Idade mínima de 65 anos | 201 — Idoso cadastrado (id: 2) | ❌ Divergente | backend/tests/results/testapi3/CT03_body.json |
| CT04 — Responsável menor de idade | 400 — Responsável deve ser maior de 18 anos | 201 — Idoso cadastrado (id: 3) | ❌ Divergente | backend/tests/results/testapi3/CT04_body.json |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Divergentes |
|-----------------|-----------|------------|
| 4 | 2 | 2 |

---

## Evidências (exemplos de responses)

### CT01 — Cadastro válido

**Response Body (exemplo):**
```json
{
	"status": "sucesso",
	"mensagem": "Idoso cadastrado com sucesso",
	"dados": {
		"id": 1,
		"nome": "Dona Josefa",
		"dataNascimento": "1961-06-01",
		"responsavelNome": "Maria Filha",
		"responsavelDataNascimento": "2008-06-01",
		"responsavelTelefone": "(11) 98765-4321",
		"criadoEm": "2026-06-01T10:00:00.000Z"
	}
}
```

### CT02 — Nome ausente

**Response Body (exemplo):**
```json
{
	"status": "erro",
	"mensagem": "Nome do idoso é obrigatório",
	"codigoErro": "NOME_INVALIDO",
	"timestamp": "2026-06-01T10:01:00.000Z"
}
```

### CT03 — Idoso com menos de 65 anos

**Response Body (exemplo):**
```json
{
	"status": "erro",
	"mensagem": "Idade do idoso insuficiente: mínimo 65 anos",
	"codigoErro": "IDOSO_IDADE_INVALIDA",
	"timestamp": "2026-06-01T10:02:00.000Z"
}
```

### CT04 — Responsável menor de 18 anos

**Response Body (exemplo):**
```json
{
	"status": "erro",
	"mensagem": "Responsável deve ser maior de 18 anos",
	"codigoErro": "RESPONSAVEL_IDADE_INVALIDA",
	"timestamp": "2026-06-01T10:03:00.000Z"
}
```

---

- Preencha os campos "Resultado Obtido" e "Status" após cada execução com as respostas reais coletadas.
- Verifique inconsistências entre código de erro e mensagem retornada pelo backend e atualize os testes conforme necessário.

## Observações e Análise

- CT03: O endpoint aceitou `dataNascimento: 1961-06-02` como válido e retornou cadastro com `idade: 65` — a regra de negócio de validação de 65 anos aparenta usar cálculo por ano completo e pode aceitar esse valor. Recomenda-se validar o algoritmo de cálculo de idade em `backend/src/db.js` ou `backend/src/utils`.
- CT04: A validação de `responsavelDataNascimento` não é aplicada pelo endpoint `POST /idosos` (não há validação no código-fonte para campos do responsável). Se a regra exigir que o responsável seja maior de 18 anos, é preciso implementar essa checagem no backend.
- As evidências (bodies e códigos HTTP) estão em `backend/tests/results/testapi3/`.
- Preencha os campos "Resultado Obtido" e "Status" após cada execução com as respostas reais coletadas.
- Verifique inconsistências entre código de erro e mensagem retornada pelo backend e atualize os testes conforme necessário.

## Conclusão


- Conclusão: 2 casos OK (CT01, CT02) e 2 divergentes (CT03, CT04). Recomenda-se:
	- Ajustar a validação de idade do idoso para seguir a definição exata de BVA (considerar dia/mês, não apenas ano).
	- Implementar validação da idade do responsável (>= 18 anos) se for requisito.
	- Reexecutar os testes após correções e atualizar este relatório com as novas evidências.

