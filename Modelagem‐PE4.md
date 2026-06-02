# Modelagem P4 — Partição de Equivalência: Listagem de Medicamentos

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | PE3 |
| **Técnica** | Partição de Equivalência |
| **Endpoint** | GET /medicamentos |
| **Responsável** | Moziel |

## Objetivo
Verificar que o sistema processa corretamente a consulta e a listagem da rotina de medicamentos, retornando o array de objetos JSON populado quando existem remédios agendados, ou respondendo com sucesso e corpo vazio caso nenhuma medicação tenha sido inserida.

## Técnica Aplicada
O comportamento do endpoint foi analisado por particionamento de equivalência, dividindo os estados possíveis do banco de dados/retorno em partições válidas de sucesso de consulta.

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
| :---: | :--- | :--- | :--- |
| **P1** | Válido (Populada) | Existe pelo menos um medicamento cadastrado na rotina do idoso. | 200 — Retornar array JSON populado com os dados dos medicamentos. |
| **P2** | Válido (Vazia) | Nenhum medicamento associado ao idoso (Agenda/Rotina limpa). | 200 — Retornar array JSON vazio `[]` sinalizando sucesso. |

## Casos de Teste Derivados

### CT01 — Listagem com dados populados (P1)
* **Condição do Banco:** Medicamento "Losartana" previamente inserido para o idoso consultado.
* **Requisição:** `GET /medicamentos`
* **Resultado esperado:** `200 OK` — Retornando o array com o objeto estruturado:
```json
[
  {
    "id": 1,
    "nome": "Losartana",
    "dosagem": "50mg",
    "horario": "08:00",
    "criadoEm": "2026-05-28T17:00:00.000Z"
  }
]