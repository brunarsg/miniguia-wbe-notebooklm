# 🧪 Epidemiologia Baseada em Esgoto: Miniguia de Estudos com NotebookLM

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![NotebookLM](https://img.shields.io/badge/IA-NotebookLM-blue)
![Tema](https://img.shields.io/badge/tema-Wastewater--Based%20Epidemiology-blueviolet)
![GitHub](https://img.shields.io/badge/documentação-Markdown-black)

> Projeto desenvolvido como parte de um desafio da **DIO**, explorando o uso da Inteligência Artificial como ferramenta de aprendizagem ativa, curadoria científica, engenharia de prompts e organização do conhecimento.

---

## 📌 Sobre o projeto

Este projeto apresenta a construção de um **Caderno Temático no NotebookLM** sobre **Epidemiologia Baseada em Esgoto — Wastewater-Based Epidemiology (WBE)**, com ênfase no monitoramento de drogas e Novas Substâncias Psicoativas (NPS).

A WBE utiliza a análise de águas residuárias para obter informações sobre hábitos, exposições e condições de saúde de uma população. No contexto do monitoramento de drogas, substâncias e seus metabólitos excretados podem ser determinados no esgoto por técnicas analíticas de elevada sensibilidade, permitindo investigar tendências espaciais e temporais em nível populacional.

O NotebookLM foi utilizado para organizar e explorar fontes científicas, comparar informações, identificar limitações metodológicas e testar diferentes estratégias de elaboração de prompts.

Mais do que obter respostas prontas, o objetivo foi utilizar a IA como ferramenta de apoio ao **pensamento crítico e à aprendizagem baseada em fontes**.

---

# 🎯 1. Objetivos

## Objetivo geral

Construir um material de estudo estruturado sobre **Wastewater-Based Epidemiology**, utilizando o NotebookLM para integrar e analisar criticamente informações provenientes de diferentes fontes científicas.

## Objetivos específicos

* Compreender os fundamentos da WBE;
* Identificar os principais biomarcadores utilizados no monitoramento de drogas;
* Compreender as etapas de coleta e preparo de amostras de águas residuárias;
* Explorar a aplicação de técnicas como SPE, LC-MS/MS e LC-HRMS;
* Diferenciar *target analysis*, *suspect screening* e *non-target screening*;
* Compreender a transformação de dados analíticos em indicadores populacionais;
* Investigar a aplicação da WBE no monitoramento de drogas clássicas e NPS;
* Identificar limitações e fontes de incerteza da metodologia;
* Desenvolver e refinar prompts para estudo científico;
* Avaliar criticamente as respostas produzidas pela IA.

---

# 📚 2. Curadoria de fontes

Foram selecionadas fontes abertas que permitissem abordar diferentes dimensões da WBE, desde seus fundamentos até técnicas analíticas e aplicações em drogas e NPS.

### 📄 Fonte 1 — WBE aplicada ao consumo de drogas

**Wastewater-Based Epidemiology: Assessing Illicit Drug Usage and Impact through an Innovative Approach**

🔗 https://www.mdpi.com/2073-4441/15/23/4192

**Contribuição para o estudo:** fundamentos da WBE, biomarcadores de drogas, estimativas populacionais, estabilidade dos analitos e limitações metodológicas.

---

### 📄 Fonte 2 — Novas Substâncias Psicoativas e HRMS

**Investigation of New Psychoactive Substances (NPS), Other Illicit Drugs, and Drug-Related Compounds in a Taiwanese Wastewater Sample Using High-Resolution Mass-Spectrometry-Based Targeted and Suspect Screening**

🔗 https://www.mdpi.com/1420-3049/28/13/5040

**Contribuição para o estudo:** NPS, espectrometria de massas de alta resolução, *target analysis* e *suspect screening*.

---

### 📄 Fonte 3 — UHPLC-MS/MS

**Direct-Injection UHPLC-MS/MS Method for Simultaneous Determination of 78 Illegal Drugs and Psychoactive Substances in Domestic Wastewater**

🔗 https://www.mdpi.com/2073-4441/16/9/1315

**Contribuição para o estudo:** análise quantitativa de drogas por UHPLC-MS/MS, injeção direta, desempenho analítico e efeito de matriz.

---

### 📄 Fonte 4 — Perspectivas da WBE

**Research Progress and Perspectives on Wastewater-Based Epidemiology: A Bibliometric Analysis**

🔗 https://www.mdpi.com/2073-4441/16/12/1743

**Contribuição para o estudo:** evolução da WBE, principais aplicações, tendências científicas e perspectivas da área.

---

### 📄 Fonte 5 — Vigilância em saúde pública

**World Health Organization — Wastewater and Environmental Surveillance**

🔗 https://www.who.int/teams/environment-climate-change-and-health/water-sanitation-and-health/sanitation-safety/wastewater

**Contribuição para o estudo:** aplicação da vigilância de águas residuárias como ferramenta complementar de saúde pública.

---

# 🤖 3. Metodologia de uso do NotebookLM

O desenvolvimento do caderno foi organizado nas seguintes etapas:

1. Definição do tema;
2. Curadoria das fontes;
3. Inserção dos documentos no NotebookLM;
4. Formulação de um prompt inicial;
5. Avaliação crítica da resposta;
6. Refinamento dos prompts;
7. Identificação de problemas nas fontes;
8. Correção das fontes;
9. Reexecução dos prompts;
10. Comparação das respostas;
11. Consolidação dos principais conceitos em um miniguia.

Uma regra importante utilizada durante os testes foi solicitar que o NotebookLM respondesse **exclusivamente com base nas fontes fornecidas**.

---

# 💬 4. Engenharia de Prompts

## 🧪 Teste 1 — Prompt inicial

### Prompt

> Explique o que é epidemiologia baseada em esgoto.

### Resultado observado

A resposta apresentou corretamente o conceito geral de vigilância por águas residuárias, porém ficou fortemente direcionada ao monitoramento de patógenos, citando pólio, SARS-CoV-2, influenza, cólera e resistência antimicrobiana.

O conteúdo relacionado ao monitoramento químico de drogas praticamente não apareceu.

Inicialmente, isso poderia ser interpretado apenas como uma consequência de um prompt excessivamente genérico.

Entretanto, os testes posteriores revelaram outro problema.

---

## 🔬 Teste 2 — Refinamento do prompt

O prompt foi então reformulado para especificar exatamente quais informações deveriam ser recuperadas.

### Prompt refinado

> Com base exclusivamente nas fontes fornecidas, explique o conceito de Wastewater-Based Epidemiology (WBE), abordando:
>
> 1. princípio da técnica;
> 2. biomarcadores;
> 3. coleta das amostras;
> 4. preparo das amostras;
> 5. técnicas analíticas;
> 6. cálculo de indicadores populacionais;
> 7. principais aplicações;
> 8. limitações.
>
> Indique as fontes utilizadas em cada parte da resposta e não utilize informações externas aos documentos fornecidos.

### Primeiro resultado

Mesmo com um prompt mais específico, o NotebookLM informou que os documentos disponíveis não continham informações suficientes sobre:

* biomarcadores químicos;
* preparo de amostras;
* LC-MS/MS;
* LC-HRMS;
* monitoramento de drogas;
* *target analysis*;
* *suspect screening*;
* *non-target screening*.

Isso indicou que o problema não estava apenas na formulação do prompt.

---

# 🩹 5. Cicatrizes: troubleshooting real do projeto

Uma das etapas mais importantes do projeto foi compreender **por que uma IA baseada em fontes estava produzindo respostas incompatíveis com o material que deveria ter recebido**.

## 🩹 Cicatriz 1 — Fonte adicionada ≠ fonte corretamente processada

### Problema

Alguns artigos científicos foram inicialmente adicionados ao NotebookLM utilizando URLs.

Entretanto, determinadas páginas retornaram telas intermediárias de **verificação/reCAPTCHA**.

O NotebookLM acabou processando essas páginas em vez do conteúdo científico esperado.

### Consequência

Embora o título do caderno estivesse relacionado ao monitoramento de drogas e NPS, as respostas passaram a utilizar predominantemente o conteúdo da fonte da Organização Mundial da Saúde, voltada à vigilância de patógenos.

### Diagnóstico

Um dos prompts solicitava uma comparação entre **LC-MS/MS e LC-HRMS**.

O NotebookLM respondeu que não era possível realizar a comparação porque as fontes disponíveis não continham informações sobre essas técnicas.

Isso foi um forte indício de que os artigos de química analítica não haviam sido processados adequadamente.

### Solução

As fontes problemáticas foram identificadas e substituídas por versões acessíveis dos artigos e/ou seus arquivos PDF.

Após a correção, os mesmos tipos de prompts foram executados novamente.

### Aprendizado

> **Adicionar uma fonte não significa necessariamente que seu conteúdo foi corretamente processado pela IA.**

Antes de avaliar a qualidade de uma resposta, é necessário verificar também a qualidade da base documental utilizada.

---

## 🩹 Cicatriz 2 — Prompt correto não corrige fonte incorreta

O refinamento do prompt aumentou sua especificidade, mas não solucionou inicialmente o problema.

Isso demonstrou que engenharia de prompts não resolve todos os erros de uma aplicação de IA.

A qualidade da resposta depende de pelo menos três elementos:

```text
QUALIDADE DA RESPOSTA
        ↓
FONTES + PROMPT + VALIDAÇÃO
```

Um prompt excelente aplicado sobre uma base documental incompleta continuará produzindo respostas limitadas.

---

## 🩹 Cicatriz 3 — A recusa em responder também é um resultado útil

Durante o teste sobre LC-MS/MS e LC-HRMS, antes da correção das fontes, o NotebookLM respondeu que:

> não era possível realizar a comparação solicitada com base exclusivamente nos documentos disponíveis.

Embora inicialmente parecesse uma falha, essa resposta demonstrou um comportamento importante: **não preencher automaticamente uma lacuna documental com informações externas**.

Isso mostrou a importância de incluir instruções como:

> “Utilize exclusivamente as fontes fornecidas.”

e:

> “Caso a informação não esteja disponível nas fontes, informe explicitamente que não há evidência suficiente.”

---

## 🩹 Cicatriz 4 — Prompts comparativos são mais úteis que pedidos genéricos de resumo

Outro aprendizado foi que perguntas como:

> “Resuma os artigos.”

produzem uma interação menos rica.

Por outro lado, comandos como:

> “Compare as fontes.”

> “Identifique consensos e divergências.”

> “Relacione causa, consequência e estratégia de mitigação.”

> “Informe qual fonte sustenta cada afirmação.”

produzem resultados muito mais úteis para aprendizagem ativa.

---

# 🔄 6. Antes e depois da correção das fontes

A diferença entre as respostas foi evidente.

### ❌ Antes

O NotebookLM indicava ausência de informações sobre:

* drogas;
* biomarcadores químicos;
* SPE;
* LC-MS/MS;
* LC-HRMS;
* NPS;
* *suspect screening*;
* *non-target screening*.

### ✅ Depois

Após corrigir as fontes, a ferramenta passou a recuperar informações sobre:

* cocaína e benzoilecgonina;
* THC-COOH;
* estabilidade de biomarcadores;
* SPE;
* injeção direta;
* LC-MS/MS;
* triplo quadrupolo e MRM;
* LC-HRMS;
* Orbitrap e Q-TOF;
* *target analysis*;
* *suspect screening*;
* *non-target screening*;
* fatores de correção metabólica;
* normalização populacional;
* efeito de matriz;
* NPS.

Essa comparação mostrou, na prática, o impacto da **curadoria e validação das fontes** sobre a qualidade das respostas produzidas por IA.

---

# 🔍 7. Prompt de análise cruzada

Após a correção das fontes, foi utilizado o seguinte prompt:

> Compare as fontes disponíveis e identifique pontos de consenso e divergência sobre o uso da epidemiologia baseada em esgoto para o monitoramento de drogas.
>
> Organize a resposta em uma tabela contendo:
>
> * tema;
> * consenso entre as fontes;
> * diferenças encontradas;
> * referências utilizadas.
>
> Não faça apenas resumos individuais dos artigos. Faça uma análise cruzada das fontes e utilize exclusivamente os documentos fornecidos.

### Principais temas identificados

A análise permitiu comparar:

* SPE versus injeção direta;
* triplo quadrupolo versus HRMS;
* fatores de correção metabólica;
* estabilidade dos biomarcadores;
* consumo versus descarte direto;
* monitoramento químico versus vigilância de patógenos.

Esse teste demonstrou como a IA pode ser utilizada não apenas para resumir documentos, mas para **estabelecer relações entre diferentes fontes**.

---

# ⚠️ 8. Prompt para identificação de limitações

Outro prompt utilizado foi:

> Identifique cinco limitações metodológicas da epidemiologia baseada em esgoto aplicada ao monitoramento de drogas.
>
> Para cada limitação, explique:
>
> * em qual etapa do estudo ocorre;
> * como pode afetar os resultados;
> * estratégias para minimizar o problema;
> * qual fonte sustenta a informação.
>
> Utilize exclusivamente as fontes fornecidas e não inclua limitações que não estejam explicitamente ou claramente sustentadas pelos documentos.

### Limitações identificadas

| Limitação                       | Possível consequência                            |
| ------------------------------- | ------------------------------------------------ |
| Instabilidade dos biomarcadores | Subestimação das concentrações e do consumo      |
| Efeito de matriz                | Supressão ou aumento da resposta instrumental    |
| Incerteza populacional          | Erros na normalização dos indicadores            |
| Fatores de correção metabólica  | Incerteza na conversão de biomarcador em consumo |
| Despejo direto de drogas        | Falsos picos de consumo                          |

Esse tipo de prompt mostrou-se especialmente útil porque exige que a IA estabeleça uma relação entre **problema → consequência → estratégia de mitigação → evidência**.

---

# ⚗️ 9. LC-MS/MS versus LC-HRMS

Um dos testes finais foi direcionado à comparação entre duas importantes estratégias analíticas.

### Prompt

> Compare LC-MS/MS e LC-HRMS para análise de drogas e novas substâncias psicoativas em águas residuárias.
>
> Considere:
>
> * finalidade da técnica;
> * sensibilidade;
> * seletividade;
> * capacidade de quantificação;
> * capacidade de identificação;
> * necessidade de padrões analíticos;
> * aplicação em target analysis;
> * aplicação em suspect screening;
> * aplicação em non-target screening;
> * principais vantagens;
> * principais limitações.
>
> Apresente a resposta em uma tabela comparativa.
>
> Utilize exclusivamente as fontes fornecidas e indique quais fontes sustentam cada comparação.

### Síntese do resultado

| Característica                  | LC-MS/MS                                 | LC-HRMS                                   |
| ------------------------------- | ---------------------------------------- | ----------------------------------------- |
| Principal finalidade            | Quantificação direcionada                | Triagem e identificação                   |
| Análise de compostos conhecidos | Excelente                                | Excelente                                 |
| Quantificação                   | Principal aplicação                      | Possível                                  |
| Target analysis                 | Amplamente utilizada                     | Aplicável                                 |
| Suspect screening               | Limitada                                 | Altamente aplicável                       |
| Non-target screening            | Muito limitada                           | Principal vantagem                        |
| Padrões analíticos              | Necessários para quantificação/validação | Nem sempre necessários na triagem inicial |
| Dados retrospectivos            | Limitados ao método adquirido            | Grande potencial                          |
| Complexidade dos dados          | Menor                                    | Maior                                     |
| Aplicação em NPS emergentes     | Limitada ao painel definido              | Elevado potencial                         |

### Aprendizado

As técnicas não devem ser entendidas necessariamente como concorrentes.

Elas podem ser **complementares**:

**LC-MS/MS → quantificação robusta de compostos previamente definidos**

**LC-HRMS → investigação ampla e identificação de sinais emergentes**

---

# 📖 10. Miniguia de estudo

## 10.1 O que é WBE?

A **Wastewater-Based Epidemiology (WBE)** é uma estratégia de vigilância populacional baseada na análise de marcadores presentes nas águas residuárias.

Substâncias consumidas por uma população podem ser metabolizadas e eliminadas pela urina e pelas fezes.

Esses compostos chegam ao sistema de esgotamento sanitário e podem ser determinados analiticamente.

De forma simplificada:

```text
População
    ↓
Consumo ou exposição
    ↓
Metabolismo
    ↓
Excreção
    ↓
Rede de esgoto
    ↓
Coleta
    ↓
Preparo da amostra
    ↓
Análise instrumental
    ↓
Concentração
    ↓
Carga populacional
    ↓
Interpretação epidemiológica
```

---

## 10.2 Biomarcadores

Um biomarcador adequado deve apresentar características que permitam relacionar sua presença no esgoto ao fenômeno investigado.

Alguns aspectos importantes são:

* especificidade;
* estabilidade;
* metabolismo;
* taxa de excreção;
* comportamento na rede de esgoto;
* possibilidade de determinação analítica.

Um exemplo clássico é a utilização da **benzoilecgonina**, metabólito da cocaína, como biomarcador em estudos de WBE.

---

## 10.3 Coleta

A estratégia de amostragem influencia diretamente a representatividade dos resultados.

A coleta pode considerar:

* localização do ponto;
* período amostrado;
* vazão;
* conservação;
* frequência de coleta;
* estabilidade dos compostos.

Amostras compostas ao longo de determinado período podem representar melhor as variações que ocorrem durante o dia.

---

## 10.4 Preparo da amostra

Águas residuárias constituem matrizes complexas.

O preparo pode envolver:

* filtração;
* centrifugação;
* extração;
* limpeza;
* pré-concentração;
* reconstituição.

Uma das estratégias mais utilizadas é a **Extração em Fase Sólida (SPE)**.

Métodos de **injeção direta** também têm sido investigados para determinados grupos de analitos.

---

## 10.5 LC-MS/MS

A **Cromatografia Líquida acoplada à Espectrometria de Massas em Tandem** é amplamente empregada na determinação quantitativa de compostos previamente selecionados.

Sistemas de triplo quadrupolo podem utilizar **Multiple Reaction Monitoring (MRM)** para monitorar transições específicas.

### Pontos fortes

* elevada sensibilidade;
* elevada seletividade;
* excelente desempenho quantitativo;
* adequada para painéis previamente definidos.

### Limitação principal

A análise depende da definição prévia dos compostos monitorados.

---

## 10.6 LC-HRMS

A **Espectrometria de Massas de Alta Resolução** permite adquirir informações de massa exata e dados espectrais mais abrangentes.

Equipamentos como **Orbitrap** e **Q-TOF** são utilizados nesse contexto.

É particularmente útil para:

* *target analysis*;
* *suspect screening*;
* investigação de NPS;
* análise retrospectiva;
* estratégias *non-target*.

---

## 10.7 Target analysis

Na análise direcionada, os compostos de interesse são definidos previamente.

Geralmente envolve:

* padrões analíticos;
* método previamente otimizado;
* critérios definidos de identificação;
* possibilidade de quantificação.

---

## 10.8 Suspect screening

No *suspect screening*, existe uma lista de substâncias de interesse, mas padrões de referência podem não estar disponíveis para todos os compostos.

Podem ser utilizadas informações como:

* massa exata;
* fórmula molecular;
* padrão isotópico;
* fragmentação;
* bibliotecas espectrais.

---

## 10.9 Non-target screening

No *non-target screening*, a investigação não está restrita a uma pequena lista previamente definida.

Os dados adquiridos podem ser explorados para encontrar sinais inesperados e investigar compostos ainda não considerados inicialmente.

Essa característica é particularmente interessante para o estudo de **NPS e contaminantes emergentes**.

---

# 💊 11. WBE e monitoramento de drogas

A WBE pode ser utilizada para acompanhar tendências populacionais relacionadas a diferentes classes de substâncias.

Entre os compostos frequentemente investigados estão:

* cocaína e seus metabólitos;
* anfetaminas;
* metanfetamina;
* MDMA;
* opioides;
* canabinoides e seus biomarcadores;
* novas substâncias psicoativas.

Os resultados podem ser avaliados temporalmente e espacialmente, permitindo investigar mudanças relacionadas a:

* dias da semana;
* períodos específicos;
* eventos;
* diferentes regiões;
* tendências emergentes.

---

# 🧬 12. Novas Substâncias Psicoativas

As **New Psychoactive Substances (NPS)** representam um desafio importante para os sistemas de vigilância.

Algumas dificuldades incluem:

* surgimento rápido de novas moléculas;
* ausência de padrões analíticos;
* informações toxicológicas limitadas;
* metabolismo pouco conhecido;
* concentrações reduzidas;
* substituição rápida de uma substância por outra.

Por isso, técnicas de alta resolução associadas a estratégias de *suspect* e *non-target screening* podem ser particularmente relevantes.

---

# 📊 13. Indicadores populacionais

A concentração determinada no esgoto pode ser combinada com informações de vazão para obtenção de cargas.

De forma simplificada:

**Carga diária = concentração × vazão**

Posteriormente, pode ser realizada normalização pelo tamanho da população atendida.

Quando o objetivo é estimar o consumo da substância original a partir de um metabólito, outros fatores precisam ser considerados, incluindo:

* metabolismo;
* fração excretada;
* relação entre biomarcador e droga original;
* estabilidade;
* incertezas associadas.

---

# ⚠️ 14. Principais limitações da WBE

A interpretação dos resultados deve considerar:

### 🧪 Estabilidade

Biomarcadores podem sofrer degradação durante o transporte pela rede ou armazenamento.

### 👥 População

A população efetivamente atendida pode variar devido a turismo, deslocamentos e eventos.

### 🧬 Metabolismo

As taxas de excreção apresentam variabilidade.

### 💧 Vazão

Alterações no volume de esgoto influenciam as cargas calculadas.

### ⚗️ Efeito de matriz

Componentes da matriz podem alterar a resposta da espectrometria de massas.

### 🚨 Descarte direto

A presença de uma droga no esgoto nem sempre significa que ela foi consumida. Descartes podem gerar concentrações anormalmente elevadas.

---

# 📘 15. Glossário

| Termo                    | Definição                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------- |
| **WBE**                  | Wastewater-Based Epidemiology                                                          |
| **WES**                  | Wastewater and Environmental Surveillance                                              |
| **NPS**                  | New Psychoactive Substances                                                            |
| **Biomarcador**          | Composto utilizado como indicador de determinado processo, consumo ou exposição        |
| **Metabólito**           | Produto resultante da transformação de uma substância no organismo                     |
| **Afluente**             | Esgoto que entra em uma estação de tratamento                                          |
| **SPE**                  | Solid Phase Extraction                                                                 |
| **LC**                   | Liquid Chromatography                                                                  |
| **MS**                   | Mass Spectrometry                                                                      |
| **LC-MS/MS**             | Cromatografia Líquida acoplada à Espectrometria de Massas em Tandem                    |
| **LC-HRMS**              | Cromatografia Líquida acoplada à Espectrometria de Massas de Alta Resolução            |
| **MRM**                  | Multiple Reaction Monitoring                                                           |
| **QqQ**                  | Triplo quadrupolo                                                                      |
| **Orbitrap**             | Analisador de massas de alta resolução                                                 |
| **Q-TOF**                | Quadrupole Time-of-Flight                                                              |
| **Target analysis**      | Análise de compostos previamente definidos                                             |
| **Suspect screening**    | Busca de substâncias pertencentes a uma lista de suspeitos                             |
| **Non-target screening** | Investigação ampla sem uma lista restrita de alvos                                     |
| **LOD**                  | Limite de Detecção                                                                     |
| **LOQ**                  | Limite de Quantificação                                                                |
| **Efeito de matriz**     | Alteração da resposta analítica provocada por componentes da amostra                   |
| **Dumping**              | Entrada direta de substâncias no esgoto sem necessariamente resultar de consumo humano |

---

# 🧠 16. Prompts reutilizáveis

## 📌 Resumo estruturado

> Com base exclusivamente nas fontes fornecidas, produza um resumo estruturado sobre [TEMA]. Divida a resposta em conceito, fundamentos, metodologia, aplicações, vantagens, limitações e perspectivas. Indique as fontes utilizadas.

---

## 📌 Comparação de artigos

> Compare as fontes disponíveis sobre [TEMA]. Não faça apenas resumos individuais. Identifique consensos, divergências metodológicas, limitações e lacunas. Apresente o resultado em uma tabela e indique as fontes utilizadas.

---

## 📌 Análise crítica

> Identifique cinco limitações relacionadas a [TEMA]. Para cada uma, explique em qual etapa ocorre, como pode afetar os resultados, quais estratégias podem minimizar o problema e qual fonte sustenta a informação.

---

## 📌 Revisão ativa

> Com base exclusivamente nas fontes fornecidas, crie 10 perguntas sobre [TEMA] em ordem crescente de dificuldade. Não apresente inicialmente as respostas. Após minhas respostas, avalie cada item e explique meus erros utilizando as fontes.

---

## 📌 Identificação de lacunas

> Analise criticamente os documentos fornecidos e identifique cinco perguntas relevantes sobre [TEMA] que não podem ser respondidas adequadamente pelas fontes atuais. Para cada uma, explique qual informação adicional seria necessária.

---

## 📌 Controle de alucinação

> Responda exclusivamente com base nas fontes adicionadas. Caso alguma informação necessária não esteja disponível, informe explicitamente que não há evidência suficiente nas fontes fornecidas. Não utilize conhecimento externo para completar lacunas.

---

## 📌 Construção de mapa mental

> Organize os principais conceitos das fontes sobre [TEMA] em uma estrutura hierárquica adequada para construção de um mapa mental. Mostre também as relações entre os conceitos.

---

# 💡 17. Principais aprendizados

Este projeto demonstrou que utilizar Inteligência Artificial para aprendizagem vai muito além de formular uma pergunta e aceitar a resposta gerada.

Três elementos mostraram-se fundamentais:

### 1. Curadoria

A qualidade das fontes determina o universo de conhecimento disponível para a ferramenta.

### 2. Engenharia de prompts

Perguntas específicas, estruturadas e orientadas por objetivos produzem resultados mais úteis do que comandos genéricos.

### 3. Validação

Mesmo quando uma resposta parece tecnicamente correta, é necessário verificar se ela está efetivamente sustentada pelas fontes.

O problema encontrado durante a importação dos artigos também revelou um quarto elemento:

### 4. Verificação da ingestão das fontes

Antes de concluir que uma IA “não sabe” determinado conteúdo, é necessário confirmar se o documento realmente foi disponibilizado e processado corretamente.

---

# 🏆 18. Conclusão

O NotebookLM mostrou-se uma ferramenta útil para transformar um conjunto de documentos científicos em um ambiente interativo de aprendizagem.

Ao longo do projeto, a ferramenta foi utilizada para:

* resumir;
* comparar;
* questionar;
* organizar;
* identificar limitações;
* encontrar lacunas;
* relacionar conceitos;
* apoiar revisões.

O principal aprendizado, entretanto, não foi simplesmente obter respostas sobre WBE.

O processo mostrou que **uma boa utilização da IA exige fontes adequadas, prompts bem construídos e validação crítica dos resultados**.

A experiência de identificar que algumas fontes haviam sido incorretamente processadas foi particularmente relevante, pois demonstrou na prática que problemas atribuídos inicialmente ao modelo ou ao prompt podem estar relacionados à própria base documental.

> **A IA pode acelerar a aprendizagem, mas a qualidade do conhecimento produzido continua dependendo da curadoria, da validação e do pensamento crítico do usuário.**

---

# 🛠️ 19. Tecnologias utilizadas

* 🧠 **NotebookLM**
* 🤖 **Inteligência Artificial Generativa**
* ✍️ **Engenharia de Prompts**
* 🔬 **Literatura científica**
* 🐙 **GitHub**
* 📝 **Markdown**

---

# 📸 20. Evidências do projeto

Nesta seção são apresentados registros do processo de construção, experimentação e refinamento realizado no NotebookLM.

## 📚 Fontes utilizadas no caderno

As fontes científicas selecionadas foram adicionadas ao NotebookLM para fundamentar as respostas e permitir a comparação entre diferentes abordagens da Epidemiologia Baseada em Esgoto.

![Fontes utilizadas no NotebookLM](images/fontes-notebooklm.png)

---

## ⚗️ Comparação LC-MS/MS × LC-HRMS

Um dos prompts utilizados buscou comparar as principais características das técnicas LC-MS/MS e LC-HRMS aplicadas ao monitoramento de drogas e Novas Substâncias Psicoativas em águas residuárias.

![Comparação LC-MS/MS e LC-HRMS](images/comparacao-lcms-hrms.png)

---

## ⚠️ Identificação de limitações metodológicas

Também foi solicitado ao NotebookLM que identificasse limitações metodológicas da WBE aplicada ao monitoramento de drogas, relacionando cada problema à etapa em que ocorre, seu impacto sobre os resultados e possíveis estratégias de mitigação.

![Limitações metodológicas identificadas](images/limitacoes-wbe.png)

---

# 📂 21. Estrutura do repositório

```text
miniguia-wbe-notebooklm/
│
├── README.md
│
└── images/
    ├── fontes-notebooklm.png
    ├── comparacao-lcms-hrms.png
    └── limitacoes-wbe.png

# 📂 21. Estrutura do repositório

```text
miniguia-wbe-notebooklm/
│
├── README.md
│
└── images/
    ├── fontes-notebooklm.png
    ├── comparacao-lcms-hrms.png
    └── limitacoes-wbe.png
```

---

# ✅ 22. Requisitos do desafio

* [x] Contexto e objetivos
* [x] Definição do tema de estudo
* [x] Curadoria de 3 a 5 fontes
* [x] Utilização do NotebookLM
* [x] Engenharia de prompts
* [x] Variações e refinamento dos prompts
* [x] Registro das dificuldades encontradas
* [x] Troubleshooting
* [x] Resumos estruturados
* [x] Glossário
* [x] Prompts reutilizáveis
* [x] Miniguia de estudo
* [x] Reflexão sobre o uso crítico da IA
* [ ] Adicionar capturas de tela ao repositório

---

# 👩‍🔬 Autora

**Bruna Ramos de Souza Gomes**

Projeto desenvolvido como parte de um desafio de projeto da **DIO**, utilizando o NotebookLM como ferramenta de aprendizagem ativa e organização do conhecimento.

---

⭐ **Se este projeto foi útil para você, considere deixar uma estrela no repositório!**
