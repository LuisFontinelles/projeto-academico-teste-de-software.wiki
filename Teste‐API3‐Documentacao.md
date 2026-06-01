Aqui está a documentação completa em Markdown para a API do endpoint de **Idosos** cobrindo todo o ciclo do CRUD (conforme implementado e com os padrões do sistema). Conforme solicitado, nenhum arquivo novo foi criado.

# Documentação da API — Cadastro e Controle de Idosos

## Visão Geral do CRUD

| Método | Endpoint | Descrição | Status |
| :--- | :--- | :--- | :--- |
| **POST** | `/idosos` | Cadastro de um novo idoso e seu responsável | Implementado |
| **GET** | `/idosos` | Listagem de todos os idosos cadastrados | Implementado |
| **GET** | `/idosos/:id` | Detalhamento de um idoso específico por ID | Implementado |
| **PUT** | `/idosos/:id` | Atualização dos dados do idoso | *Não implementado na rota* |
| **DELETE**| `/idosos/:id` | Remoção do cadastro do idoso | *Não implementado na rota* |

---

## Endpoint: Criar Idoso

`POST /idosos`

### Descrição

Responsável pelo cadastro de novos idosos associados a um responsável maior de idade. O endpoint valida regras de negócio estritas como:
- Idade mínima de **65 anos** para o idoso.
- Idade mínima de **18 anos** para o responsável do idoso.

### Requisição

#### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

#### Body

```json
{
  "nome": "string",
  "dataNascimento": "YYYY-MM-DD",
  "responsavelNome": "string",
  "responsavelDataNascimento": "YYYY-MM-DD",
  "responsavelTelefone": "string",
  "dependenciaFuncional": false,
  "dependenciaCognitiva": false,
  "observacoes": "string"
}
```

### Respostas

