# Controle de Risco

Ações de controle baseadas em teste, derivadas da análise FMEA. Cada ação referencia o modo de falha controlado e descreve o teste utilizado para verificar se a falha é detectada ou prevenida.

---

## TF1 — Teste de validação de formato de horário

**Modo de falha controlado:** F1 — Sistema aceitar horário em formato inválido

**Descrição:** Enviar requisição POST /medicamentos com o campo `horario` preenchido com um valor fora do padrão HH:MM (ex: `"99:99"`, `"8h00"`, `"abc"`). O sistema deve rejeitar a requisição com status 400 e mensagem de erro indicando formato inválido.

---

## TF2 — Teste de valor limite para medicamentoId

**Modo de falha controlado:** F2 — Sistema aceitar medicamentoId inexistente ou zero

**Descrição:** Enviar requisição POST /doses com `medicamentoId` igual a `0` (valor limite inferior inválido) e com um ID de medicamento que não existe no sistema (ex: `9999`). O sistema deve rejeitar ambas as requisições com status 400 ou 404, indicando que o medicamento não foi encontrado.

---

## TF3 — Teste de campo obrigatório nome

**Modo de falha controlado:** F3 — Sistema aceitar cadastro de medicamento com nome vazio

**Descrição:** Enviar requisição POST /medicamentos com o campo `nome` ausente ou vazio (`""`). O sistema deve rejeitar a requisição com status 400 e mensagem indicando que o nome é obrigatório.

---

## TF4 — Teste de campo obrigatório dosagem

**Modo de falha controlado:** F4 — Sistema aceitar cadastro de medicamento com dosagem vazia

**Descrição:** Enviar requisição POST /medicamentos com o campo `dosagem` ausente ou vazio (`""`). O sistema deve rejeitar a requisição com status 400 e mensagem indicando que a dosagem é obrigatória.

---

## TF5 — Teste de campo obrigatório administradoPor

**Modo de falha controlado:** F5 — Sistema aceitar registro de dose sem informar administradoPor

**Descrição:** Enviar requisição POST /doses com o campo `administradoPor` ausente ou vazio (`""`). O sistema deve rejeitar a requisição com status 400 e mensagem indicando que o campo é obrigatório.

---

## TF6 — Teste de dose pendente após administração no mesmo dia

**Modo de falha controlado:** F6 — Sistema retornar dose como pendente para medicamento já administrado no dia

**Descrição:** Registrar uma dose para um medicamento via POST /doses e, em seguida, consultar GET /doses/pendentes. O medicamento recém-administrado não deve aparecer na lista de doses pendentes para o mesmo dia. Verificar que a lógica de filtragem considera a data da administração.

---

## TF7 — Teste de formato de data

**Modo de falha controlado:** F7 — Sistema aceitar data de dose em formato inválido

**Descrição:** Enviar requisição POST /doses com o campo `data` em formato inválido (ex: `"28-05-2026"`, `"2026/05/28"`, `"hoje"`). O sistema deve rejeitar a requisição com status 400 e mensagem indicando formato de data inválido.
