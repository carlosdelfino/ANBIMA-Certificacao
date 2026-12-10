# 3. Números, taxas e fórmulas sem medo

Não tente decorar tudo de uma vez. Primeiro entenda o que cada número responde e quais informações entram no cálculo. As fórmulas abaixo são versões introdutórias; regulamento, contrato, edital ou metodologia podem definir detalhes diferentes.

**Como estudar este capítulo:** para cada fórmula, faça três perguntas — "que pergunta ela responde?", "quais dados entram?", "onde ela pode me enganar?". Refaça os exemplos com outros números. A prova cobra interpretação do resultado tanto quanto a conta — entender *o que o número significa* vale mais que apertar bem a calculadora.

Uma nota de coragem: toda fórmula deste capítulo é, no fundo, a mesma história contada de ângulos diferentes — dinheiro que muda de valor conforme o tempo passa, e medidas para comparar risco com retorno. Se você sair daqui entendendo essa história, as fórmulas viram detalhes.

## 3.1 Retorno: quanto mudou meu dinheiro?

Se você compra uma cota por R$ 100 e depois ela vale R$ 110, a valorização foi R$ 10, ou 10% sobre o preço inicial:

$$Retorno=\frac{Preço\ final-Preço\ inicial}{Preço\ inicial}.$$

Passo a passo: $(110 - 100) / 100 = 0{,}10 = 10\%$.

Se durante o período recebeu R$ 5 de distribuição, o retorno total simplificado é 15%: R$ 10 de valorização + R$ 5 recebidos, divididos pelos R$ 100 iniciais. Na vida real, considere datas, reinvestimento, impostos, custos e a origem da distribuição — um fundo pode "distribuir" algo que na verdade é devolução do seu próprio capital (amortização), o que muda completamente a leitura.

Três variações do conceito que a prova adora confundir:

- **Retorno nominal** não desconta inflação — é o número "de vitrine".
- **Retorno real** tenta medir ganho de poder de compra: $(1+r_{nominal})/(1+inflação)-1$. Exemplo: rendimento de 10% com inflação de 6% dá retorno real de $(1{,}10/1{,}06)-1 \approx 3{,}77\%$ — e não 4%, como a subtração simples sugeriria. A diferença parece pequena, mas em bases grandes e prazos longos ela importa.
- **Retorno acumulado** soma o efeito de vários períodos compostos; retorno anualizado converte a um ritmo anual equivalente. Não confunda os dois: render 21% em 2 anos não é "21% ao ano" — é cerca de 10% ao ano composto.

**Exercício mental:** um investidor diz "ganhei 50% em cinco anos". Pergunte-se: nominal ou real? Acumulado ou anualizado? Com ou sem custos e impostos? A mesma frase pode esconder rendimentos muito diferentes.

## 3.2 Juros compostos: o rendimento também rende

Com R$ 100 investidos a 10% por ano, sem saques, custos, impostos ou risco:

- ao fim de 1 ano: R$ 110;
- ao fim de 2 anos: R$ 121, pois 10% incide sobre R$ 110 (os R$ 10 de juros do primeiro ano também passam a render);
- ao fim de 3 anos: R$ 133,10.

A fórmula geral é $VF=VP(1+i)^n$: VF é valor futuro, VP é valor presente, i é taxa por período e n é quantidade de períodos. Taxa mensal deve ser comparada com prazo mensal; anual com prazo anual.

**Confusão comum — taxa mensal vs. anual:** 1% ao mês **não** é 12% ao ano em juros compostos; é $(1{,}01)^{12}-1 \approx 12{,}68\%$. Na direção contrária, 12% ao ano equivalem a aproximadamente 0,95% ao mês, e não 1%. A prova cobra essa equivalência — memorize a lógica: compostos se multiplicam via potência, não via soma.

**Intuição poderosa:** o tempo é o ingrediente mais forte dos juros compostos. Quem investe R$ 500/mês a 1% ao mês por 30 anos acumula muito mais do que quem investe o dobro por 15 anos — começar cedo vale mais do que aportar muito. É o efeito "bola de neve": a bola demora a parecer grande, mas cada volta a faz crescer sobre uma base maior.

## 3.3 Valor presente: comparar dinheiro de datas diferentes

Receber R$ 110 daqui a um ano, com taxa de desconto de 10%, equivale a R$ 100 hoje:

$$VP=\frac{VF}{(1+i)^n}.$$

A **taxa de desconto** representa o retorno exigido para esperar e assumir riscos naquele cálculo. Quanto maior a taxa ou mais distante o pagamento, menor tende a ser o valor presente.

