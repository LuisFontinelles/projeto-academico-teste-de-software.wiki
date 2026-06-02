# Documentação de Interface (UI) — Tela de Listagem de Medicamentos

Esta página documenta a estrutura de componentes visuais, seletores (IDs) e comportamentos esperados da tela de listagem de medicamentos da aplicação **CareSenior**. Esta documentação serve de base para o mapeamento dos elementos na suíte de testes automatizados de UI.

## Informações Gerais da Tela
* **URL de Acesso:** `http://localhost:3000/medicamentos`
* **Dependência de Back-end:** Consome o endpoint `GET /api/medicamentos` para renderização dinâmica dos dados.

---

## Mapeamento de Elementos da Interface (Locators)

Os seguintes IDs e seletores HTML são obrigatórios e devem ser mantidos idênticos no front-end para garantir a estabilidade dos testes automatizados:

| Nome do Elemento (Robot) | Seletor Estrutural (HTML) | Descrição do Componente |
| :--- | :--- | :--- |
| `${CONTAINER_LISTA}` | `id=listaMedicamentos` | Bloco/Grid principal que encapsula todos os medicamentos. |
| `${CARD_MEDICAMENTO}` | `xpath=//div[@class='medicamento-card']` | O card individual de cada remédio na tela. |
| `${TEXTO_VAZIO}` | `id=mensagemListaVazia` | Mensagem exibida caso o idoso não tenha remédios na agenda. |
| `${ALERTA_ERRO}` | `id=mensagemErroRede` | Alerta visual exibido caso a API esteja offline. |

---

## Comportamentos e Contratos Visuais Esperados

### 1. Cenário com Dados (Sucesso)
Quando a API retorna a lista de medicamentos com sucesso, a interface deve renderizar os componentes dinamicamente dentro do container principal.

* **Exemplo de Dados Esperados na Tela:**
  * Nome do medicamento: `"Losartana"`
  * Dosagem: `"50mg"`
  * Horário programado: `"08:00"`

### 2. Cenário sem Dados (Estado Zero)
Se a API retornar um array vazio (`[]`), a interface gráfica **não deve apresentar uma tela em branco**. O componente `${CONTAINER_LISTA}` fica oculto, e o elemento `${TEXTO_VAZIO}` deve se tornar visível contendo a string:
> *"Nenhum medicamento cadastrado para este idoso."*

### 3. Cenário de Falha de Rede (Resiliência)
Caso o servidor caia ou retorne um erro HTTP 500, a interface deve interceptar a falha e renderizar amigavelmente o elemento `${ALERTA_ERRO}` com o texto:
> *"Erro ao carregar dados. Tente novamente mais tarde."*