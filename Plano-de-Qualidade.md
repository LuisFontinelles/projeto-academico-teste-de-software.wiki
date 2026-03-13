# Plano de Qualidade

**Universidade:** Universidade Católica de Brasília (UCB)  
**Curso:** Bacharelado em Engenharia de Software  
**Disciplina:** Teste de Software  
**Professor:** Zoé Magalhães  

O presente plano de qualidade do projeto **CareSenior** tem como objetivo definir quais atributos de qualidade são mais relevantes para a solução proposta, quais metas devem ser atingidas e como essas metas serão avaliadas ao longo do desenvolvimento. Como base, utiliza-se o modelo de qualidade da **ISO 25010**, considerando os atributos mais adequados ao escopo do sistema.

O **CareSenior** é um sistema voltado ao acompanhamento compartilhado da administração de medicamentos de idosos, permitindo que familiares e cuidadores visualizem medicamentos cadastrados, registrem doses administradas, identifiquem pendências e consultem históricos. Por se tratar de um sistema relacionado à rotina de cuidado, a qualidade do software é essencial para garantir funcionamento correto, estabilidade e facilidade de uso.

## 1. Atributos de qualidade relevantes

Os atributos de qualidade considerados mais relevantes para o projeto são:

- **Adequação funcional**
- **Confiabilidade**
- **Desempenho**
- **Compatibilidade**

Esses atributos foram escolhidos porque estão diretamente relacionados à proposta do CareSenior e às necessidades identificadas nas histórias de usuário e requisitos funcionais do projeto.

### 1.1 Adequação funcional
A adequação funcional é relevante porque o sistema precisa executar corretamente suas principais funções, como cadastrar medicamentos, registrar doses, indicar pendências e exibir histórico de administrações.

### 1.2 Confiabilidade
A confiabilidade é relevante porque falhas no registro, consulta ou atualização de informações podem comprometer o acompanhamento da medicação do idoso.

### 1.3 Desempenho
O desempenho é relevante porque o sistema deve responder de forma rápida nas operações principais, permitindo uso fluido por familiares e cuidadores.

### 1.4 Compatibilidade
A compatibilidade é relevante porque o sistema deverá funcionar corretamente em ambientes comuns de acesso, especialmente navegadores modernos em computadores e dispositivos móveis.

---

## 2. Índice pretendido e metas de qualidade

Para cada atributo, foi definido um índice pretendido ou critério mensurável que servirá como meta de qualidade para o projeto.

### 2.1 Adequação funcional
**Meta:** atender integralmente os requisitos funcionais de prioridade alta e, no mínimo, 80% dos requisitos funcionais de prioridade média definidos na wiki do projeto.

**Índice pretendido:**  
- 100% dos requisitos funcionais de prioridade alta implementados e validados.  
- Pelo menos 80% dos requisitos funcionais de prioridade média implementados e validados.

### 2.2 Confiabilidade
**Meta:** manter baixa ocorrência de falhas nas principais operações do sistema, especialmente cadastro de medicamento, registro de dose e consulta de pendências.

**Índice pretendido:**  
- Taxa de falha inferior a 5% nas execuções dos fluxos principais.  
- 100% das falhas críticas identificadas devem possuir tratamento definido ou registro formal para correção.

### 2.3 Desempenho
**Meta:** garantir tempo de resposta adequado nas operações principais do sistema.

**Índice pretendido:**  
- Tempo médio de resposta de até 2 segundos nas operações principais em ambiente de teste da disciplina.  
- Carregamento das telas principais em tempo aceitável para uso comum.

### 2.4 Compatibilidade
**Meta:** garantir funcionamento correto do sistema nos ambientes mínimos definidos pelo grupo.

**Índice pretendido:**  
- Funcionamento adequado nas versões atuais de **Google Chrome** e **Microsoft Edge**.  
- Layout utilizável em resolução desktop e em tela móvel simulada no navegador.

---

## 3. Métricas utilizadas

As métricas abaixo serão utilizadas para medir cada atributo de qualidade selecionado.

### 3.1 Métricas de adequação funcional
A adequação funcional será medida por meio da relação entre os requisitos validados e os requisitos planejados.

**Métrica 1:**  
`número de requisitos funcionais validados / número total de requisitos funcionais planejados`

**Métrica 2:**  
`número de requisitos de alta prioridade validados / número total de requisitos de alta prioridade`

### 3.2 Métricas de confiabilidade
A confiabilidade será medida com base na ocorrência de falhas durante a execução dos fluxos principais.

**Métrica 1:**  
`número de falhas identificadas / número total de execuções`

**Métrica 2:**  
`número de falhas tratadas / número total de falhas`

**Métrica 3:**  
`número de recuperações bem-sucedidas / número de falhas críticas`

### 3.3 Métricas de desempenho
O desempenho será medido principalmente pelo tempo de resposta e observação das operações principais.

**Métrica 1:**  
`tempo médio de resposta por operação`

**Métrica 2:**  
`tempo máximo observado nas operações principais`

**Métrica 3:**  
análise estimada da complexidade de operações importantes, quando aplicável, com base em noções de **Big O**

### 3.4 Métricas de compatibilidade
A compatibilidade será medida com base na quantidade de ambientes testados com sucesso.

**Métrica 1:**  
`número de ambientes compatíveis / número total de ambientes testados`

**Métrica 2:**  
`número de funcionalidades executadas corretamente em cada ambiente / número total de funcionalidades testadas`

