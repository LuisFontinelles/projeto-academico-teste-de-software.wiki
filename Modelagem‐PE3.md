# Teste de API 3 — Modelagem: Criar Idoso (`POST /idosos`)

## Endpoint

`POST /idosos`

## Técnica Aplicada: Particionamento de Equivalência e Análise de Valor Limite

O endpoint `POST /idosos` permite o cadastro de novos idosos no sistema. A modelagem de testes utiliza Particionamento de Equivalência para os campos de texto e lógicos, e Análise de Valor Limite para os campos de data de nascimento para validar as regras de negócio de idade: **idade mínima de 65 anos para o idoso** e **idade mínima de 18 anos para o responsável**.

---

### Partições de Equivalência — Campo: `nome` (Idoso)

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P1** | Válido | Nome preenchido (1 a 100 caracteres) | Idoso cadastrado com sucesso |
| **P2** | Inválido — vazio | Campo `nome` vazio ou ausente | Nome é obrigatório |
| **P3** | Inválido — muito longo | Nome com mais de 100 caracteres | Nome deve ter no máximo 100 caracteres |

### Partições de Equivalência — Campo: `dataNascimento` (Idoso)

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P4** | Válido | Formato `YYYY-MM-DD` com idade maior ou igual a 65 anos | Idoso cadastrado com sucesso |
| **P5** | Inválido — formato errado | Formato diferente de `YYYY-MM-DD` | Data de nascimento inválida |
| **P6** | Inválido — idade insuficiente | Idade menor que 65 anos | O sistema requer idade mínima de 65 anos para o idoso |

### Análise de Valor Limite — Campo: `dataNascimento` (Idoso)
Considerando a regra de idade mínima de **65 anos** (Data atual de referência: 2026-06-01):
* *Nascimento em 1961-06-01 completa 65 anos exatos.*

| Índice | Valor (Exemplo para data atual 2026-06-01) | Classe | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **VL1** | `1961-06-02` (64 anos, 11 meses e 30 dias) | Abaixo do limite (inválido) | Idade insuficiente para cadastro de idoso |
| **VL2** | `1961-06-01` (65 anos exatos) | No limite inferior (válido) | Idoso cadastrado com sucesso |
| **VL3** | `1961-05-31` (65 anos e 1 dia) | Acima do limite inferior (válido) | Idoso cadastrado com sucesso |

---

### Partições de Equivalência — Campo: `responsavelNome`

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P7** | Válido | Nome preenchido (1 a 100 caracteres) | Idoso cadastrado com sucesso |
| **P8** | Inválido — vazio | Campo `responsavelNome` vazio ou ausente | Nome do responsável é obrigatório |

### Partições de Equivalência — Campo: `responsavelDataNascimento`

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P9** | Válido | Formato `YYYY-MM-DD` com idade maior ou igual a 18 anos | Idoso cadastrado com sucesso |
| **P10** | Inválido — idade insuficiente | Idade do responsável menor que 18 anos | O responsável deve ser maior de idade (mínimo 18 anos) |

### Análise de Valor Limite — Campo: `responsavelDataNascimento` (Responsável)
Considerando a regra de idade mínima de **18 anos** para o responsável (Data atual de referência: 2026-06-01):
* *Nascimento em 2008-06-01 completa 18 anos exatos.*

| Índice | Valor (Exemplo para data atual 2026-06-01) | Classe | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **VL4** | `2008-06-02` (17 anos, 11 meses e 30 dias) | Abaixo do limite (inválido) | Responsável deve ser maior de idade |
| **VL5** | `2008-06-01` (18 anos exatos) | No limite inferior (válido) | Idoso cadastrado com sucesso |

### Partições de Equivalência — Campo: `responsavelTelefone`

| Índice | Partição | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **P11** | Válido | Telefone preenchido (formato livre) | Idoso cadastrado com sucesso |
| **P12** | Inválido — vazio | Campo `responsavelTelefone` vazio ou ausente | Telefone do responsável é obrigatório |

---

## Casos de Teste

### CT01 — Cadastro de idoso com dados válidos (P1 + P4 + VL2 + P7 + P9 + VL5 + P11)

```json
{
  "nome": "Dona Josefa",
  "dataNascimento": "1961-06-01",
  "responsavelNome": "Maria Filha",
  "responsavelDataNascimento": "2008-06-01",
  "responsavelTelefone": "(11) 98765-4321",
}