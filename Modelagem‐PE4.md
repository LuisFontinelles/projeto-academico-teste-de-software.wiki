# Modelagem PE2 — Partição de Equivalência: Listagem de Idosos

## Identificação

| Campo | Valor |
| :--- | :--- |
| **ID** | PE2 |
| **Técnica** | Partição de Equivalência |
| **Endpoint** | GET /idosos |
| **Responsável** | João Victor Medeiros |

## Objetivo
Verificar que o sistema processa corretamente a listagem de idosos, retornando os dados estruturados em formato de array quando existem registros, ou respondendo com sucesso e corpo vazio caso não haja nenhum idoso cadastrado.

## Técnica Aplicada
O comportamento do endpoint foi analisado por particionamento de equivalência, dividindo os estados possíveis do banco de dados/retorno em partições válidas de sucesso e de dados populados.

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
| :---: | :--- | :--- | :--- |
| **P1** | Válido (Populada) | Existe pelo menos um idoso cadastrado no banco de dados. | 200 — Retornar array JSON populado com os dados do idoso. |
| **P2** | Válido (Vazia) | Nenhum idoso cadastrado no sistema (Banco de dados limpo). | 200 — Retornar array JSON vazio `[]` sinalizando sucesso. |

## Casos de Teste Derivados

### CT01 — Listagem com dados populados (P1)
* **Condição do Banco:** Idosa "catarina" previamente inserida no sistema.
* **Requisição:** `GET /idosos` (Sem corpo)
* **Resultado esperado:** `200 OK` — Retornando o array com o objeto estruturado:
```json
[
  {
    "id": 1,
    "nome": "catarina",
    "dataNascimento": "1950-10-09",
    "idade": 75,
    "responsavelNome": "joao",
    "responsavelDataNascimento": "2002-10-05",
    "responsavelTelefone": "12312893789",
    "contatoUrgenciaNome": "joao",
    "contatoUrgenciaTelefone": "12312893789",
    "contatoUrgenciaRelacao": null,
    "dependenciaFuncional": false,
    "dependenciaCognitiva": false,
    "observacoes": "acamada",
    "criadoEm": "2026-06-01T22:29:30.491Z"
  }
]