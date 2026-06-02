# Modelagem de Teste de Interface — Particionamento de Equivalência (Listagem de Medicamentos)

Este documento descreve a especificação da modelagem de testes para a interface gráfica da tela de listagem de medicamentos, aplicando a técnica de **Particionamento de Equivalência (PE)** para validar a renderização dinâmica dos componentes visuais do sistema CareSenior.

## Contexto da Técnica
A tela de listagem de medicamentos consome o endpoint `GET /medicamentos` e precisa lidar com dois estados possíveis do banco de dados na interface do usuário. Através do Particionamento de Equivalência, dividimos esses estados em classes válidas (onde há dados para exibir) e classes vazias/de exceção (onde a interface precisa guiar o usuário), garantindo uma boa experiência de uso.

## Tabela de Particionamento de Equivalência (UI — Listagem)

| Estado do Banco de Dados | Classe de Equivalência | Comportamento Esperado da Interface (UI) | Caso de Teste Associado (Robot) |
| :--- | :--- | :--- | :--- |
| **Com Medicamentos Ativos** | Classe Válida (Lista Populada) | Renderizar os cards contendo Nome, Dosagem e Horário (Ex: "Losartana"). | **CT01** (Exibição da rotina) |
| **Sem Medicamentos Cadastrados** | Classe Válida (Lista Vazia) | Ocultar grid de cards e exibir um elemento de texto amigável (Ex: "Nenhum medicamento cadastrado para este idoso"). | **CT02** (Tela de boas-vindas/vazia) |
| **Falha de Conexão com a API** | Classe Inválida (Erro de Rede/500) | Apresentar uma mensagem de erro ou alerta de indisponibilidade (Ex: "Erro ao carregar dados"). | **CT03** (Tratamento de exceção de rede) |

---

## Detalhamento dos Cenários de Teste Mapeados

### Cenário 1: Renderização de Rotina Ativa (Classe Válida - Populada)
* **Condição do Sistema:** O banco de dados possui medicamentos atrelados ao idoso selecionado.
* **Ação na UI:** O usuário acessa o Painel/Dashboard de Medicamentos.
* **Resultado Esperado da Interface:** Localização do elemento `id=listaMedicamentos` contendo os subcomponentes renderizados com as propriedades de texto corretas (Ex: Texto `"Losartana"` visível em tela).

### Cenário 2: Estado Zero / Primeiro Acesso (Classe Válida - Vazia)
* **Condição do Sistema:** O idoso foi cadastrado recentemente e não possui nenhum remédio na agenda.
* **Ação na UI:** O usuário acessa a tela de listagem.
* **Resultado Esperado da Interface:** O sistema não deve quebrar o layout nem exibir uma tela em branco. Deve exibir o elemento de texto `id=mensagemListaVazia` com a instrução de que a rotina está limpa.

### Cenário 3: Resiliência de Interface (Classe Inválida - Erro de API)
* **Condição do Sistema:** O servidor back-end está offline ou retornou erro `500 Internal Server Error`.
* **Ação na UI:** O usuário tenta carregar a página de medicamentos.
* **Resultado Esperado da Interface:** Exibição de uma mensagem amigável de erro ou indicador de recarga, impedindo que a aplicação trave em um carregamento infinito (`infinite loading`).