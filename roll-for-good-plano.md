# ROLL FOR GOOD — Plano de estruturação

> Documento de trabalho. Marca de mortalhas premium onde cada pack transporta um valor fixo para uma
> causa, com registo público de cada transferência.
>
> **Todos os valores monetários abaixo são hipóteses de trabalho**, para servirem de esqueleto ao teu
> modelo financeiro. Só ficam reais depois das cotações dos fabricantes e do parecer do contabilista.

---

## 1. O que estamos a construir

Uma marca de **acessórios para fumar** (mortalhas, filtros, tabuleiros) vendida a maiores de 18 anos,
cuja proposta não é o papel — é a **prova**. Cada pack tem um código único; quem o escaneia vê o valor
que aquele pack gerou, a instituição destinatária, a data da transferência e o comprovativo.

A diferença face às "marcas com propósito" que já existem é operacional, não estética:

| Prática comum | O que fazemos |
|---|---|
| "5% das vendas apoiam o ambiente" | **€0,25 por pack vendido**, valor fixo e auditável |
| Base de cálculo não definida | Indexado a unidades, não a lucro nem a receita |
| Instituição genérica | Nome da instituição, com contrato assinado, em cada drop |
| Relatório anual vago | Registo público por transferência: data, valor, destino, comprovativo |
| Só se comunica quando corre bem | Publica-se o número mesmo nos meses maus |

Arquitetura de produto:

- **Core** — linha permanente (natural e unbleached, king size slim + 1¼). Paga a operação.
- **Cause Drops** — edições limitadas com meta pública. Quando o drop atinge a meta, fecha, publica-se
  o resultado e abre o seguinte. Cria escassez e dá ritmo editorial à marca.

Primeiros três drops: **Pride** (direitos LGBTQIA+), **Earth** (reflorestação), **Future** (infância e
educação). Na fila: **Hope** (pobreza) e **Care** (proteção animal).

---

## 2. Ordem de execução (o que fazer primeiro)

A tentação é começar pelo design da embalagem. É o erro caro. Ordem correta:

```
1. Confirmar enquadramento legal (o que se pode vender, onde e como comunicar)
2. Reservar nome: domínio + redes + pesquisa de marca no INPI/EUIPO
3. Fechar 1 instituição parceira real (com contrato) — sem isto não há drop
4. Pedir amostras a 5–8 fabricantes europeus (fase mais lenta: 3–6 semanas)
5. Testar amostras às cegas e escolher fornecedor
6. Fechar unit economics com cotação real
7. Registar marca (nacional ou UE)
8. Constituir empresa + contabilista
9. MVP de loja + sistema de códigos/QR
10. Primeira produção (drop único, tiragem pequena)
11. Lançar, medir, publicar o primeiro relatório de transparência
```

Os passos 1–3 custam quase só tempo. Nenhum euro deve ir para produção antes de estarem fechados.

---

## 3. Enquadramento legal — o que confirmar antes de tudo

Não sou advogado e isto não é aconselhamento jurídico. É a lista de perguntas a levar a um.

### 3.1 A pergunta que decide o modelo de negócio

Em Portugal, a Lei n.º 37/2007 (alterada pela Lei n.º 109/2015, que transpõe a Diretiva 2014/40/UE)
proíbe a **venda a menores de 18 anos** e a **venda à distância, incluindo internet**, de produtos do
tabaco, produtos à base de plantas para fumar, cigarros eletrónicos e recargas.

**Mortalhas não são produto do tabaco nem produto à base de plantas para fumar** — são acessório. Mas a
viabilidade de um modelo direct-to-consumer online em Portugal depende inteiramente de como a ASAE
interpreta este ponto no caso concreto. **Confirma isto com advogado antes de construir a loja**, porque
a resposta muda a estratégia:

- Se a venda online de acessórios é livre → modelo DTC + retalho, como planeado.
- Se houver risco → o online passa a montra e comunidade, e a venda faz-se por retalho físico
  (tabacarias, smoke shops, lojas de conveniência) e/ou por mercados da UE onde a regra seja clara.

### 3.2 Restantes pontos a validar

- **Comunicação.** Não posicionar a marca em torno de canábis recreativa nem de consumo. A linguagem
  segura é *rolling papers / smoking accessories*, com nota de 18+ e sem imagens de consumo. As regras de
  publicidade a tabaco são apertadas e a fronteira "acessório vs. promoção indireta" é ténue.