---

## 4. Metodologia para validação do índice obtido

A validação dos índices de qualidade será realizada com base na execução de testes sobre os principais fluxos do sistema e no acompanhamento dos resultados obtidos para cada atributo.

### 4.1 Validação da adequação funcional
A adequação funcional será validada comparando os requisitos funcionais definidos na wiki com o comportamento efetivamente implementado no sistema.

Serão utilizados:
- requisitos funcionais já definidos;
- critérios de aceitação em Gherkin;
- execução de casos de teste baseados nos requisitos.

### 4.2 Validação da confiabilidade
A confiabilidade será validada por meio da repetição dos fluxos principais do sistema, observando se ocorrem falhas durante cadastro, consulta, edição e registro de doses.

As falhas encontradas deverão ser:
- registradas;
- classificadas quanto à criticidade;
- verificadas quanto à existência de tratamento ou recuperação.

### 4.3 Validação do desempenho
O desempenho será validado observando o tempo de resposta das operações principais em ambiente de teste, buscando verificar se o comportamento permanece aceitável durante o uso comum.

Serão priorizadas operações como:
- cadastrar medicamento;
- listar medicamentos;
- registrar dose administrada;
- consultar histórico.

### 4.4 Validação da compatibilidade
A compatibilidade será validada com a execução das funcionalidades principais nos navegadores e contextos de uso definidos no projeto.

Será observado:
- funcionamento correto dos fluxos principais;
- consistência visual;
- ausência de falhas de uso decorrentes do ambiente.

---

## 5. Ferramentas e procedimentos de medição

A medição dos atributos de qualidade será feita com ferramentas e procedimentos compatíveis com o escopo da disciplina.

### 5.1 Procedimentos previstos
- execução manual de casos de teste;
- utilização dos critérios de aceitação em Gherkin como base de verificação;
- registro de falhas encontradas durante os testes;
- comparação entre requisitos planejados e requisitos implementados;
- validação das funcionalidades prioritárias em diferentes ambientes de execução.

### 5.2 Ferramentas previstas
- navegador **Google Chrome**
- navegador **Microsoft Edge**
- ferramentas de desenvolvedor do navegador (**DevTools**) para observação de tempo de resposta e comportamento da interface
- planilha, documento ou relatório para registro de resultados, falhas e evidências dos testes

---

## 6. Métodos recomendáveis em contexto profissional

Além dos métodos viáveis no projeto da disciplina, existem práticas de medição e validação que seriam recomendadas em um contexto profissional, mas que não serão plenamente executadas no escopo acadêmico.

### 6.1 Testes automatizados
Em um cenário profissional, seria recomendável implementar:
- testes unitários;
- testes de integração;
- testes end-to-end;
- execução automatizada em pipeline de integração contínua.

No contexto real, esses testes permitiriam validar automaticamente regressões e garantir maior estabilidade a cada nova entrega.

### 6.2 Testes de carga e desempenho avançado
Em um projeto profissional, seria recomendável executar testes de carga, estresse e volume, simulando múltiplos acessos e maior quantidade de registros.

No contexto real, isso permitiria avaliar:
- tempo de resposta sob carga;
- consumo de recursos;
- comportamento do sistema em picos de uso.

### 6.3 Monitoramento de disponibilidade em produção
Em ambiente profissional, seria recomendado utilizar monitoramento contínuo com logs, alertas, métricas e dashboards para acompanhar a disponibilidade do sistema.

No contexto real, isso ajudaria a identificar indisponibilidades, falhas recorrentes e degradação de serviço.

### 6.4 Avaliação com usuários reais
Também seria recomendável realizar testes com usuários reais, especialmente familiares, cuidadores e, quando adequado, pessoas idosas.

No contexto real, isso permitiria avaliar com maior profundidade:
- usabilidade;
- clareza das informações;
- facilidade de navegação;
- aderência ao contexto de uso.

### 6.5 Testes ampliados de compatibilidade
Em um cenário profissional, o sistema deveria ser validado em uma variedade maior de:
- navegadores;
- sistemas operacionais;
- dispositivos móveis;
- tamanhos de tela.

No escopo da disciplina, essa validação será limitada aos ambientes mais acessíveis ao grupo.

---

## 7. Considerações finais

O plano de qualidade do **CareSenior** define os principais atributos de qualidade relevantes ao projeto e estabelece metas, métricas e procedimentos de validação compatíveis com o escopo acadêmico da disciplina. A adoção desse plano contribui para que o desenvolvimento da solução não se concentre apenas na implementação de funcionalidades, mas também na verificação da qualidade do sistema em relação ao seu objetivo principal.

Mesmo com limitações típicas de um projeto de disciplina, o grupo buscará aplicar métodos de avaliação coerentes com o contexto proposto, mantendo como prioridade a entrega de uma solução simples, funcional e confiável para o acompanhamento compartilhado da administração de medicamentos de idosos.

## Referências

- ISO/IEC 25010 — Systems and software Quality Requirements and Evaluation (SQuaRE): System and software quality models.  
- CECCON, Roger Flores et al. **Envelhecimento e dependência no Brasil: características sociodemográficas e assistenciais de idosos e cuidadores**. *Ciência & Saúde Coletiva*, Rio de Janeiro, v. 26, n. 1, p. 17–26, 2021. DOI: https://doi.org/10.1590/1413-81232020261.30352020