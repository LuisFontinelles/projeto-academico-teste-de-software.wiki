# Regras de Negócio

**Universidade:** Universidade Católica de Brasília (UCB)  
**Curso:** Bacharelado em Engenharia de Software  
**Disciplina:** Teste de Software  
**Professor:** Zoé Magalhães  

As regras de negócio do **CareSenior** orientam o funcionamento do sistema com foco no acompanhamento compartilhado da administração de medicamentos de idosos.

## Premissas

- **RN1:** O sistema será utilizado por familiares e cuidadores responsáveis pela rotina de medicação do idoso.
- **RN2:** Um mesmo idoso poderá ser acompanhado por mais de um responsável.
- **RN3:** As informações registradas deverão ser compartilhadas entre usuários autorizados vinculados ao mesmo idoso.
- **RN4:** A rotina de medicamentos informada no sistema será baseada em orientação externa, não sendo definida pelo próprio software.

## Restrições

- **RN5:** O sistema não pode realizar prescrição médica.
- **RN6:** O sistema não substitui orientação profissional de saúde.
- **RN7:** Apenas usuários autorizados poderão cadastrar, editar ou remover informações sobre medicamentos.
- **RN8:** O registro de administração deve representar apenas doses efetivamente administradas.
- **RN9:** O sistema deve preservar a integridade das informações compartilhadas.