- **Rotulagem.** Composição do papel, origem, gramagem, certificações (FSC), marcação CE quando aplicável
  aos acessórios, língua da embalagem por mercado.
- **Mecenato / donativos.** O regime de mecenato tem requisitos quanto à entidade beneficiária e à
  finalidade. Estrutura cada parceria com o contabilista para saber se o donativo é dedutível — não
  anuncies "donativo dedutível" antes de o confirmares.
- **Comunicação de doação.** Prometer publicamente "€0,25 por pack" é uma **prática comercial vinculativa**.
  Se não cumprires, é publicidade enganosa. Por isso: valor conservador, dentro da margem, sempre pago.
- **Sorteios e passatempos.** Ficam sujeitos a regulamento próprio; nunca desenhar um sorteio cuja única
  via de participação seja comprar. Validar antes de qualquer campanha.
- **RGPD.** A plataforma guarda conta, email, histórico de scans e compras. Precisa de política de
  privacidade, base legal, retenção definida e consentimento para marketing.
- **Fiscalidade.** IVA por mercado, e verificar se algum mercado de destino tributa papel de fumar como
  produto sujeito a imposto especial (varia entre Estados-Membros — a Alemanha, por exemplo, tem regras
  próprias para certos produtos relacionados).

---

## 4. Fornecedores — onde procurar e como escolher

### 4.1 Como o mercado está organizado

Há três tipos de interlocutor. Confundi-los é a origem de metade dos problemas de preço:

1. **Fábrica de papel** (ex.: produtores austríacos/alemães do setor) — fazem a bobina de papel fino.
   MOQ industrial, preço por tonelada. Só relevante em escala.
2. **Converter / fabricante de mortalhas white-label** — compram bobina, cortam, dobram, colam a goma
   arábica, imprimem e embalam. **É aqui que compras.** MOQ típico por design: 1.000 a 10.000 booklets.
3. **Trader / agente** — revende produção de terceiros. Útil para MOQ baixo e primeira amostra, pior
   preço, menos controlo sobre ficha técnica.

Para o primeiro drop queres o tipo 2, ou o tipo 3 se o MOQ do tipo 2 for alto demais.

### 4.2 Pistas para contactar (verificar cada uma diretamente)

Fornecedores europeus e plataformas de white-label que aparecem na pesquisa pública. **Trata isto como
lista de partida, não como recomendação** — as condições comerciais reais só se conhecem por cotação:

