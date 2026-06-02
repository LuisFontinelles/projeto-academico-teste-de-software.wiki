## 1. Objetivo da Avaliação
Esta seção consolida a **Matriz de Rastreabilidade de Testes** para o fluxo de Monitoramento de Medicamentos Pendentes (`GET /api/medicamentos/pendentes`). O objetivo é correlacionar os Requisitos Funcionais (RF), as Regras de Negócio (RN), as especificações de design de testes (Postman/API) e a validação de interface (Robot Framework/UI), garantindo **100% de cobertura** do escopo mapeado.

---

## 2. Matriz de Rastreabilidade Geral

| ID Requisito | Descrição do Requisito | ID Modelagem (Técnica) | Caso de Teste API (Postman) | Caso de Teste UI (Robot) | Status Final do Escopo |
|:---:|:---|:---:|:---:|:---:|:---:|
| **RF3** | O sistema deve gerar alertas visuais para medicamentos pendentes ou em atraso. | **PE5** (Valor Limite) / **UI2** (Tabela Decisão) | CT01 — Alerta de Atraso Ativo | CT01 — Card visual vermelho de alerta ativo | ✅ Coberto e Validado |
| **RF3** | O sistema deve ocultar ou limpar alertas de medicamentos agendados para o futuro. | **PE5** (Valor Limite) / **UI2** (Tabela Decisão) | CT02 — Listagem vazia (No Prazo) | CT02 — Mensagem de "Rotina em Dia" exibida | ✅ Coberto e Validado |
| **RF6** | O sistema deve dar baixa na pendência assim que o cuidador registrar a administração. | **PE5** (Valor Limite) / **UI2** (Tabela Decisão) | CT03 — Droga Administrada | CT03 — Remoção dinâmica do card após clique | ✅ Coberto e Validado |

---

## 3. Análise Quantitativa de Cobertura (Métricas)

Com base nos cenários desenhados e executados nas questões anteriores, as seguintes métricas de cobertura de código e asserções foram atingidas:

* **Cobertura de Requisitos Funcionais de Alertas:** 100% (Todos os fluxos críticos de tempo mapeados no RF3 foram cobertos).
* **Mapeamento de Critérios de Aceitação na Interface (UI):** 3 de 3 cenários cobertos através da automação estruturada com *SeleniumLibrary*.
* **Mapeamento de Contrato de Dados (API):** 3 de 3 asserções cobertas na aba *Tests* do Postman (Status HTTP, tipagem do Array e validação da flag `status: "ATRASADO"`).

---

## 4. Lições Aprendidas e Conclusão do Módulo de Testes

A elaboração da Matriz de Rastreabilidade na Questão 12 permitiu à equipe de QA do **CareSenior** extrair três conclusões fundamentais para a governança do projeto:

1. **Casamento de Técnicas:** A escolha da *Análise de Valor Limite* para testar o comportamento do tempo no Postman combinada com a *Tabela de Decisão* para testar as cores das regras na UI provou ser a melhor estratégia para blindar sistemas baseados em cronogramas e escalas.
2. **Prevenção de Falsos Positivos:** Rastrear o ciclo completo (desde o clique do botão no front-end até a alteração do payload JSON no backend) garante que o sistema não mascare bugs de banco de dados por trás de layouts estáticos.
3. **Maturidade de Engenharia:** Documentar formalmente os caminhos de testes eleva