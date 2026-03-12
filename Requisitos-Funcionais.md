# Requisitos Funcionais

**Universidade:** Universidade Católica de Brasília (UCB)  
**Curso:** Bacharelado em Engenharia de Software  
**Disciplina:** Teste de Software  
**Professor:** Zoé Magalhães  

Os requisitos funcionais abaixo descrevem os comportamentos que o sistema **CareSenior** deve apresentar para atender às regras de negócio e às histórias de usuário levantadas.

## Prioridade Alta

### RF1 – Cadastrar medicamentos
- **Classificação:** Funcional
- **Descrição:** O sistema deve permitir o cadastro de medicamentos associados ao idoso, incluindo nome, dosagem e horário de administração.
- **Referências:** RN1, RN4, RN7, HU4

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Cadastro de medicamento com dados válidos
Dado que um usuário autorizado esteja na tela de cadastro de medicamentos
Quando informar nome, dosagem e horário de administração válidos
Então o sistema deve salvar o medicamento e exibi-lo na lista de medicações do idoso
```

### RF2 – Visualizar lista de medicamentos
- **Classificação:** Funcional
- **Descrição:** O sistema deve exibir os medicamentos cadastrados para o idoso aos usuários autorizados.
- **Referências:** RN2, RN3, HU1

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Exibição da lista de medicamentos cadastrados
Dado que existam medicamentos cadastrados para um idoso
Quando um usuário autorizado acessar a área de medicações
Então o sistema deve exibir a lista de medicamentos vinculados ao idoso
```

### RF3 – Registrar administração de dose
- **Classificação:** Funcional
- **Descrição:** O sistema deve permitir que o cuidador registre a administração de uma dose de medicamento.
- **Referências:** RN1, RN8, HU2

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Registro de dose administrada
Dado que o medicamento esteja cadastrado no sistema
E exista uma dose prevista para administração
Quando o cuidador registrar que a dose foi administrada
Então o sistema deve armazenar o registro da administração e atualizar o status da dose
```

### RF4 – Identificar dose pendente
- **Classificação:** Funcional
- **Descrição:** O sistema deve indicar quando uma dose prevista não tiver sido registrada como administrada após o horário programado.
- **Referências:** RN9, HU3

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Identificação de dose pendente
Dado que exista uma dose programada para determinado horário
Quando o horário previsto for ultrapassado sem registro de administração
Então o sistema deve indicar a dose como pendente
```

### RF5 – Restringir alterações a usuários autorizados
- **Classificação:** Funcional
- **Descrição:** O sistema deve permitir cadastro, edição e remoção de informações de medicamentos apenas a usuários autorizados.
- **Referências:** RN7, HU4, HU5

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Bloqueio de alteração por usuário não autorizado
Dado que um usuário sem permissão tente alterar um medicamento
Quando solicitar a edição ou remoção da informação
Então o sistema deve impedir a ação e informar que o usuário não possui autorização
```

## Prioridade Média

### RF6 – Editar informações de medicamentos
- **Classificação:** Funcional
- **Descrição:** O sistema deve permitir que usuários autorizados atualizem informações de medicamentos já cadastrados.
- **Referências:** RN7, HU5

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Atualização de medicamento por usuário autorizado
Dado que exista um medicamento cadastrado
E o usuário possua autorização para alteração
Quando atualizar os dados do medicamento com informações válidas
Então o sistema deve salvar as alterações e exibir os novos dados
```

### RF7 – Visualizar histórico de administrações
- **Classificação:** Funcional
- **Descrição:** O sistema deve permitir a visualização do histórico de administrações de medicamentos do idoso.
- **Referências:** RN3, HU6

**Critério de aceitação (Gherkin):**

```gherkin
Cenário: Consulta ao histórico de administrações
Dado que existam registros de doses administradas
Quando um usuário autorizado acessar o histórico do idoso
Então o sistema deve exibir os registros realizados anteriormente
```