**Exemplo resolvido:** qual é o valor presente de R$ 121 recebidos daqui a 2 anos, com taxa de 10% ao ano?

$$VP=\frac{121}{(1{,}10)^2}=\frac{121}{1{,}21}=R\$100.$$

Repare na simetria: valor presente é juros compostos "de trás para frente". Se você domina $VF=VP(1+i)^n$, domina a versão inversa também.

**Por que isso é tão importante?** Porque todo ativo financeiro é, essencialmente, uma promessa de pagamentos futuros. Um título é uma promessa de R$ X em tal data; uma empresa é uma promessa de fluxos de caixa; um imóvel é uma promessa de aluguéis. Trazer essas promessas a valor presente é como se comparam ofertas de mundos diferentes — é a "taxa de câmbio" entre o futuro e o hoje.

## 3.4 Título de renda fixa, taxa e preço

Imagine um título que pagará R$ 110 em um ano. Se a taxa usada pelo mercado for 10%, vale perto de R$ 100 hoje. Se a taxa subir para 20%, o mesmo R$ 110 vale cerca de R$ 91,67:

$$Preço=\frac{Pagamento\ futuro}{1+taxa}=\frac{110}{1{,}20}\approx R\$91{,}67.$$

Por isso, um título com pagamentos fixos pode cair de preço quando as taxas de mercado sobem. "Renda fixa" descreve como os pagamentos são definidos; não significa preço imóvel nem retorno garantido em qualquer data de venda.

**Regra mental essencial:** taxa sobe $\rightarrow$ preço de título pré-fixado cai; taxa cai $\rightarrow$ preço sobe. É uma gangorra. Isso explica por que o extrato de um investidor em títulos públicos pré-fixados oscila mesmo sem nenhuma inadimplência — é a marcação a mercado trabalhando. Quem carrega o título até o vencimento recebe o combinado; quem vende antes recebe o preço do dia, que pode ser menor.

## 3.5 Duration: sensibilidade dos títulos a juros

Duration resume, de forma aproximada, a sensibilidade do preço de um título a mudanças na taxa de desconto. Uma duration modificada de 4 sugere que uma alta de 1 ponto percentual (0,01) pode reduzir o preço em cerca de 4%, antes de ajustes de convexidade:

$$\frac{\Delta Preço}{Preço}\approx-Duration\ modificada\times\Delta taxa.$$

**Exemplo numérico:** título com duration modificada 5 e preço R$ 1.000. Se a taxa sobe 0,5 ponto percentual ($\Delta taxa = 0{,}005$), a queda estimada é $5 \times 0{,}005 = 2{,}5\%$, ou seja, o preço vai a aproximadamente R$ 975.

- Duration maior costuma significar maior sensibilidade a juros — títulos longos e com cupons baixos têm duration maior, porque a maior parte do dinheiro demora mais para voltar.
- O sinal negativo expressa a relação inversa: taxa sobe, preço tende a cair.
- É aproximação para movimentos pequenos e relativamente simples da curva; não prevê toda oscilação (para isso existe a convexidade, estudada no material técnico).
- Duration não é a data de vencimento, embora ambas sejam medidas de tempo relacionadas aos fluxos: duration é o "prazo médio ponderado" dos recebimentos — como se fosse o centro de gravidade dos pagamentos.

## 3.6 Spread: a diferença adicional

Se um título público de referência paga 10% e uma empresa oferece 13% em prazo comparável, a diferença de 3 pontos percentuais é uma aproximação de spread. Ele pode compensar risco de crédito, dificuldade de revenda, incerteza e condições de oferta e demanda. Spread maior não significa automaticamente que o investimento é melhor: pode sinalizar risco maior.

**Como ler:** pense no spread como o "prêmio" que o mercado cobra para emprestar a alguém mais arriscado. Um banco gigante emite a CDI + 0,5%; uma empresa em dificuldade pode precisar oferecer CDI + 6%. A diferença entre os dois spreads é o preço do risco percebido. Quando os spreads de um emissor sobem de repente, o mercado está dizendo — antes de qualquer agência de rating — que ficou mais desconfiado.

## 3.7 Risco, volatilidade, Sharpe e VaR

**Volatilidade** resume a oscilação dos retornos históricos ou estimados — tecnicamente, o desvio-padrão dos retornos. Dois fundos com o mesmo retorno médio podem ter perfis muito diferentes: um que sobe e desce suavemente e outro em montanha-russa. A volatilidade mede essa "agitação". Não informa sozinha a chance de default, a liquidez ou o tamanho de uma perda extrema.