| Pista | Onde | Notas |
|---|---|---|
| [customrollingpapers.eu](https://customrollingpapers.eu/) | UE | White-label, apresenta-se para produções pequenas a médias |
| [customrollingpapersolutions.com](https://customrollingpapersolutions.com/) | UE | Anuncia certificações FSC e ISO |
| [Custom Cones USA](https://customconesusa.com/custom-rolling-papers/) | US, produção declarada na Europa | Impressão a cores, acabamentos (foil, relevo) |
| [MunchMakers](https://www.munchmakers.com/product-category/custom-rolling-papers) | US | MOQ na ordem dos 1.000 booklets por design |
| [Roll Your Own Papers](https://www.rollyourownpapers.com/collections/custom-rolling-papers) | — | Anuncia MOQ baixo, útil só para protótipos |
| [LUXE Private Label](https://luxepapers.com/products/luxe-private-label-fully-printed-rolling-paper) | — | MOQ elevado (ordem das 10.000) |
| [The Rolling Paper Company](https://www.therollingpapercompany.com/) | — | Fabricante de papéis e cones personalizados |

Onde mais procurar, por ordem de utilidade:

- **Feiras.** É o canal com melhor retorno por hora investida. Interzum/PLMA para private label, feiras do
  setor de tabaco e acessórios (Inter-tabac, em Dortmund, é a maior da Europa). Fecha-se em dois dias o
  que por email demora três meses.
- **Fabricantes existentes das marcas que admiras.** Vira o pacote ao contrário: o fabricante costuma
  estar identificado no rótulo ou no registo de importador.
- **Diretórios industriais europeus** (Europages, Kompass) filtrando por *cigarette paper / rolling papers*.
- **Alibaba** apenas para benchmark de preço. Não comeces por aqui: para a UE, produção europeia dá-te
  documentação de materiais mais fácil, prazos mais curtos, menos risco alfandegário e a hipótese de
  visitar a fábrica.

### 4.3 O email de primeiro contacto

Manda o mesmo texto a 8 fornecedores no mesmo dia. Quem responde em 48h com ficha técnica anexa é
normalmente com quem vais querer trabalhar.

```
Subject: Custom rolling papers — white label quote request (EU brand launch)

Hello,

We are launching a rolling paper brand in Portugal, selling in the EU market.
Could you send a quotation for the following?

Product:      King size slim booklets, 32 leaves + filter tips
Paper:        (a) natural unbleached  (b) white, arabic gum
Grammage:     please advise available options (13–16 gsm)
Printing:     full colour outer cover, 1 colour inner
Extras:       unique alphanumeric code printed per booklet (variable data) — is this possible?
Volumes:      please quote for 1.000 / 5.000 / 25.000 booklets, per design

Please include:
- MOQ per design and per production run
- unit price at each volume, EXW and DAP Lisbon
- lead time from artwork approval
- certifications available (FSC, ISO, food-contact / safety documentation)
- sample pack cost and delivery time
- artwork specification (dieline, colour profile, bleed)

Thank you,
[nome] — [marca]
```

O ponto crítico está escondido no meio: **código variável por unidade**. Sem impressão de dados
variáveis, o QR único por pack fica caro ou impossível — ver secção 6.

### 4.4 Grelha de avaliação das amostras

Testa às cegas, sem saber qual é qual. Numera os envelopes e pontua de 1 a 5:

| Critério | Porque importa |
|---|---|
| Espessura e opacidade | Papel fino é o principal argumento de qualidade percebida |
| Comportamento de queima | Uniformidade e velocidade — o defeito que mais gera devolução |
| Cola (goma arábica) | Tem de colar à primeira e não descolar com humidade |
| Facilidade de destaque | O papel sai limpo do booklet ou rasga? |
| Sabor / odor residual | Papel com sabor a tinta mata a marca |
| Qualidade de impressão | Registo de cor, nitidez do logo a tamanho pequeno |
| Rigidez da capa | Sobrevive ao bolso? |
| Consistência entre unidades | Compara 5 booklets do mesmo lote |

Documenta tudo. Esta grelha é também o teu argumento de venda para retalhistas.

### 4.5 Perguntas que separam um bom fornecedor de um mau

- Qual a origem do papel-base e há ficha técnica com composição?
- A goma é 100% arábica, de origem vegetal, e há declaração de conformidade?
- Qual o desvio de tolerância aceite por lote e qual a política se um lote sair fora de especificação?
- Trabalham com dados variáveis (numeração única) e a que custo por unidade?
- Qual o prazo real desde a aprovação da arte, e qual foi o último atraso que tiveram?
- Incoterms — EXW, FCA ou DAP? Quem trata do transporte e do desalfandegamento?
- Condições de pagamento (adiantamento típico: 30–50%) e o que acontece em caso de defeito?

---

## 5. Unit economics (esqueleto — números a substituir por cotação real)

Exemplo para um pack a **€4,99** PVP, mercado português, IVA 23%:

| Linha | Valor hipotético | Nota |
|---|---|---|
| PVP com IVA | €4,99 | |
| IVA (23%) | −€0,93 | |
| **Receita líquida** | **€4,06** | base de todos os cálculos |
| Custo do produto (fábrica) | −€1,00 a €1,60 | cai muito com volume |
| Embalagem/acabamento extra | −€0,15 | |
| Logística e fulfilment | −€0,60 | mais alto no DTC unitário |
| Taxa de pagamento (~2,5%) | −€0,13 | |
| **Doação à causa** | **−€0,25** | fixo, não negociável |
| **Margem bruta restante** | **≈ €1,3 a €1,9** | paga marketing, plataforma, estrutura |

Três leituras importantes:

1. **A doação tem de caber na margem desde o primeiro cálculo.** Se só couber quando as vendas correm
   bem, o compromisso é falso e mais cedo ou mais tarde vais ter de o quebrar em público.
2. **Vender um pack a €4,99 online, à unidade, dá prejuízo** depois do custo de aquisição de cliente.
   O DTC só funciona por multipack (3, 5, 10 packs) ou por subscrição. A unidade avulsa é para retalho.
3. **Escala do compromisso:** 10.000 packs = €2.500 doados · 100.000 = €25.000 · 1.000.000 = €250.000.

Ponto de equilíbrio aproximado por drop (com €1,50 de margem líquida por pack): cerca de **3.500 packs**
para cobrir uma produção inicial de €5.000 mais custos de arranque. É a partir daí que se decide a
segunda produção.

---

## 6. O sistema de códigos e QR — a peça técnica que decide tudo

O conceito inteiro assenta em cada pack ter identidade. Há três formas de o fazer, por ordem de custo:

| Abordagem | Custo | O que perdes |
|---|---|---|
| **QR igual em toda a produção**, código de lote impresso | quase zero | Não distingues packs, só lotes |
| **Autocolante numerado** aplicado no armazém | baixo, mas trabalho manual | Escala mal acima de alguns milhares |
| **Dados variáveis impressos** na embalagem pela fábrica | custo por unidade + setup | Nada — é a solução certa |

Recomendação para o primeiro drop: **QR por lote**, com o código do lote impresso. O recibo de impacto
mostra "LOTE EA-2609 · 5.000 unidades" e o valor gerado pelo lote. É honesto, é barato, e testa a
mecânica sem depender de dados variáveis. Passas a código único por pack quando o volume o justificar.

Arquitetura mínima:

```
Fábrica ──► lote (id, drop, quantidade, data)
                │
Loja ──────────►│ venda ──► unidades vendidas por drop
                │
                ▼
        fundo_causa = unidades × €0,25
                │
                ▼
        transferência (data, valor, instituição, comprovativo) ──► registo público
                │
Cliente ──scan──► recibo de impacto + Impact Points
```

Base de dados: cinco tabelas chegam — `lotes`, `drops`, `vendas`, `transferencias`, `contas`. Não
precisa de blockchain, nem de app nativa, nem de nada disso no primeiro ano.

---

## 7. Plataforma — MVP e o que deixar para depois

**Não construas a plataforma primeiro.** Prova que as pessoas compram, depois investe.

**Fase 1 (lançamento):** Shopify ou WooCommerce + página `/impacto` estática atualizada à mão a cada
trimestre + página de scan que lê o código do lote. Área de cliente é a nativa da loja. Isto faz-se em
semanas e custa pouco.

**Fase 2 (após ~2.000 clientes):** conta com Impact Points, histórico de scans, escolha de causa,
resgates automáticos, registo de transferências alimentado por base de dados em vez de à mão.

**Fase 3 (se houver tração real):** código único por pack, app, comunidade, colaborações de artistas com
página própria por edição.

O `roll-for-good.html` neste repositório é o protótipo navegável da Fase 1: hero, coleções, scanner
funcional com dados de demonstração, registo público e programa de pontos. Serve para mostrar a
instituições parceiras e a fornecedores o que a marca vai ser.

---

## 8. Impact Points — desenhar sem criar um problema

Regra que resolve quase tudo: **premiar participação, não consumo.** A maior parte das formas de ganhar
pontos não deve passar por comprar.

| Ação | Pontos |
|---|---|
| Escanear o QR de um pack | 50 |
| Completar perfil e escolher causa | 100 |
| Devolver embalagens para reciclagem | 120 |
| Participar em ação de voluntariado do parceiro | 400 |
| Trazer um amigo que ativa conta | 150 |
| Completar desafio mensal da comunidade | 200 |

Escada de resgate: 500 → desconto · 1.000 → pack especial · 2.500 → edição de artista · 5.000 → kit
exclusivo + nome no relatório anual.

Isto tem uma vantagem lateral: é a defesa da marca se alguém acusar o programa de incentivar consumo.

---

## 9. Como chegar ao mercado

- **Retalho físico primeiro.** Tabacarias, smoke shops e lojas de conveniência movem o volume real deste
  produto. Leva a grelha de avaliação de amostras e um display de balcão. Margem típica de retalho a
  negociar; prepara-te para dar 40–50%.
- **Distribuidores.** Um distribuidor de acessórios abre 200 pontos de venda que tu não abririas sozinho.
  Custa margem, poupa anos.
- **DTC online**, sujeito à confirmação legal da secção 3.1 — em multipacks e subscrição, nunca à unidade.
- **Festivais e eventos**, sobretudo os ligados às causas: Pride, eventos ambientais. É o sítio onde a
  história da marca se conta em dez segundos.
- **Colaborações com artistas.** Um artista faz a coleção, €1 por pack vai para a causa dele. Marketing
  que não parece marketing, e traz a audiência do artista.
- **As próprias instituições parceiras** comunicam a parceria. Distribuição gratuita e credível.

Cuidado transversal: toda a comunicação passa pelo filtro legal da secção 3.2. Uma campanha bonita que
viole as regras de publicidade custa mais do que vale.

---

## 10. Orçamento e faseamento

| Fase | Investimento hipotético | O que se obtém |
|---|---|---|
| 1 · Conceito e validação | €0 – €500 | Nome, posicionamento, pesquisa de marca, contactos iniciais |
| 2 · Amostras e protótipos | €500 – €2.000 | Amostras de 5–8 fábricas, artes finais, testes |
| 3 · Registo de marca | €300 – €1.500 | Marca nacional (INPI) ou UE (EUIPO), conforme âmbito |
| 4 · Primeira produção | €3.000 – €8.000 | 1 drop, tiragem pequena, conforme MOQ |
| 5 · Loja + sistema de impacto | €1.000 – €5.000 | MVP; menos se usares tema Shopify |
| 6 · Lançamento e stock inicial | €1.500 – €4.000 | Conteúdo, amostras para retalho, eventos |

Total realista para chegar ao mercado com um drop: **€7.000 a €20.000**, dependendo do MOQ negociado.
É possível cortar para menos de €10.000 com uma tiragem única, loja em tema pronto e registo só nacional.

---

## 11. Riscos principais

| Risco | Mitigação |
|---|---|
| Venda online de acessórios ser restringida em PT | Confirmar antes de investir; ter plano B de retalho físico |
| Prometer €0,25/pack e não conseguir pagar | Valor conservador, calculado antes do primeiro pedido, indexado a unidades |
| Acusação de *cause-washing* | Registo público por transferência, com comprovativo e nome da instituição |
| Fornecedor falhar prazo ou qualidade | Segundo fornecedor qualificado desde o início; nunca depender de um só |
| Instituição parceira não querer associação ao setor | Abordar cedo, com transparência total sobre o produto; algumas vão dizer não |
| Marca não registada e alguém registar primeiro | Registo antes de qualquer investimento em embalagem |
| Regras de publicidade limitarem o marketing | Assumir desde o início; construir o marketing à volta da causa e da comunidade |

O quinto risco é o mais subestimado: **algumas instituições vão recusar** a associação a um produto do
setor do fumo, por política interna. Fala com cinco para fechar uma, e fá-lo antes de imprimir seja o
que for com o nome delas.

---

## 12. Checklist de arranque

- [ ] Parecer jurídico sobre venda de acessórios (online e físico) e sobre limites de comunicação
- [ ] Pesquisa de anterioridade da marca no INPI e no EUIPO
- [ ] Domínio + handles reservados
- [ ] Lista de 10 instituições candidatas, com contacto feito a pelo menos 5
- [ ] Contrato-modelo de parceria (valor por unidade, cadência, direito de uso do nome, saída)
- [ ] Email de cotação enviado a 8 fabricantes
- [ ] Amostras recebidas e avaliadas às cegas com a grelha da secção 4.4
- [ ] Unit economics fechados com cotação real e validados por contabilista
- [ ] Marca submetida a registo
- [ ] Empresa constituída, contabilista contratado, conta bancária aberta
- [ ] Loja MVP + página de impacto + página de scan
- [ ] Regulamento do programa de pontos revisto juridicamente
- [ ] Primeira produção encomendada
- [ ] Data marcada para o primeiro relatório de transparência — antes mesmo de haver vendas

---

### Fontes consultadas

- [Custom Rolling Papers (UE)](https://customrollingpapers.eu/) · [Custom Rolling Paper Solutions](https://customrollingpapersolutions.com/) · [Custom Cones USA](https://customconesusa.com/custom-rolling-papers/) · [MunchMakers](https://www.munchmakers.com/product-category/custom-rolling-papers) · [Roll Your Own Papers](https://www.rollyourownpapers.com/collections/custom-rolling-papers) · [LUXE Private Label](https://luxepapers.com/products/luxe-private-label-fully-printed-rolling-paper) · [The Rolling Paper Company](https://www.therollingpapercompany.com/)
- [ASAE — Tabaco (perguntas frequentes)](https://www.asae.gov.pt/perguntas-frequentes1/area-economica/tabaco.aspx) · [Lei n.º 109/2015, de 26 de agosto](https://diariodarepublica.pt/dr/detalhe/lei/109-2015-70114078) · [ASAE — Lei do Tabaco, alterações](https://www.asae.gov.pt/newsletter2/asaenews-n-93-janeiro-2016/lei-do-tabaco-novas-alteracoes.aspx)

As páginas da ASAE e do Diário da República não puderam ser abertas a partir deste ambiente — os pontos
legais acima vêm de resumos de pesquisa e **precisam de confirmação na fonte primária e com advogado**.
