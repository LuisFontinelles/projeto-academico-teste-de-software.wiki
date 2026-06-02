# Modelagem de Teste de Interface — Particionamento de Equivalência (Cadastro de Idosos)

Este documento descreve a especificação da modelagem de testes para a interface gráfica da tela de cadastro de idosos, aplicando a técnica de **Particionamento de Equivalência (PE)** para validar os campos de entrada de dados e as regras de negócio de corte do sistema CareSenior.

## Contexto da Técnica
A tela de cadastro possui três regras críticas de validação baseadas em datas e obrigatoriedade de campos. Através do Particionamento de Equivalência, dividimos os dados de entrada em partições válidas (que devem permitir o cadastro) e partições inválidas (que devem disparar mensagens de erro amigáveis em tela, sem derrubar a aplicação).

## Tabela de Particionamento de Equivalência (UI)

| Campo Avaliado | Classe Válida (Permite Cadastro) | Classe Inválida (Dispara Erro) | Caso de Teste Associado (Robot) |
| :--- | :--- | :--- | :--- |
| **Idade do Idoso** | Idade maior ou igual a 65 anos (Ex: `10/09/1945` — 80 anos) | Idade menor que 65 anos (Ex: `20/05/1980` — 46 anos) | **CT01** (Classe Válida) <br>**CT02** (Classe Inválida) |
| **Idade do Responsável** | Idade maior ou igual a 18 anos (Ex: `05/10/2002` — 23 anos) | Idade menor que 18 anos (Ex: `01/01/2015` — 11 anos) | **CT01** (Classe Válida) <br>**CT03** (Classe Inválida) |
| **Formato de Data** | Padrão brasileiro aceito pelo componente input (Ex: `DD/MM/AAAA`) | Campo vazio, caracteres alfabéticos ou formato corrompido | **CT01** / **CT02** / **CT03** (Entradas controladas) |

---

## Detalhamento dos Cenários de Teste Mapeados

### Cenário 1: Fluxo Principal de Sucesso (Classe Válida)
* **Entrada de Dados:** Idoso nascido em 1945 ($\ge 65$ anos) e Responsável nascido em 2002 ($\ge 18$ anos).
* **Ação:** Preenchimento via simulação de teclado (`Press Keys`) e clique no botão salvar.
* **Resultado Esperado da Interface:** Captura do elemento `id=mensagem` contendo a string: *"Idoso cadastrado com sucesso"*.

### Cenário 2: Restrição de Idade do Idoso (Classe Inválida)
* **Entrada de Dados:** Idoso nascido em 1980 ($< 65$ anos) e Responsável válido.
* **Ação:** Preenchimento e envio do formulário.
* **Resultado Esperado da Interface:** Intercepção do envio pelo front/back-end e exibição do alerta no elemento `id=mensagem`: *"Idade insuficiente para cadastro de idoso"*.

### Cenário 3: Restrição de Maioridade do Responsável (Classe Inválida)
* **Entrada de Dados:** Idoso válido e Responsável nascido em 2015 ($< 18$ anos).
* **Ação:** Preenchimento e envio do formulário.
* **Resultado Esperado da Interface:** Intercepção de segurança e exibição do alerta no elemento `id=mensagem`: *"Responsável deve ser maior de idade"*.