O **índice de Sharpe** responde: "quanto retorno acima de uma referência livre de risco houve para cada unidade de oscilação?"

$$Sharpe=\frac{Retorno\ da\ carteira-Taxa\ de\ referência}{Volatilidade\ da\ carteira}.$$

**Exemplo numérico:** carteira rendeu 15%, a taxa livre de risco foi 10% e a volatilidade, 10%. Sharpe $= (15 - 10) / 10 =$ **0,5**. Outra carteira rendeu 14% com volatilidade 5%: Sharpe $= (14 - 10) / 5 =$ **0,8** — rendeu menos no total, mas "entregou" mais retorno por unidade de risco.

Maior Sharpe histórico pode ser interessante para comparação coerente, mas não garante melhor investimento futuro. Janelas, frequência, custos e formato dos retornos mudam a leitura — e um fundo pode inflar o Sharpe vendendo risco de cauda (escondendo oscilações raras e violentas).

**VaR** é uma estimativa de quantil. Se o VaR de um dia a 99% é R$ 1 milhão, o modelo estima que, em 99 de cada 100 dias comparáveis, a perda não ultrapassaria esse valor. Isso não diz quanto se pode perder no 1% restante — pode ser pouco mais que R$ 1 milhão ou uma catástrofe. O resultado depende do modelo e dos dados. **ES (Expected Shortfall)** tenta resumir perdas médias para além do quantil — se VaR é "a porta", ES é "o que tem atrás da porta"; cenários de estresse ajudam a imaginar eventos extremos que os dados históricos nunca viram.

## 3.8 EBITDA: resultado operacional não é dinheiro no bolso

EBITDA é uma medida de resultado antes de juros, impostos, depreciação e amortização. Pode ajudar a comparar empresas, mas ainda não descontou tudo o que consome dinheiro.

Uma empresa pode mostrar EBITDA positivo e continuar sem caixa para pagar dívida se tiver de investir muito em máquinas (**CAPEX**), pagar impostos, financiar clientes ou quitar juros e principal. **OPEX** são gastos da operação cotidiana, como energia e equipe.

**Exemplo didático:** uma empresa tem receita de R$ 1.000, OPEX de R$ 600, resultando em EBITDA de R$ 400. Mas ela paga R$ 100 de juros, R$ 80 de impostos e precisa reinvestir R$ 300 em máquinas. Sobra apenas R$ -80 de caixa livre. EBITDA "bonito", caixa apertado — por isso analistas olham o fluxo de caixa completo, não só o EBITDA. A frase clássica do mercado: "lucro é opinião, caixa é fato".

## 3.9 VPL/NPV e TIR/IRR: vale a pena investir?

- **VPL (valor presente líquido / NPV):** traz pagamentos futuros para o valor de hoje e subtrai o investimento inicial. VPL positivo diz que o projeto supera a taxa de desconto adotada, nas premissas usadas.
- **TIR (taxa interna de retorno / IRR):** taxa que faria o VPL ficar zero. É um percentual útil, mas pode ser enganoso quando os fluxos alternam sinais, os projetos têm escalas diferentes ou o dinheiro entra em datas muito diferentes — em alguns fluxos, podem até existir duas TIRs.

Exemplo resolvido: você paga R$ 100 hoje e recebe R$ 60 no fim de cada um dos próximos dois anos. Com taxa de desconto de 10%:

$$VPL=-100+\frac{60}{1{,}10}+\frac{60}{1{,}10^2}=-100+54{,}55+49{,}59\approx R\$4{,}13.$$

Nesse cenário simplificado, o VPL é positivo — o projeto "paga" a taxa de 10% e ainda sobra R$ 4,13 em valor de hoje. A conclusão só vale se a taxa, as datas e os pagamentos forem razoáveis.

**Regra de decisão didática:** VPL $> 0$ $\rightarrow$ o projeto cria valor; VPL $< 0$ $\rightarrow$ destrói; TIR $>$ taxa exigida $\rightarrow$ atrativo. Quando VPL e TIR divergirem (projetos de tamanhos ou prazos diferentes), o VPL costuma ser a medida mais confiável.

## 3.10 WACC: custo médio do dinheiro da empresa

Uma empresa financia seus projetos com capital dos sócios e dinheiro emprestado. **WACC** (custo médio ponderado de capital, ou CMPC) estima uma taxa média para remunerar essas fontes:

$$WACC=\frac{E}{D+E}K_e+\frac{D}{D+E}K_d(1-T).$$

