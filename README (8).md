# Ensemble de Volatilidades BOVA11
### Centro de Estudos em Mercados de Capitais (CEMEC)

---

## Visão Geral

Este projeto constrói um **framework quantitativo de análise de volatilidade** aplicado ao BOVA11, com o objetivo de identificar distorções na precificação de risco no mercado de opções brasileiro.

A lógica central é direta: a **volatilidade implícita (IV)** representa a **expectativa do mercado sobre a variação futura do BOVA11**, sintetizada no preço das opções. A **volatilidade realizada/modelada** representa aquilo que o ativo efetivamente entregou ou que os modelos estimam como dinâmica de risco corrente. Quando essas duas medidas apresentam **desvios estatisticamente significativos**, surge um desalinhamento que pode ser interpretado como uma distorção na precificação de volatilidade.

Esse desalinhamento tende, empiricamente, a exibir **comportamento de reversão à média**, característica central explorada neste framework. Para medir essa diferença de forma robusta, o projeto utiliza uma abordagem de **ensemble**, combinando quatro estimadores de volatilidade: Histórica, EWMA, GARCH e Yang-Zhang, reduzindo a dependência de uma única hipótese estatística e construindo um sinal mais estável e confiável.

---

## Objetivo

- Estimar diferentes medidas de volatilidade para o BOVA11
- Comparar essas medidas com a volatilidade implícita do mercado
- Construir **spreads de volatilidade** como proxy de prêmio de risco
- Normalizar o spread principal via **z-score rolling**
- Identificar **regimes de IV cara e IV barata**
- Aplicar um **filtro de persistência** para reduzir ruído e melhorar a qualidade do sinal

---

## Estrutura do Projeto

---

## Etapa 1 | Imports e Configurações

Ambiente construído sobre `pandas`, `numpy`, `plotly` e `arch`. A biblioteca `arch` fornece a infraestrutura estatística para estimação do GARCH(1,1) via máxima verossimilhança. O `plotly` é utilizado para visualização interativa com múltiplos painéis sincronizados temporalmente.

---

## Etapa 2 | Carregamento e Tratamento dos Dados

Os dados utilizados incluem:

