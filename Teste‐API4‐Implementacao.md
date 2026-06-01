# Implementação do Teste de API no Postman

Instruções passo a passo para a configuração, execução e validação automatizada do endpoint `GET /api/idosos` através da ferramenta Postman.

## Passo a Passo para Configuração

1. Abra o **Postman** em seu ambiente local.
2. Crie uma nova requisição HTTP clicando no botão **"+"** (New Request).
3. Certifique-se de que o método selecionado no dropdown está configurado como **`GET`**.
4. No campo de endereço da URL, insira: `http://localhost:8080/api/idosos` (ou a porta correspondente ao seu ambiente local).
5. Certifique-se de que não há nenhum corpo (Body) configurado na requisição, mantendo a aba *Body* marcada como *none*.

## Scripts de Validação Automatizada (Aba Tests)

Para garantir que o contrato da API não seja quebrado e que as regras de negócio de dependências e observações retornem de forma correta, adicione os seguintes testes na aba **Tests** do Postman:

```javascript
// Teste 1: Validar o status HTTP de sucesso
pm.test("Status code deve ser 200 OK", function () {
    pm.response.to.have.status(200);
});

// Teste 2: Validar se a API retorna uma lista (Array)
pm.test("Validar se o retorno da API é uma lista", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

// Teste 3: Validar a integridade dos dados críticos do primeiro idoso da lista
pm.test("Validar campos críticos do Idoso (Responsável, Dependências e Observações)", function () {
    var jsonData = pm.response.json();
    if(jsonData.length > 0) {
        var idoso = jsonData[0];
        pm.expect(idoso).to.have.property('nome');
        pm.expect(idoso).to.have.property('responsavelNome');
        pm.expect(idoso).to.have.property('dependenciaFuncional');
        pm.expect(idoso).to.have.property('dependenciaCognitiva');
        pm.expect(idoso).to.have.property('observacoes');
    }
});