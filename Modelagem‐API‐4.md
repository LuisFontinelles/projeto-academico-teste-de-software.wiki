# Modelagem de Teste de API — Particionamento de Equivalência (Listagem de Idosos)

Este documento apresenta a modelagem de teste para o endpoint de listagem de idosos cadastrados (`GET /api/idosos`), utilizando a técnica de **Particionamento de Equivalência (PE)**. O objetivo é dividir as entradas/estados da requisição em classes válidas e inválidas para garantir o comportamento correto do sistema.

## Contexto da Técnica
Na listagem de idosos cadastrados, o sistema deve validar se a requisição parte de um contexto autorizado e se é capaz de retornar a estrutura de dados contendo as informações críticas do idoso (responsável, dependências e observações) de forma íntegra.

## Tabela de Particionamento de Equivalência

| Componente da Requisição | Classe Válida | Classe Inválida | Cenário de Teste Escolhido |
| :--- | :--- | :--- | :--- |
| **Contexto de Autenticação / Token** | Usuário autenticado com permissão de acesso à lista. | Usuário não autenticado ou sem token válido. | **Classe Válida:** Garantir o retorno dos dados em cenário padrão de uso. |
| **Retorno do JSON (Payload)** | Array contendo objetos com os dados preenchidos corretamente. | Array vazio ou quebra de contrato dos campos obrigatórios. | **Classe Válida:** Validar a presença e tipo dos dados recebidos. |

## Cenário de Teste Mapeado para Execução
* **Classe Escolhida:** Classe Válida (Cenário de Sucesso).
* **Entrada:** Requisição do tipo `GET` enviada ao endpoint configurado em ambiente local.
* **Resultado Esperado:** Status HTTP `200 OK` acompanhado de um array JSON contendo a lista de idosos com seus respectivos dados de responsável, dependências funcionais/cognitivas e observações.