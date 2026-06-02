# Modelagem BVA 3 — Análise de Valor Limite: Doses Pendentes

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | PE5 |
| **Técnica** | Análise de Valor Limite (AVL) / Tabela de Decisão |
| **Endpoint** | GET /api/medicamentos/pendentes |
| **Responsável** | Moziel / João Victor |

## Objetivo
Verificar se o mecanismo de varredura do sistema identifica corretamente medicamentos com horários de administração atrasados (limiar de tempo ultrapassado), gerando alertas ativos, enquanto mantém ocultos os remédios cuja janela de consumo ainda não venceu.

## Técnica Aplicada
Utilizou-se a Análise de Valor Limite sobre o tempo de tolerância ($T$) e o status de cumprimento da escala. Se o horário atual ultrapassar o planejado ($T > 0$ minutos) e o status for "Não Tomado", o registro deve entrar na partição de pendências.

## Limiares e Partições de Tempo

* **Margem de Tolerância Exata ($T = 0$):** Momento exato programado para o consumo.
* **Janela Futura ($T < 0$):** Medicamentos agendados para horários posteriores (Rotina em dia).
* **Janela de Atraso ($T > 0$):** Medicamentos cujo horário planejado já passou e necessitam de atenção imediata.

---

## Partições Analisadas

| Índice | Partição | Descrição (Condição do Medicamento) | Resultado Esperado |
| :---: | :--- | :--- | :--- |
| **P1** | Válido (Pendente) | Horário atual é maior que o planejado ($T > 0$) E status é "Não Tomado". | 200 — Retornar objeto no array com a flag `status: "ATRASADO"`. |
| **P2** | Válido (No Prazo) | Horário atual é menor ou igual ao planejado ($T \le 0$) OU status é "Tomado". | 200 — Omitir medicamento do retorno (Array limpo ou sem pendências). |

---

## Casos de Teste Derivados

### CT01 — Medicamento com atraso confirmado (P1)
* **Contexto:** Agora são 18:45. O medicamento "Hipertil" estava agendado para as 18:00 e não foi tomado ($T = +45$ min).
* **Requisição:** `GET /api/medicamentos/pendentes`
* **Resultado esperado:** `200 OK` — Retornando o alerta ativo:
```json
[
  {
    "id": 12,
    "nomeMedicamento": "Hipertil",
    "dosagem": "1 cápsula",
    "horarioPlanejado": "18:00",
    "status": "ATRASADO",
    "tempoAtrasoMinutos": 45
  }
]