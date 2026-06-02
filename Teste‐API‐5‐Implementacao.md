# Implementação no Postman — Teste de API 5

Instruções passo a passo para a configuração, execução e validação automatizada do endpoint `GET /api/medicamentos/pendentes` através da ferramenta Postman.

## Passo a Passo para Configuração

1. Abra o **Postman** em seu ambiente local.
2. Crie uma nova requisição HTTP clicando no botão **"+"** (New Request).
3. Certifique-se de que o método selecionado no dropdown está configurado como **`GET`**.
4. No campo de endereço da URL, insira: `http://localhost:3001/api/medicamentos/pendentes` (ou a porta correspondente ao seu ambiente de execução local).
5. Certifique-se de que não há nenhum corpo (Body) configurado na requisição, mantendo a aba *Body* marcada como *none*.

---

## Scripts de Validação Automatizada (Aba Tests)

Para garantir que o contrato do motor de regras de alertas não seja quebrado e que as propriedades de tempo de atraso e status crítico retornem de forma correta, adicione os seguintes testes na aba **Tests** do Postman:

```javascript
// Teste 1: Validar o status HTTP de sucesso da consulta de monitoramento
pm.test("Status code deve ser 200 OK", function () {
    pm.response.to.have.status(200);
});

// Teste 2: Validar se a API retorna uma estrutura de lista (Array), mesmo se vazia
pm.test("Validar se o retorno da API é uma lista", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

// Teste 3: Validar a integridade dos dados críticos de alertas quando houver medicamentos atrasados
pm.test("Validar campos críticos do Alerta de Pendência (Medicamento, Status e Tempo de Atraso)", function () {
    var jsonData = pm.response.json();
    if (jsonData.length > 0) {
        var alerta = jsonData[0];
        pm.expect(alerta).to.have.property('nomeMedicamento');
        pm.expect(alerta).to.have.property('horarioPlanejado');
        pm.expect(alerta).to.have.property('status');
        pm.expect(alerta).to.have.property('tempoAtrasoMinutos');
        
        // Validação complementar da regra de negócio de atraso ativo
        pm.expect(alerta.status).to.eql("ATRASADO");
    }
});