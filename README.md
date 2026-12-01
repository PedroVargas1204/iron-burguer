# Iron Burguer — Análise e Projeto de Sistemas

Trabalho da disciplina **Análise e Projeto de Sistemas (APS)** — FATECS, Ciência de Dados e
Machine Learning, UniCEUB. Professor: Eduardo Castro, MSc.

**Equipe:** Gabriel Francisco Pires de Assis · Guilherme Mendes Carlos ·
Pedro Rebello Borges de Barros · Pedro Vargas dos Santos e Silva

O projeto modela o **aplicativo de autoatendimento do food truck Iron Burguer**: é o próprio
cliente quem consulta o cardápio, monta o pedido, paga e acompanha a produção pelo celular.

---

## Entrega atual — versão 8.0

A versão entregue está marcada na release [`v8.0`](https://github.com/PedroVargas1204/iron-burguer/releases/tag/v8.0), que traz os PDFs do DAN,
do DDR e da apresentação como anexos.

| Arquivo ou pasta | Conteúdo |
| --- | --- |
| `DAN_Iron_Burguer_v8.pdf` | Documento de Análise de Negócio |
| `DDR_Iron_Burguer_v8.pdf` | Documento de Definição de Requisitos |
| [`apresentacao/`](apresentacao) | Apresentação do DAN e do DDR e protótipo navegável do aplicativo |
| [`docs/`](docs) | Arquivos editáveis, diagramas, trabalho de Design Patterns e documentos da 1ª entrega |

Conteúdo de `apresentacao/`:

| Arquivo | Conteúdo |
| --- | --- |
| `Apresentacao_DAN_DDR_Iron_Burguer.pdf` | Apresentação do trabalho atualizado (02/12/2026), 24 slides |
| `Apresentacao_DAN_DDR_Iron_Burguer.html` | Fonte da apresentação. No navegador, **setas** passam os slides e **P** alterna entre a lista e o modo apresentação; imprimir em PDF gera o arquivo acima. Usa as imagens de `docs/diagramas/` |
| `Prototipo_Iron_Burguer.html` | Protótipo navegável do aplicativo, alinhado à versão 8.0: perfis Cliente, Produção e Gerente, com as regras (RNG) e mensagens (MSG) do DDR |

Conteúdo de `docs/`:

| Arquivo ou pasta | Conteúdo |
| --- | --- |
| `DAN_Iron_Burguer_v8.docx` e `DDR_Iron_Burguer_v8.docx` | Documentos editáveis |
| [`diagramas/`](docs/diagramas) | Diagramas em PNG: EAS, casos de uso, classes, organograma e os 26 de sequência |
| [`design_patterns/`](docs/design_patterns) | Trabalho de Design Patterns (ver nota abaixo) |
| [`entrega01/`](docs/entrega01) | DAN e DDR da 1ª entrega |

### Documentos

Os dois documentos são o **modelo oficial da disciplina preenchido**: capa, estilos,
cabeçalho, tabelas e sumário automático são os dos arquivos fornecidos pelo professor.

- **DAN v8.0** — 22 páginas. Seções 1.1 a 3.7 na estrutura do modelo, mais **3.8 Regras de
  Negócio**.
- **DDR v8.0** — 72 páginas. Capítulos 1 a 7 na estrutura do modelo, com **1.3 Escopo do
  Sistema**, **1.4 Documentos de Referência**, **2.2 Rastreabilidade Funcionalidade x Caso
  de Uso**, **2.3 Atores do Sistema** e **2.5 Matriz de Rastreabilidade da Solução**; o
  capítulo 8 traz os **26 diagramas de sequência**.

As **26 especificações de caso de uso** seguem o formato do caderno de exercícios da
disciplina: *Nome do UC*, *Funcionalidade (DAN)*, *Problema atendido*, *Descrição*,
*Ator principal*, *Pré-condições*, *Pós-condições*, *Fluxo Principal*, *Fluxos
Alternativos*, *Fluxos de Exceção*, *Regras de Negócio*, *Mensagens* e *Relacionamentos* —
cada ficha fecha a rastreabilidade UC → F → S → P dentro dela mesma.

Números do modelo: 15 problemas, 15 soluções, 26 funcionalidades, 26 casos de uso, 5 atores,
20 classes, 5 enumerações, 36 regras de negócio e 30 mensagens. A numeração é 1:1 entre
funcionalidade e caso de uso — **F*n*** corresponde sempre a **UC*n***.

### Apresentação

| Integrante | Slides |
| --- | --- |
| Gabriel | 1 a 7 — DAN: empresa, processo atual, problemas, solução e valor (itens 1 a 3.2) |
| Guilherme | 8 a 12 — DAN: processo To Be, matriz, regras, EAS e usuários (itens 3.3 a 3.8) |
| Pedro Rebello | 13 a 17 — DDR: escopo, casos de uso, «include»/«extend», priorização e especificação |
| Pedro Vargas | 18 a 24 — DDR: classes, dados e mensagens, sequência, correções e conclusão |

---

## Correções da 1ª entrega

O DAN e o DDR atendem aos apontamentos da correção da 1ª entrega, incorporam as regras definidas
em sala e trazem os produtos pedidos na atualização do projeto.

| Correção do professor | Tratamento |
| --- | --- |
| A solução deve ser um aplicativo que permita ao cliente realizar o pedido | Solução reescrita em torno do autoatendimento; o caixa passou a ser o processo *As Is* |
| Problemas não cobriam toda a situação do enunciado | Reescritos a partir do enunciado: de 9 para 15 |
| Registro de pedido e registro de entrega organizados incorretamente na EAS | EAS reorganizada: Entrada = cadastros, Processamento = registros e atualizações, Saída = informações |
| Falta o ator Cliente; não tem atendente | Cliente é o ator principal; o Atendente deixou de existir |
| Faltam casos de uso | De 12 para 26 casos de uso |
| O *extend* e o *include* estão incorretos | Refeitos: 6 inclusões e 2 extensões, cada uma justificada |
| Faltam classes no diagrama de classes | De 11 para 20 classes e 5 enumerações |

Regras definidas em sala e aplicadas em todo o modelo:

- O cancelamento **não gera reembolso**: o valor pago permanece com a empresa (RNG21).
- Pedidos cancelados aparecem **em linha própria** no relatório de fluxo de caixa (RNG35).
- O aplicativo **não oferece alteração** de pedido: para mudar, cancela-se e registra-se
  um novo (RNG16).

---

## Cronograma

| Data | Objeto |
| --- | --- |
| 01/12/2026 | Entrega do DAN e do DDR atualizados |
| 02/12/2026 | Apresentação do trabalho atualizado |

---

## Outros trabalhos da disciplina

O trabalho de **Design Patterns** (padrões comportamentais Command e State, apresentado em
25/11/2026) é uma atividade separada deste projeto: apenas usa o Iron Burguer como exemplo.
O material fica em [`docs/design_patterns/`](docs/design_patterns), com os diagramas em
[`docs/diagramas/design_patterns/`](docs/diagramas/design_patterns).

---

## Versões anteriores

As versões anteriores ficavam em branches separadas. Em 01/12/2026 essas branches foram
convertidas em **tags e releases**, que preservam os mesmos commits, e o repositório passou a
ter somente a branch `main`.

| Release | Conteúdo | Branch de origem |
| --- | --- | --- |
| [`v8.0`](https://github.com/PedroVargas1204/iron-burguer/releases/tag/v8.0) | Entrega atual do DAN e do DDR, com a apresentação e o protótipo | `main` (e `v8`, já incorporada) |
| [`v7.0`](https://github.com/PedroVargas1204/iron-burguer/releases/tag/v7.0) | DAN e DDR v7.0, com as ferramentas de geração dos documentos | `v7` e `entrega-v7` |
| [`v6.0`](https://github.com/PedroVargas1204/iron-burguer/releases/tag/v6.0) | DAN e DDR v6.0 no modelo da disciplina, com a moldura sd nos diagramas de sequência | `v6` |
| [`v5.0`](https://github.com/PedroVargas1204/iron-burguer/releases/tag/v5.0) | DAN e DDR v5.0, diagramas e o primeiro protótipo | `entrega-v5` |
| [`review1`](https://github.com/PedroVargas1204/iron-burguer/releases/tag/review1) | DAN e DDR revisados pela segunda frente de trabalho do grupo | `review1` |

As branches `design-patterns-diagramas` e `apresentacao-design-patterns` já estavam
incorporadas à `main` e foram removidas sem tag. Os documentos da 1ª entrega ficam em
[`docs/entrega01/`](docs/entrega01).
