# Teste-API-3 — Implementação: Visualizar Medicamentos do Idoso

## Ambiente

- Base URL: `http://localhost:3001`
- Ferramentas recomendadas: Postman / cURL
- Pasta de evidências: `tests/results/`

## Preparação

1. Iniciar backend:

```bash
cd backend
npm install
npm start
```

2. Verificar saúde da API (opcional): `GET /status` ou acessar `http://localhost:3001/docs` para ver o Swagger.

3. Configurar Postman Environment com `baseUrl = http://localhost:3001`.

## Requisições de suporte (pré-condições)

- Criar medicamento exemplo (usar antes de CT01 e CT03):

```
POST /medicamentos
Content-Type: application/json

{
  "nome": "Losartana",
  "dosagem": "50mg",
  "horario": "08:00",
  "intervalo": 12
}
```

Resposta esperada: `201` com objeto do medicamento criado.

Guarde o `id` retornado para CT04 (remoção).

## Requisições principais (Casos de Teste)

- CT01 — Lista com medicamentos cadastrados
  - Método: `GET {{baseUrl}}/medicamentos`
  - Testes Postman (scripts de teste):

```javascript
pm.test('Status is 200', () => pm.response.to.have.status(200));
pm.test('Response is an array', () => {
  const body = pm.response.json();
  pm.expect(body).to.be.an('array');
});
```

- CT02 — Lista vazia
  - Zerar base (reiniciar servidor ou executar rota de reset se existir) e executar `GET /medicamentos`.

- CT03 — Medicamento com intervalo configurado
  - Criar medicamento com `intervalo` e executar `GET /medicamentos`.
  - Verificar campo `horarios` no objeto retornado.

- CT04 — Exclusão refletida na lista
  - `DELETE /medicamentos/:id` usando `id` obtido no POST de suporte.
  - Executar `GET /medicamentos` e verificar remoção.


## Observações técnicas

- Se a API retornar `horarios` vazio apesar de `intervalo` informado, verificar a função `gerarRotina` em `backend/src/db.js`.
- Lembre-se de rodar `npm install` no diretório `backend` antes de executar os testes.