- Preços do BOVA11 em estrutura OHLC (`Abertura`, `Máxima`, `Mínima`, `Fechamento`)
- Volatilidade implícita extraída do site **[opções.net](https://www.opcoes.net.br)**

Como os arquivos foram exportados em padrão brasileiro, foi necessário tratar separador `;`, encoding `latin-1`, datas em formato local e números com vírgula decimal. A volatilidade implícita foi normalizada de formato percentual (ex: `18,5%`) para decimal (`0.185`).

Foram calculados os **log-retornos** do BOVA11:

$$r_t = \ln\left(\frac{P_t}{P_{t-1}}\right)$$

Os log-retornos são o padrão em finanças quantitativas por serem aditivos no tempo, possuírem melhor comportamento estatístico e serem a base natural para modelagem de volatilidade.

---

## Etapa 3 | Cálculo das Volatilidades

O framework utiliza quatro estimadores distintos, cada um capturando uma dimensão diferente da dinâmica de risco. A ideia central é não depender de um único modelo, mas triangular diferentes perspectivas sobre a volatilidade corrente.

---

### 3.1 | Volatilidade Histórica

$$\sigma_{hist} = \sqrt{\frac{1}{n}\sum_{t=1}^{n}(r_t - \bar{r})^2} \cdot \sqrt{252}$$

Desvio padrão dos log-retornos em janela rolling de 21 pregões, anualizado por $\sqrt{252}$. Estimador clássico e não-paramétrico: todas as observações da janela recebem o mesmo peso. Reage lentamente a mudanças de regime e ignora a estrutura intradiária do preço, mas serve como âncora estável para o ensemble.

---

### 3.2 | EWMA Exponentially Weighted Moving Average

$$\sigma_t^2 = (1-\lambda) \cdot r_{t-1}^2 + \lambda \cdot \sigma_{t-1}^2$$

Equivalente ao modelo RiskMetrics com $\lambda = 0.94$. Atribui pesos exponencialmente decrescentes às observações, dando maior reatividade a choques recentes. Captura **volatility clustering** sem necessidade de estimação paramétrica: simples, robusto e amplamente utilizado como benchmark em gestão de risco operacional.

---

### 3.3 | GARCH(1,1)

$$\sigma_t^2 = \omega + \alpha r_{t-1}^2 + \beta \sigma_{t-1}^2$$

Onde $\omega$ é a variância de longo prazo, $\alpha$ é a sensibilidade a choques recentes e $\beta$ é a persistência da variância condicional. A condição $\alpha + \beta < 1$ garante estacionariedade.

O GARCH é o benchmark da literatura para **heterocedasticidade condicional**. Captura o fato empírico de que períodos de alta volatilidade tendem a ser seguidos por mais volatilidade. A **média incondicional teórica**, o nível para o qual a volatilidade reverte na ausência de choques, é extraída diretamente dos parâmetros estimados:

$$\bar{\sigma} = \sqrt{\frac{\omega}{1-\alpha-\beta}}$$

O modelo é estimado via máxima verossimilhança com retornos escalados por 100 para estabilidade numérica do otimizador.

---

### 3.4 | Yang-Zhang Estimador OHLC

$$\sigma^2_{YZ} = \sigma^2_{overnight} + k \cdot \sigma^2_{OC} + (1-k)\cdot \sigma^2_{RS}$$

Decomposto em três componentes:

**Overnight**: captura gaps de abertura, informação incorporada fora do pregão:
$$\sigma^2_{overnight} = \overline{(\ln O_t - \ln C_{t-1})^2}$$

**Open-to-Close**: variabilidade intradiária entre abertura e fechamento:
$$\sigma^2_{OC} = \overline{(\ln C_t - \ln O_t)^2}$$

**Rogers-Satchell**: robusto à presença de tendência intradiária, utiliza estrutura OHLC completa:
$$\sigma^2_{RS} = \overline{(\ln H_t - \ln C_t)(\ln H_t - \ln O_t) + (\ln L_t - \ln C_t)(\ln L_t - \ln O_t)}$$

O peso $k$ é definido analiticamente para minimizar o erro quadrático médio:
$$k = \frac{0.34}{1.34 + \frac{n+1}{n-1}}$$

O Yang-Zhang é o estimador de mínima variância entre os estimadores OHLC: robusto a gaps overnight, a tendências intradiárias e captura a amplitude real do movimento de preço. Informações que estimadores close-to-close simplesmente descartam.

---

### 3.5 | Ensemble de Volatilidades

A volatilidade realizada principal é uma **combinação ponderada** dos estimadores:

$$\sigma_{realizada} = 0.6\cdot \sigma_{GARCH} + 0.3\cdot \sigma_{EWMA} + 0.1\cdot \sigma_{hist}$$

Os pesos refletem a hierarquia de informação: o GARCH domina por capturar a estrutura condicional da volatilidade, o EWMA contribui com reatividade a choques recentes, e a histórica serve como âncora não-paramétrica. O ensemble reduz a dependência de uma única hipótese estatística, mitigando o **risco de especificação** e produzindo um estimador mais estável do que qualquer modelo individual.

---

## Etapa 4 | Construção dos Spreads e Z-Scores

Com as volatilidades calculadas, o passo seguinte é comparar a IV com os diferentes estimadores, quantificando o desalinhamento entre a expectativa do mercado sobre a variação futura do ativo e o risco efetivamente observado/modelado.

O spread é definido como:

$$\text{Spread}_t = IV_t - \sigma_t^{modelo}$$

O spread entre IV e volatilidade realizada não apenas mede esse desalinhamento, mas também carrega informação sobre possíveis **dinâmicas de reversão à média**. Empiricamente, desvios extremos do spread tendem a se normalizar ao longo do tempo: níveis elevados de IV frequentemente antecedem períodos de compressão de volatilidade, enquanto níveis baixos podem preceder expansão.

Nesse contexto, o spread pode ser interpretado como uma **proxy do prêmio de risco de volatilidade**: o quanto o mercado está disposto a pagar por proteção em relação ao risco efetivamente observado.

Foram construídos os seguintes spreads:

- **IV − Realizada** ← spread principal
- **IV − GARCH**
- **IV − Yang-Zhang**
- **IV − EWMA**
- **IV − Histórica**

**Interpretação:**

| Sinal do Spread | Leitura | Dinâmica esperada |
|---|---|---|
| Positivo | IV cara: expectativa do mercado acima da vol realizada | Possível compressão futura de volatilidade |
| Negativo | IV barata: expectativa do mercado abaixo da vol realizada | Possível expansão futura de volatilidade |

---

### Z-Score do Spread

Para normalizar o spread e torná-lo comparável em diferentes regimes de mercado, calcula-se o **z-score rolling** com janela de 21 pregões:

$$Z_t = \frac{\text{Spread}_t - \mu_{t,21}}{\sigma_{t,21}}$$

O z-score permite comparar desvios ao longo do tempo independentemente do nível absoluto de volatilidade, tornando o sinal **robusto a mudanças estruturais no regime de risco**. Valores extremos indicam distorções estatisticamente relevantes e aumentam a probabilidade de reversão à média do spread.

**Este é o principal sinal do modelo.**

| Z-Score | Interpretação |
|---|---|
| $Z > +2$ | IV significativamente cara: distorção de precificação relevante |
| $+1 < Z < +2$ | IV levemente cara: zona de atenção |
| $-1 < Z < +1$ | IV em equilíbrio: sem distorção relevante |
| $-2 < Z < -1$ | IV levemente barata: zona de atenção |
| $Z < -2$ | IV significativamente barata: possível subprecificação de risco |

---

## Etapa 5 | Gráfico: Preço, IV, Realizada e GARCH

Painel comparativo entre IV, volatilidade realizada (ensemble) e GARCH individual. Permite visualizar como a expectativa do mercado sobre a variação futura do ativo se posiciona em relação à vol modelada, quando antecipa ou exagera movimentos, e como o GARCH se comporta em relação ao ensemble. A linha de **média incondicional teórica do GARCH**, derivada dos parâmetros estimados via $\bar{\sigma} = \sqrt{\omega/(1-\alpha-\beta)}$, serve como âncora de longo prazo e reforça a leitura de reversão à média da volatilidade condicional.

---

## Etapa 6 | Gráfico: Preço, IV vs Yang-Zhang

O Yang-Zhang é plotado separadamente por ser estruturalmente diferente dos demais: incorpora gaps overnight e amplitude intradiária que estimadores close-to-close descartam. A comparação direta com a IV expõe distorções invisíveis para modelos baseados apenas em fechamento, especialmente relevantes em dias de stress com gaps de abertura significativos.

---

## Etapa 7 | Gráfico: Realizada, EWMA e GARCH

Decomposição do ensemble em seus componentes. Permite observar diferenças de suavização e reatividade: o GARCH estrutura a variância via equação de recorrência, o EWMA reage mais rapidamente a choques pontuais, e a histórica suaviza ambos. A volatilidade realizada (ensemble) posiciona-se entre os extremos, exatamente o objetivo da abordagem.

---

## Etapa 8 | Spread com Bandas Rolling: IV vs Realizada

O spread principal é plotado com **bandas dinâmicas de ±2σ** calculadas em janela rolling de 21 dias. As bandas se adaptam ao regime corrente de volatilidade do spread, funcionando como zonas de referência móveis.

A intuição é de **mean reversion**: o spread tende a oscilar em torno de um equilíbrio dinâmico. Quando se afasta excessivamente, cruzando as bandas de ±2σ, há evidência de distorção temporária de precificação, que tende a se corrigir.

---

## Etapa 9 | Spread: IV vs Realizada

O spread mais importante do projeto. Mede diretamente a diferença entre a expectativa do mercado sobre a variação futura do ativo e a volatilidade efetivamente entregue/modelada pelo ensemble.

**IV cara (spread positivo)** → expectativa do mercado acima da vol realizada → possível compressão futura

**IV barata (spread negativo)** → expectativa do mercado abaixo da vol realizada → possível expansão futura de volatilidade

---

## Etapa 10 | Spread: IV vs GARCH

Benchmark paramétrico. Responde se a IV está cara apenas em relação ao ensemble, ou também em relação à estrutura condicional da volatilidade, separando o que é dinâmica de clustering do que é prêmio de risco puro.

---

## Etapa 11 | Spread: IV vs Yang-Zhang

Benchmark baseado em OHLC completo. Verifica se as distorções persistem mesmo quando a volatilidade realizada incorpora gaps overnight e amplitude intradiária, validando a robustez do sinal principal.

---

## Etapa 12 | Z-Score do Spread Principal

O z-score é o **principal output estatístico do framework**. Transforma o spread bruto em uma medida normalizada e comparável ao longo do tempo, permitindo identificar extremos e padronizar o sinal em diferentes contextos de mercado.

Valores extremos do z-score indicam distorções estatisticamente relevantes, aumentando a probabilidade de reversão à média do spread e fornecendo a base para uma leitura operacional do desalinhamento entre a expectativa do mercado e a vol realizada.

---

## Etapa 13 | Regimes de Volatilidade

Com base no sinal do spread bruto principal, o mercado é classificado em dois regimes e visualizado diretamente sobre o preço do BOVA11:

| Regime | Condição | Interpretação | Dinâmica esperada |
|---|---|---|---|
| 🔴 **IV Cara** | $IV > \sigma_{realizada}$ | Expectativa do mercado acima da vol realizada | Possível compressão futura |
| 🟢 **IV Barata** | $IV < \sigma_{realizada}$ | Expectativa do mercado abaixo da vol realizada | Possível expansão futura |

Os regimes são definidos com base no sinal do spread e na persistência temporal mínima de 5 pregões, alinhando-se aproximadamente ao horizonte típico de contratos semanais de opções no mercado brasileiro.

---

## Etapa 14 | Filtro de Regimes Instáveis

Sinais financeiros são naturalmente ruidosos. Mudanças de regime com duração de 1 a 3 dias raramente refletem uma transição estrutural: são mais frequentemente cruzamentos de zero sem convicção, causados por flutuações normais do spread em torno da média.

O projeto aplica um **filtro de persistência**: regimes com duração inferior a **5 pregões** são classificados como instáveis e sinalizados em preto no gráfico.

Esse filtro atua como um mecanismo de redução de ruído, aproximando o comportamento do modelo de uma lógica operacional onde apenas desalinhamentos suficientemente persistentes são considerados relevantes. O resultado é um sinal mais limpo, com menos falsas trocas de regime e maior alinhamento com a realidade do mercado.

---

## Intuição Econômica

A volatilidade implícita representa a **expectativa do mercado sobre a variação futura do ativo**, extraída do preço das opções. Quando essa expectativa se desvia de forma significativa da volatilidade realizada/modelada, surge um desequilíbrio entre a percepção de risco do mercado e o risco efetivo.

Esse desequilíbrio tende a ser transitório: o mercado ajusta continuamente suas expectativas, e o spread converge de volta ao equilíbrio. O framework busca capturar esses momentos de desalinhamento, explorando a tendência de convergência entre IV e volatilidade realizada.

> **IV cara** → expectativa do mercado acima da vol realizada → possível compressão futura de volatilidade

> **IV barata** → expectativa do mercado abaixo da vol realizada → possível expansão futura de volatilidade

---

## Resultados e Insights

- **Evidências de reversão à média** nos spreads IV-RV ao longo do período analisado
- **Persistência de regimes** de desalinhamento: a IV tende a permanecer cara ou barata por períodos superiores a uma semana
- **Sensibilidade distinta entre estimadores**: EWMA reage mais rapidamente a choques, GARCH estrutura melhor a persistência
- **Maior capacidade informacional do Yang-Zhang** em períodos com gaps overnight relevantes
- **Redução de ruído e melhora da qualidade do sinal** após aplicação do filtro de persistência de 5 pregões
- **Ganho de robustez** através da abordagem de ensemble, mitigando risco de especificação de modelo único

---

## Dependências

```
pandas
numpy
plotly
arch
```

---

## Sobre

Projeto desenvolvido no **CEMEC Centro de Estudos em Mercados de Capitais**

Ativo analisado: **BOVA11** (ETF do Ibovespa)  
Frequência: **Diária**  
Fonte da Volatilidade Implícita: **[opções.net](https://www.opcoes.net.br)**