#### 201 — Idoso cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Dona Josefa",
    "dataNascimento": "1961-06-01",
    "idade": 65,
    "responsavelNome": "Maria Filha",
    "responsavelDataNascimento": "2008-06-01",
    "responsavelTelefone": "(11) 98765-4321",
    "contatoUrgenciaNome": "Maria Filha",
    "contatoUrgenciaTelefone": "(11) 98765-4321",
    "contatoUrgenciaRelacao": null,
    "dependenciaFuncional": false,
    "dependenciaCognitiva": false,
    "observacoes": null,
    "criadoEm": "2026-06-01T22:16:21.000Z"
  }
}
```

#### 400 — Nome do idoso inválido

```json
{
  "status": "erro",
  "mensagem": "Nome do idoso é obrigatório",
  "codigoErro": "NOME_INVALIDO",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

#### 400 — Nome do idoso muito longo (máximo 100 caracteres)

```json
{
  "status": "erro",
  "mensagem": "Nome deve ter no máximo 100 caracteres",
  "codigoErro": "NOME_MUITO_LONGO",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

#### 400 — Data de nascimento do idoso inválida ou vazia

```json
{
  "status": "erro",
  "mensagem": "Data de nascimento é obrigatória e deve estar no formato YYYY-MM-DD",
  "codigoErro": "DATA_NASCIMENTO_INVALIDA",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

#### 400 — Idade do idoso insuficiente (< 65 anos)

```json
{
  "status": "erro",
  "mensagem": "Idade insuficiente para cadastro de idoso",
  "codigoErro": "IDOSO_IDADE_INVALIDA",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

#### 400 — Nome do responsável inválido ou vazio

```json
{
  "status": "erro",
  "mensagem": "Nome do responsável é obrigatório",
  "codigoErro": "RESPONSAVEL_NOME_INVALIDO",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

#### 400 — Idade do responsável insuficiente (< 18 anos)

```json
{
  "status": "erro",
  "mensagem": "Responsável deve ser maior de idade",
  "codigoErro": "RESPONSAVEL_IDADE_INVALIDA",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

#### 400 — Telefone do responsável inválido ou vazio

```json
{
  "status": "erro",
  "mensagem": "Telefone do responsável é obrigatório",
  "codigoErro": "RESPONSAVEL_TELEFONE_INVALIDO",
  "timestamp": "2026-06-01T22:16:21.000Z"
}
```

---

## Endpoint: Listar Idosos

`GET /idosos`

### Descrição

Recupera a listagem completa de todos os idosos cadastrados no sistema.

### Requisição

#### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Respostas

#### 200 — Lista retornada com sucesso

```json
[
  {
    "id": 1,
    "nome": "Dona Josefa",
    "dataNascimento": "1961-06-01",
    "idade": 65,
    "responsavelNome": "Maria Filha",
    "responsavelDataNascimento": "2008-06-01",
    "responsavelTelefone": "(11) 98765-4321",
    "contatoUrgenciaNome": "Maria Filha",
    "contatoUrgenciaTelefone": "(11) 98765-4321",
    "contatoUrgenciaRelacao": null,
    "dependenciaFuncional": false,
    "dependenciaCognitiva": false,
    "observacoes": null,
    "criadoEm": "2026-06-01T22:16:21.000Z"
  }
]
```

---

## Endpoint: Detalhar Idoso

`GET /idosos/:id`

### Descrição

Busca as informações detalhadas de um idoso específico cadastrado com base em seu ID único de identificação.

### Requisição

#### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Respostas

#### 200 — Detalhes do idoso retornados com sucesso

```json
{
  "id": 1,
  "nome": "Dona Josefa",
  "dataNascimento": "1961-06-01",
  "idade": 65,
  "responsavelNome": "Maria Filha",
  "responsavelDataNascimento": "2008-06-01",
  "responsavelTelefone": "(11) 98765-4321",
  "contatoUrgenciaNome": "Maria Filha",
  "contatoUrgenciaTelefone": "(11) 98765-4321",
  "contatoUrgenciaRelacao": null,
  "dependenciaFuncional": false,
  "dependenciaCognitiva": false,
  "observacoes": null,
  "criadoEm": "2026-06-01T22:16:21.000Z"
}
```

#### 404 — Idoso não encontrado

```json
{
  "status": "erro",
  "mensagem": "Idoso não encontrado",
  "codigoErro": "IDOSO_NAO_ENCONTRADO"
}
```

---

## Endpoint: Atualizar Idoso (Não implementado)

`PUT /idosos/:id`

### Descrição

*Este endpoint não está exposto nas rotas de idosos do backend atual.* Caso venha a ser implementado seguindo o padrão de medicamentos, seu comportamento esperado de contrato seria:

#### Body esperado para a requisição
```json
{
  "nome": "string",
  "responsavelNome": "string",
  "responsavelTelefone": "string",
  "dependenciaFuncional": true,
  "dependenciaCognitiva": false,
  "observacoes": "string"
}
```

#### Resposta de sucesso esperada (200)
```json
{
  "status": "sucesso",
  "mensagem": "Dados do idoso atualizados com sucesso",
  "dados": {
    "id": 1,
    "nome": "Dona Josefa Silva",
    "dataNascimento": "1961-06-01",
    "idade": 65,
    "responsavelNome": "Maria Filha",
    "responsavelDataNascimento": "2008-06-01",
    "responsavelTelefone": "(11) 98765-4321",
    "dependenciaFuncional": true,
    "dependenciaCognitiva": false,
    "observacoes": "Atualização de observações",
    "criadoEm": "2026-06-01T22:16:21.000Z"
  }
}
```

#### Resposta de erro esperada (404 — Idoso não encontrado)
```json
{
  "status": "erro",
  "mensagem": "Idoso não encontrado",
  "codigoErro": "IDOSO_NAO_ENCONTRADO"
}
```

---

## Endpoint: Remover Idoso (Não implementado)

`DELETE /idosos/:id`

### Descrição

*Este endpoint não está exposto nas rotas de idosos do backend atual.* Caso venha a ser implementado seguindo o padrão de medicamentos, seu comportamento esperado de contrato seria:

#### Resposta de sucesso esperada (200)
```json
{
  "status": "sucesso",
  "mensagem": "Idoso removido com sucesso"
}
```

#### Resposta de erro esperada (404 — Idoso não encontrado)
```json
{
  "status": "erro",
  "mensagem": "Idoso não encontrado",
  "codigoErro": "IDOSO_NAO_ENCONTRADO"
}
```
