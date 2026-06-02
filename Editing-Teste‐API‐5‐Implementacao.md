# Implementação no Postman — Teste de API 3

## Endpoint Testado

`GET http://localhost:3001/medicamentos`

## Configuração da Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 — Listagem válida (Com dados populados)

### Body (Request)

*Não aplicável (Requisições do tipo GET não utilizam corpo).*

### Testes (Postman → Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Retorno da API deve ser uma lista (Array)", function () {
    var json = pm.response.json();
    pm.expect(json).to.be.an('array');
});
pm.test("Validar integridade dos dados do primeiro medicamento", function () {
    var json = pm.response.json();
    if (json.length > 0) {
        pm.expect(json[0]).to.have.property('id');
        pm.expect(json[0]).to.have.property('nome');
        pm.expect(json[0]).to.have.property('dosagem');
        pm.expect(json[0]).to.have.property('horario');
    }
});