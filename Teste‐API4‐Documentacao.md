# Documentação do Endpoint — Listagem de Idosos

Documentação técnica do endpoint avaliado no Teste de API 2 do projeto CareSenior.

* **Método HTTP:** `GET`
* **URL/Endpoint:** `http://localhost:8080/api/idosos`
* **Headers Recomendados:** * `Content-Type: application/json`

## Exemplo de Resposta de Sucesso (Status 200 OK)

Quando a requisição é processada com sucesso, a API retorna uma lista de idosos mapeando suas dependências, observações e dados do responsável responsável pelo cuidado compartilhado:

```json
[
  {
    "id": 1,
    "nome": "Dona Josefa",
    "dataNascimento": "1961-06-01",
    "idade": 65,
    "responsavelNome": "Maria Filha",
    "responsavelDataNascimento": "1980-01-01",
    "responsavelTelefone": "(11) 98765-4321",
    "contatoUrgenciaNome": "Maria Filha",
    "contatoUrgenciaTelefone": "(11) 98765-4321",
    "contatoUrgenciaRelacao": null,
    "dependenciaFuncional": true,
    "dependenciaCognitiva": false,
    "observacoes": "Nenhuma",
    "criadoEm": "2026-06-01T22:00:00.000Z"
  }
]