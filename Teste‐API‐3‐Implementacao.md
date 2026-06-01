# Teste-API-3 — Implementação: Criar Idoso (`POST /idosos`)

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

## Endpoint testado

`POST /idosos`

### Configuração da Requisição

- Headers:

  | Content-Type | application/json |

- Autenticação: Não aplicável

## Casos de Teste (implementação no Postman)

### CT01 — Cadastro de idoso com dados válidos

Body (request):

```json
{
  "nome": "Dona Josefa",
  "dataNascimento": "1961-06-01",
  "responsavelNome": "Maria Filha",
  "responsavelDataNascimento": "2008-06-01",
  "responsavelTelefone": "(11) 98765-4321"
}
```

Tests (Postman → Tests):

```javascript
pm.test('Status code deve ser 201', function () {
  pm.response.to.have.status(201);
});
pm.test('Resposta contém campo status e sucesso', function () {
  var json = pm.response.json();
  pm.expect(json).to.have.property('status');
  pm.expect(json.status).to.eql('sucesso');
});
pm.test('Resposta contém dados do idoso', function () {
  var json = pm.response.json();
  pm.expect(json.dados).to.have.property('id');
  pm.expect(json.dados.nome).to.eql('Dona Josefa');
});
```

### CT02 — Nome ausente (validação)

Body (request):

```json
{
  "nome": "",
  "dataNascimento": "1961-06-01",
  "responsavelNome": "Maria Filha",
  "responsavelDataNascimento": "2008-06-01",
  "responsavelTelefone": "(11) 98765-4321"
}
```

Tests (Postman → Tests):

```javascript
pm.test('Status code deve ser 400', function () {
  pm.response.to.have.status(400);
});
pm.test('Mensagem de erro de nome', function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.include('Nome');
});
pm.test('Código de erro correto', function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql('NOME_INVALIDO');
});
```

### CT03 — Idoso com menos de 65 anos (validação de `dataNascimento`)

Body (request):

```json
{
  "nome": "Joao",
  "dataNascimento": "1961-06-02",
  "responsavelNome": "Carlos",
  "responsavelDataNascimento": "1980-01-01",
  "responsavelTelefone": "(11) 91234-5678"
}
```

Tests (Postman → Tests):

```javascript
pm.test('Status code deve ser 400', function () {
  pm.response.to.have.status(400);
});
pm.test('Mensagem de erro de idade do idoso', function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.include('idade');
});
pm.test('Código de erro correto', function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql('IDOSO_IDADE_INVALIDA');
});
```

### CT04 — Responsável menor de 18 anos (validação de `responsavelDataNascimento`)

Body (request):

```json
{
  "nome": "Ana",
  "dataNascimento": "1950-01-01",
  "responsavelNome": "Pedro",
  "responsavelDataNascimento": "2008-06-02",
  "responsavelTelefone": "(11) 90000-0000"
}
```

Tests (Postman → Tests):

```javascript
pm.test('Status code deve ser 400', function () {
  pm.response.to.have.status(400);
});
pm.test('Mensagem de erro de idade do responsável', function () {
  var json = pm.response.json();
  pm.expect(json.mensagem).to.include('responsável');
});
pm.test('Código de erro correto', function () {
  var json = pm.response.json();
  pm.expect(json.codigoErro).to.eql('RESPONSAVEL_IDADE_INVALIDA');
});
```

## Arquivo da Coleção

Adicione ou atualize os casos acima na coleção `tests/api/caresenior-api.postman_collection.json`.

## Observações

- Ajuste as expectativas dos testes conforme as mensagens e códigos de erro reais retornados pelo backend.
- Posso gerar a coleção Postman com esses cenários se desejar.


