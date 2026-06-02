# Teste de Interface 2 — Modelagem

## Interface
Tela de Painel de Alertas / Dashboard (`/dashboard` ou `/medicamentos/pendentes`)

## Técnica Aplicada: Tabela de Decisão
A tela de monitoramento de pendências renderiza alertas visuais baseada na combinação de três condições lógicas do sistema: se o horário atual ultrapassou o planejado, se a medicação já foi administrada e se o idoso possui dependências registradas. A tabela de decisão cobre o comportamento esperado da interface para cada combinação.

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|:---:|:---:|:---:|:---:|
| **R1 — Horário planejado ultrapassado ($T > 0$)?** | S | N | S | N |
| **R2 — Medicamento já marcado como tomado?** | N | N | S | S |
| **R3 — Paciente possui observação crítica (Ex: Acamado)?** | S | S | N | N |
| **Resultado esperado na Interface (UI)** | Alerta Visual Crítico (Card em Vermelho) | Tela Neutra (Rotina do Dia em Dia) | Registro ocultado das pendências | Registro ocultado das pendências |

---

## Casos de Teste Derivados

### CT01 — Alerta de Atraso Ativo (R1 Satisfeita + R2 Não Satisfeita)
* **Entrada na UI:** Carregamento do painel logado onde um remédio das 18:00 não foi tomado e o relógio marca 18:45.
* **Resultado Esperado na Tela:** Exibição imediata do card de alerta na cor vermelha destacando o tempo de atraso e o status de atenção.

### CT02 — Próximas Doses / Janela Futura
* **Entrada na UI:** Carregamento do painel exibindo o cronograma de remédios que estão agendados para dali a algumas horas.
* **Resultado Esperado na Tela:** Exibição da listagem limpa ou mensagem descritiva informando que toda a rotina está em dia.

### CT03 — Droga Administrada no Prazo (Histórico)
* **Entrada na UI:** Atualização da tela após o cuidador clicar no botão "Marcar como Tomado".
* **Resultado Esperado na Tela:** O item deve sumir imediatamente do painel visual de pendências, atualizando os contadores de alerta para zero.