E representa capital próprio, D dívida, $K_e$ custo do capital próprio, $K_d$ custo da dívida e T a alíquota de imposto adotada quando há benefício fiscal aplicável (juros deduzem imposto, dividendos não — por isso a dívida entra "mais barata"). A fórmula exige premissas coerentes; não é uma taxa universal pronta para copiar.

**Exemplo numérico:** empresa com 60% de capital próprio ($K_e$ = 15%) e 40% de dívida ($K_d$ = 10%), imposto de 34%:

$$WACC=0{,}60\times15\%+0{,}40\times10\%\times(1-0{,}34)=9\%+2{,}64\%=11{,}64\%.$$

Interpretação: para criar valor, os projetos dessa empresa precisam render mais que 11,64% ao ano. O WACC é a taxa de desconto típica para descontar o FCFF — é o "pedágio" que todo projeto precisa pagar antes de gerar valor de verdade.

## 3.11 FCFF e FCFE: para quem sobra o caixa?

- **FCFF:** caixa gerado pelo negócio que está disponível para credores e acionistas, depois de gastos operacionais e investimentos necessários. Em geral, é comparado ao WACC.
- **FCFE:** caixa que sobra para os acionistas depois das necessidades do negócio e da dívida. Em geral, é comparado ao custo do capital próprio.

Uma fórmula didática do FCFF é:

$$FCFF=EBIT(1-T)+Depreciação\ e\ amortização-CAPEX-\Delta Capital\ de\ giro.$$

A definição exata de impostos, investimento e capital de giro depende do modelo financeiro usado.

**Como memorizar:** FCFF é "o caixa antes de pagar quem financiou" — serve para valuar a firma inteira. FCFE é "o caixa depois dos credores" — serve para valuar a participação dos sócios. Daí os pares de cálculo: FCFF se compara ao WACC; FCFE, ao custo do equity.

## 3.12 DSCR: há caixa para pagar a dívida?

O **DSCR** compara o caixa disponível para pagar a dívida com o pagamento exigido no período:

$$DSCR=\frac{Caixa\ disponível\ para\ serviço\ da\ dívida}{Juros+principal\ devidos}.$$

Se há R$ 120 de caixa e R$ 100 de pagamento da dívida, DSCR = 1,20x. Naquela definição e naquele período, há R$ 1,20 de caixa para cada R$ 1,00 devido — uma "folga" de 20%. Abaixo de 1,00x, o caixa calculado não cobre o pagamento. Cada contrato pode definir os itens incluídos de maneira específica e exigir um DSCR mínimo (covenant) — por exemplo, 1,20x — sob pena de consequências contratuais como bloqueio de distribuição aos sócios ou vencimento antecipado.

## 3.13 Resumo: a pergunta que cada medida tenta responder

| Termo | Pergunta simples |
|---|---|
| Retorno | Quanto o investimento ganhou ou perdeu? |
| Volatilidade | Quanto os resultados oscilaram? |
| Duration | Quanto o preço pode reagir a uma mudança nas taxas? |
| Sharpe | Quanto retorno excedente houve por unidade de oscilação? |
| VaR | Qual perda-quantil o modelo estima num prazo definido? |
| VPL | Quanto valem hoje os fluxos futuros, descontado o investimento? |
| TIR | Qual taxa zera o VPL dos fluxos? |
| WACC | Qual custo médio das fontes de financiamento da empresa? |
| FCFF/FCFE | Quanto caixa existe para todos os financiadores ou para os acionistas? |
| DSCR | O caixa projetado cobre o pagamento da dívida? |

## 3.14 Erros comuns de quem está começando

1. **Somar taxas de períodos compostos** — 1% a.m. $\times$ 12 $\neq$ taxa anual correta.
2. **Confundir retorno acumulado com anualizado** — 30% em 3 anos $\approx$ 9,14% a.a.
3. **Usar taxa mensal com prazo anual na mesma fórmula** — sempre alinhe as unidades.
4. **Achar que VPL negativo significa "prejuízo contábil"** — significa que o retorno não supera a taxa exigida; o projeto pode ter lucro contábil e ainda assim VPL negativo.
5. **Ler EBITDA como caixa disponível** — faltam CAPEX, impostos, juros e giro.
6. **Esquecer que duration é aproximação** — para grandes movimentos de taxa, o erro cresce.
7. **Comparar Sharpe de janelas diferentes** — um Sharpe de 12 meses e um de 5 anos não medem a mesma coisa.
8. **Desprezar custos e impostos** — o retorno que interessa é o líquido, depois de tudo.
