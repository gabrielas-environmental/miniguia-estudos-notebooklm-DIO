# 🌿 Miniguia de Estudos: Estratégias de Descarbonização em Empresas de Tecnologia

[![NotebookLM](https://img.shields.io/badge/NotebookLM-Google-4285F4?logo=google&logoColor=white)](https://notebooklm.google.com/)
[![Status](https://img.shields.io/badge/Status-Concluído-success)]()
[![Fontes](https://img.shields.io/badge/Fontes-116+-blue)]()

> **Projeto de Benchmarking Estratégico utilizando IA Generativa (NotebookLM)**  
> Análise da transição climática de empresas de tecnologia frente ao paradoxo da explosão de demanda energética da IA versus metas Net-Zero

---

## 📑 Índice

- [Contexto e Objetivos](#-1-contexto-e-objetivos)
- [Curadoria de Fontes](#-2-curadoria-de-fontes)
- [Engenharia de Prompts](#-3-engenharia-de-prompts-e-cicatrizes)
- [Miniguia de Estudo](#-4-miniguia-de-estudo)
  - [Glossário](#-glossário)
  - [Os Pilares da Descarbonização](#-os-pilares-do-plano-de-descarbonização)
- [Prompts Reutilizáveis](#-5-prompts-reutilizáveis-toolbox)
- [Conclusões](#-6-conclusões-e-aprendizados)

---

## 🎯 1. Contexto e Objetivos

### 🌍 O Cenário

Como **especialista ambiental sênior** em uma empresa de tecnologia, lidero o desenvolvimento do nosso plano de descarbonização corporativa. Este projeto nasceu da necessidade de realizar um **benchmarking estratégico robusto** para entender como gigantes globais (Amazon, Google, Microsoft, Salesforce, Accenture, TSMC, etc.) estão navegando no assunto.

---

### 🎯 Objetivos do Estudo

<table>
<tr>
<td width="50%">

#### 🔍 **Benchmarking Competitivo**
Mapear estratégias de descarbonização de líderes globais para identificar padrões replicáveis

</td>
<td width="50%">

#### 📊 **Análise por Escopo**
Diferenciar abordagens táticas para Escopo 1, 2 e 3 no contexto tech

</td>
</tr>
<tr>
<td width="50%">

#### 🤝 **Engajamento de Fornecedores**
Entender práticas de gestão de Escopo 3 (70-90% das emissões)

</td>
<td width="50%">

#### 💡 **Framework Aplicável**
Traduzir insights em roadmap para tomada de decisão estratégica

</td>
</tr>
</table>

---

### 🎬 Resultado Esperado

Construção de um framework prático de descarbonização, com foco em tomada de decisão estratégica e priorização de iniciativas com maior impacto.

---

## 📚 2. Curadoria de Fontes

> **116 fontes abertas** processadas via NotebookLM

### 🌟 Fontes-Chave (Highlights)

<table>
<thead>
<tr>
<th width="30%">Fonte</th>
<th width="20%">Empresa</th>
<th width="50%">Foco da Análise</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://sustainability.aboutamazon.com/2024-amazon-sustainability-report.pdf">📄 Sustainability Report 2024</a></td>
<td><strong>Amazon</strong></td>
<td>🚚 Logística verde, frota elétrica (100K+ EVs), estratégia RECs anuais, maior comprador global de energia renovável (30+ GW)</td>
</tr>
<tr>
<td><a href="https://sustainability.google/google-2025-environmental-report/">📄 Environmental Report 2025</a></td>
<td><strong>Google</strong></td>
<td>⚡ Padrão 24/7 CFE (64% alcançado), impacto da IA no consumo energético, PUE 1.10 (líder do setor)</td>
</tr>
<tr>
<td><a href="https://www.accenture.com/content/dam/accenture/final/accenture-com/document/Climate-Transition-Plan.pdf">📄 Climate Transition Plan</a></td>
<td><strong>Accenture</strong></td>
<td>💼 Consultoria, precificação interna de carbono, modelo de governança ESG para empresas de serviços</td>
</tr>
<tr>
<td><a href="https://sciencebasedtargets.org/">📄 Corporate Net-Zero Standard</a></td>
<td><strong>SBTi</strong></td>
<td>📐 Validação científica de metas, padrão v2.0 (2024), requisitos para Net-Zero real (90% redução + 10% CDR)</td>
</tr>
<tr>
<td><a href="https://esg.tsmc.com/en-US">📄 Sustainability Page</a></td>
<td><strong>TSMC</strong></td>
<td>🔬 Descarbonização na fabricação de semicondutores, subsídios para fornecedores (NT$ 84M), redução de F-GHGs</td>
</tr>
<tr>
<td><a href="https://www.salesforce.com/company/sustainability/">📄 Sustainability Hub</a></td>
<td><strong>Salesforce</strong></td>
<td>☁️ Net-Zero Cloud (plataforma ESG), anexos contratuais sustentáveis, engajamento de 60% dos fornecedores</td>
</tr>
</tbody>
</table>

---

## 🧠 3. Engenharia de Prompts e "Cicatrizes"

> **"Cicatrizes"** = Aprendizados através de iterações, erros e refinamentos.

---

### 🎯 Principais Desafios e Soluções

#### 🔴 **Desafio 1: Alucinação vs. Precisão**

<table>
<tr>
<td width="50%">

**❌ Problema Inicial**

Prompt genérico gerou resposta superficial:

```
"Quais são as principais estratégias 
de descarbonização das empresas?"
```

**Resultado:** Respostas vagas e muito amplas.

</td>
<td width="50%">

**✅ Solução Aplicada**

Prompt refinado com contexto de especialista:

```
"Atue como Consultor ESG. Analise as fontes e
DIFERENCIE as estratégias das empresas para descarbonização
nos diferentes escopos de emissão, considere também
as diferenças de abordagem.
Quais riscos de greenwashing em cada uma?"
```

**Resultado:** Respostas mais precisas e divididas por escopo. A IA também conseguiu identificar que o Google busca uma estratégia de descarbonização de escopo 2 de "correspondência horária", enquanto a Amazon foca em "volume anual", uma distinção técnica crucial por exemplo.

</td>
</tr>
</table>

---

#### 🔴 **Desafio 2: Confusão Conceitual**

<table>
<tr>
<td width="50%">

**❌ Problema Inicial**

IA confundiu "Carbon Neutral" com "Net Zero"

```
Resposta: "A empresa X atingiu net-zero através 
da compra de offsets de carbono"
```

**Impacto:** Risco de erro estratégico ao comunicar metas corporativas

</td>
<td width="50%">

**✅ Solução Aplicada**

Prompt com âncora científica:

```
"Ignore definições de marketing. 
Use ESTRITAMENTE o padrão SBTi 2.0. 
Separe:
1. Redução absoluta (90-95%)
2. Remoção de carbono (5-10%)
3. Compensação (NÃO aceito)"
```

**Resultado:** Clareza total na diferenciação

</td>
</tr>
</table>

**💡 Lição:** Para dados ESG, a IA precisa de "bases conceituais rígidas" para evitar jargões de marketing

---

### 🔑 Principais Aprendizados

```
✅ Prompts genéricos → respostas superficiais
✅ Contextualização → aumenta a qualidade das respostas
✅ Iteração é essencial para insights estratégicos
✅ IA é ferramenta de refinamento, não resposta única
✅ Ancorar em padrões científicos (SBTi, GHG Protocol)
```

---

## 📖 4. Miniguia de Estudo

### 📚 Glossário

<details>
<summary><strong>🎯 Metas e Padrões Climáticos</strong></summary>

#### **Net Zero (Emissões Líquidas Zero)**
- **Definição:** Equilíbrio entre GEE emitidos e removidos da atmosfera
- **Padrão SBTi:** Redução de **90-95% absoluta** + **5-10% remoções duráveis**
- **Exemplo:** Microsoft net-zero 2030 (incluindo emissões históricas desde 1975)
- **≠ Carbon Neutral:** Net-Zero exige redução profunda, não apenas compensação

#### **Carbon Neutral (Neutralidade de Carbono)**
- **Definição:** Compensação via créditos de carbono (menos rigoroso)
- **Diferença:** Permite **50% redução + 50% compensação**
- **Crítica:** Alto risco de greenwashing

#### **SBTi (Science Based Targets initiative)**
- **Função:** Valida metas corporativas alinhadas ao limite de **1,5°C**
- **Padrão Net-Zero V2.0 (2024):** Mais rigoroso, exige planos de transição públicos
- **Exemplo:** 60% dos fornecedores Salesforce devem ter meta SBTi

#### **GHG Protocol**
- **Função:** Padrão internacional de contabilidade de emissões
- **Divisão:** Escopos 1, 2 e 3
- **Adoção:** Usado por 92% das Fortune 500

</details>

<details>
<summary><strong>🏭 Escopos de Emissões</strong></summary>

#### **Escopo 1 (Emissões Diretas)**
- **Fontes:** Frotas, geradores, processos industriais, gases refrigerantes
- **% em Tech:** 5-10% do total
- **Exemplo:** Diesel para geradores de backup, vazamentos de F-gases

#### **Escopo 2 (Energia Comprada)**
- **Fontes:** Eletricidade, aquecimento, refrigeração
- **Métodos:**
  - *Market-Based:* Baseado em contratos (RECs, PPAs)
  - *Location-Based:* Média da rede elétrica local
- **% em Tech:** 10-20% do total

#### **Escopo 3 (Cadeia de Valor)**
- **Fontes:** Fornecedores (45%), hardware (25%), viagens (8%), commuting (5%)
- **% em Tech:** **70-90% do total** ← Maior desafio
- **Desafio:** Fora do controle direto da empresa

**Distribuição Típica em Empresas de Software:**
```
┌────────────────────────────────────────┐
│ ESCOPO 1 (Diretas)              5%     │
│ ESCOPO 2 (Energia)              15%    │
│ ESCOPO 3 (Cadeia)               80%    │
│   ├─ Cloud/SaaS                 45%    │
│   ├─ Hardware                   25%    │
│   ├─ Viagens                     8%    │
│   └─ Outros                      2%    │
└────────────────────────────────────────┘
```

</details>

<details>
<summary><strong>⚡ Estratégias de Energia</strong></summary>

#### **24/7 Carbon-Free Energy (CFE)**
- **Definição:** Correspondência **horária** entre consumo e geração limpa na mesma rede
- **Diferença vs. RECs:** Elimina uso de fósseis em horários sem sol/vento
- **Líderes:** Google (64% em 2023), Microsoft (meta 2030)
- **Tecnologias:** Solar + Eólica + Nuclear SMR + Baterias

#### **RECs (Renewable Energy Certificates)**
- **Definição:** 1 REC = 1 MWh de energia limpa gerada (compensação anual)
- **Modelo:** Pode comprar REC do Texas e usar carvão em Iowa à noite
- **Crítica:** Não garante limpeza no momento do uso (risco de greenwashing)
- **Uso:** Amazon, Meta (modelo tradicional)

#### **PPA (Power Purchase Agreement)**
- **Definição:** Contrato de compra direta de energia limpa (10-15 anos)
- **Vantagem:** Financia novos projetos renováveis (additionality)
- **Exemplo:** Amazon - maior comprador global (PPAs para 30+ GW)

#### **PUE (Power Usage Effectiveness)**
- **Fórmula:** Energia Total da Instalação / Energia de TI
- **Meta:** Próximo de 1.0 (100% eficiente)
- **Benchmarks:**
  - 🥇 Google: 1.10 (líder mundial)
  - 📊 Média: 1.55-1.67

</details>

<details>
<summary><strong>🌳 Tecnologias de Remoção</strong></summary>

#### **CDR (Carbon Dioxide Removal)**
- **Definição:** Extração física de CO₂ **já na atmosfera** + armazenamento permanente
- **Durabilidade:** 1.000-10.000+ anos (geológico)
- **Tecnologias:** DAC, BECCS, biochar, mineralização
- **≠ Offsets:** CDR remove, offset evita emissão futura

#### **DAC (Direct Air Capture)**
- **Processo:** Ventiladores + filtros químicos capturam CO₂ do ar → compressão → injeção geológica
- **Custo Atual:** US$ 600-1.000/tCO₂ (meta 2030: US$ 200-300)
- **Projeto Destaque:** Climeworks Mammoth (Islândia) - 36.000 tCO₂/ano
- **Energia:** 1,5-2,5 MWh/tCO₂ (deve ser renovável!)

#### **BECCS (Bioenergia + Captura)**
- **Processo:** Biomassa → combustão → captura CO₂ chaminé → subsolo
- **Vantagem:** Remoção líquida + geração de energia limpa
- **Custo:** US$ 100-300/tCO₂

#### **Créditos de Carbono (Offsets)**
- **Tipos:**
  - *Evasão:* Previne emissões futuras (ex: proteger florestas) ❌ **NÃO aceito SBTi**
  - *Remoção:* Extrai CO₂ existente (ex: DAC) ✅ **Aceito SBTi**
- **Crítica:** Mercado voluntário com problemas de integridade

#### **Frontier Coalition**
- **Membros:** Alphabet, Meta, Shopify, Stripe, McKinsey
- **Compromisso:** US$ 1 bilhão em CDR até 2030
- **Objetivo:** Criar demanda de escala para reduzir custo de tecnologias

</details>

---

### 📑 Os Pilares do Plano de Descarbonização

> Framework estratégico baseado em análise de 18 empresas líderes globais

```
                    ESTRATÉGIA NET-ZERO
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
   ┌────▼────┐          ┌─────▼─────┐         ┌─────▼─────┐
   │ PILAR 1 │          │  PILAR 2  │         │  PILAR 3  │
   │ Medição │          │  Energia  │         │  Cadeia   │
   │ e Metas │          │   Limpa   │         │ de Valor  │
   └─────────┘          └───────────┘         └───────────┘
       0%                     15%                  70%
   (Habilita)            (Quick Win)          (Maior Impacto)
        
   ┌─────────┐          ┌───────────┐
   │ PILAR 4 │          │  PILAR 5  │
   │ Green   │          │ Remoção   │
   │   IT    │          │  de CO₂   │
   └─────────┘          └───────────┘
       10%                    5%
   (ROI Rápido)          (Compliance)
```

---

<details>
<summary><h3>🎯 PILAR 1: Medição e Metas Baseadas na Ciência</h3></summary>

#### **Essência**
> *"Não se pode gerenciar o que não se mede"*

---

#### **📊 Inventário GHG Protocol**

**Distribuição Típica (Empresas de Tech):**
- **Escopo 1** (5-10%): Frotas, geradores, F-gases
- **Escopo 2** (10-20%): Eletricidade, HVAC
- **Escopo 3** (70-90%): Cloud (45%), Hardware (25%), Viagens (8%)

---

#### **🎯 Metas SBTi**

| Meta | Prazo | Redução Exigida |
|------|-------|-----------------|
| **Near-Term** | 2030-2035 | -X% absoluto (todos escopos) |
| **Net-Zero** | 2040-2050 | -90-95% + 5-10% CDR |

**Benchmarks:**

| Empresa | Meta Net-Zero | Status | Destaque |
|---------|---------------|--------|----------|
| **Microsoft** | 2030 | ✅ Validado | Inclui emissões desde 1975 |
| **Google** | 2030 | ✅ Validado | 24/7 CFE como pilar |
| **Amazon** | 2040 | ✅ Validado | Maior comprador de PPAs |
| **Apple** | 2030 | ✅ Validado | Cadeia 100% neutra |

---

#### **⚙️ Ferramentas Recomendadas**

- 🟢 **Salesforce Net-Zero Cloud** - Plataforma integrada ESG
- 🔵 **SAP Sustainability Control Tower** - Para empresas SAP
- 🟠 **Microsoft Sustainability Manager** - Integrado Azure
- 🟣 **Watershed** - Especialista em Escopo 3
- 🔴 **Persefoni** - Enterprise carbon accounting

---

#### **💰 Investimento**

| Item | Ano 1 | Recorrente |
|------|-------|------------|
| Consultoria inventário | R$ 150-300K | - |
| Software gestão | R$ 80-200K | R$ 80-200K/ano |
| Auditoria verificação | R$ 10-100K | R$ 10-100K/ano |
| Submissão SBTi | US$ 9,5-25K | - |
| **TOTAL** | **R$ 500-800K** | **R$ 150K/ano** |

**Prazo:** 12 meses para inventário completo + meta validada

</details>

---

<details>
<summary><h3>⚡ PILAR 2: Transição para Energia Limpa 24/7</h3></summary>

#### **Essência**
> *"A energia mais limpa é aquela que não precisa ser gerada"*

---

#### **🔄 Evolução das Estratégias**

```
GERAÇÃO 1 (2010-2018)    GERAÇÃO 2 (2018-2024)    GERAÇÃO 3 (2024+)
──────────────────────────────────────────────────────────────────
    RECs Anuais      →      PPAs Físicos      →     24/7 CFE
   (Compensação)           (Additionality)        (Zero Fósseis)
                                                  
❌ Crítica:             ✅ Melhor:              🏆 Padrão Ouro:
"Greenwashing"           Financia novos             Elimina 100%
 Não elimina             projetos                   dos fósseis
 fósseis à noite         renováveis                 24/7
```

---

#### **🌟 Modelo 24/7 CFE**

**Definição:** Correspondência **horária** entre consumo e geração limpa na mesma rede

**Exemplo Real - Data Center Google (Iowa):**

| Métrica | RECs Anuais (Antigo) | 24/7 CFE (Novo) |
|---------|---------------------|-----------------|
| **Energia comprada** | 500 GWh solar do Texas | Solar + Eólica + Nuclear local |
| **Operação** | Data center 24/7 | Data center 24/7 |
| **Realidade noite** | 100% carvão da rede Iowa | Eólica + Nuclear |
| **CFE Score** | 35% | 64% (meta: 100% em 2030) |

</details>

---

<details>
<summary><h3>🔗 PILAR 3: Engajamento da Cadeia de Valor (Escopo 3)</h3></summary>

#### **Essência**
> *"Sua cadeia de suprimentos é sua pegada de carbono"*

**Contexto:** Para empresas de software, **70-90% das emissões** vêm de fornecedores

---

#### **📊 Anatomia do Escopo 3 (Tech)**

```
ESCOPO 3 UPSTREAM (86%)              ESCOPO 3 DOWNSTREAM (6%)
──────────────────────────────       ─────────────────────────
                                     
📦 Cat.1: Bens/Serviços       45%    🖥️ Cat.11: Uso Produtos  5%
   ├─ Cloud (AWS, Azure, GCP)           ├─ Software em servers
   ├─ Software licenses                 └─ Consumo energia cliente
   └─ Consultorias                   
                                     ♻️ Cat.12: Fim de Vida  1%
🏗️ Cat.2: Bens Capital        25%       └─ Descarte hardware
   ├─ Laptops, desktops              
   ├─ Servidores                     
   └─ Móveis                         
                                     
✈️ Cat.6: Viagens              8%     
🚗 Cat.7: Commuting            5%     
🚚 Cat.4: Logística            3%     
```

</details>

---

<details>
<summary><h3>💻 PILAR 4: Eficiência Digital (Green Software & IT)</h3></summary>

#### **Essência**
> *"O código mais verde é o código que não precisa rodar"*

---

#### **🌐 Impacto da Indústria de Software**

```
📊 PEGADA DE CARBONO GLOBAL DA TI (2024)

Total: ~1,5 bilhão tCO₂e/ano (3-4% das emissões globais)

Distribuição:
├─ 📱 Dispositivos usuário           30%
├─ 🌐 Redes (internet, telecom)      25%
├─ 🖥️ Data centers                   20%
├─ 🏭 Manufatura hardware            20%
└─ ♻️ E-waste                        5%

Crescimento: +12% a/a (driver: IA generativa)
Projeção 2030: 2,3-2,8 bilhões tCO₂e (sem mitigação)
```

**Paradoxo da IA:**
- **GPT-3 training:** 1.287 MWh (= 5 carros em vida útil)
- **ChatGPT query:** 10x mais energia que busca Google

</details>

---

## 🛠️ 5. Sugestão de Prompts Reutilizáveis

> Biblioteca com 6 categorias de prompts para pesquisa no NotebookLM

---

<details>
<summary><strong>📊 Categoria 1: Benchmarking Estratégico</strong></summary>

### Prompt Base

```
Analise as estratégias de [TEMA ESPECÍFICO] das empresas [LISTA DE EMPRESAS]. 
Compare as abordagens em termos de:

1. Investimento quantificado (valores em US$)
2. Metas quantitativas e prazos
3. Tecnologias específicas adotadas
4. Governança e estrutura organizacional
5. Resultados mensuráveis já alcançados

Forneça uma tabela comparativa e identifique a abordagem mais replicável 
para uma empresa de [PORTE] no setor de [SETOR].
```

**Variáveis Personalizáveis:**
- `[TEMA ESPECÍFICO]`: energia renovável, engajamento de fornecedores, Green IT
- `[LISTA DE EMPRESAS]`: Amazon, Microsoft, Google, Meta, Apple, TSMC
- `[PORTE]`: pequeno (até 500), médio (500-5000), grande (5000+)
- `[SETOR]`: software B2B, cloud computing, hardware, consultoria

</details>

<details>
<summary><strong>💰 Categoria 2: Análise de Viabilidade</strong></summary>

### Prompt Base

```
Considerando uma empresa de software com as seguintes características:
- Receita anual: [VALOR]
- Número de funcionários: [NÚMERO]
- Principais emissões: [ESCOPO DOMINANTE]
- Orçamento ESG: [% DA RECEITA]
- Localização: [PAÍS/REGIÃO]

Analise a viabilidade de implementar [ESTRATÉGIA ESPECÍFICA] baseando-se 
nos casos de sucesso de [EMPRESAS BENCHMARK]. Inclua:

1. Investimento inicial estimado (CAPEX)
2. Custos operacionais anuais (OPEX)
3. ROI esperado e prazo de payback
4. Economia em emissões (tCO₂e/ano)
5. Barreiras técnicas e regulatórias
6. Sequenciamento de implementação (roadmap de 3 anos)
7. Riscos e estratégias de mitigação
```

</details>

<details>
<summary><strong>🔬 Categoria 3: Deep Dive Técnico</strong></summary>

### Prompt Base

```
Explique em detalhes técnicos como [EMPRESA X] implementou [TECNOLOGIA/PROCESSO Y]. 
Estruture a resposta em:

1. Contexto e Motivação
2. Arquitetura Técnica
3. Fornecedores e Parceiros Envolvidos
4. Processo de Implementação
5. Métricas de Sucesso
6. Lições Aprendidas

Use apenas dados das fontes primárias carregadas e cite as referências 
específicas (nome do documento e página/seção).
```

</details>

<details>
<summary><strong>📈 Categoria 4: Síntese Executiva</strong></summary>

### Prompt Base

```
Crie um resumo executivo de 1 página sobre [TEMA] para apresentar ao 
[STAKEHOLDER - ex: CEO, Board, Investidores]. O resumo deve conter:

1. Contexto (2 frases)
2. Dados-Chave (3-5 bullets)
3. Benchmark (tabela 3x3)
4. Recomendação (3 ações priorizadas)
5. ROI Esperado

Use linguagem de negócios, evite jargões técnicos, foque em riscos e oportunidades.
```

</details>

<details>
<summary><strong>🔄 Categoria 5: Troubleshooting de Conceitos</strong></summary>

### Prompt Base

```
Explique a diferença entre [CONCEITO A] e [CONCEITO B] no contexto de 
descarbonização corporativa. Estruture a resposta em:

1. Definições Técnicas (segundo [PADRÃO])
2. Tabela Comparativa Lado a Lado
3. Exemplos Reais
4. Árvore de Decisão
5. Implicações para Reporte

Cite as seções específicas dos padrões mencionados.
```

**Pares de Conceitos Úteis:**
- Carbon Neutral vs. Net-Zero
- RECs vs. 24/7 CFE
- Offsets (Evasão) vs. CDR (Remoção)

</details>

<details>
<summary><strong>🤝 Categoria 6: Análise de Fornecedores</strong></summary>

### Prompt Base

```
Analise as melhores práticas de engajamento de fornecedores (Escopo 3) 
das empresas [LISTA]. Foque em:

1. Cláusulas Contratuais
2. Exigências Quantitativas
3. Ferramentas Fornecidas
4. Critérios de Seleção
5. Enforcement
6. Resultados Quantificados

Crie um checklist acionável (formato checkbox) para implementar na minha empresa.
```

</details>

---

## 📊 6. Conclusões e Aprendizados

A jornada de construção deste notebookLM mostrou que a sustentabilidade corporativa no setor de tecnologia é um desafio complexo de engenharia e governança. A Inteligência Artificial atua como uma alavanca de produtividade: O uso do NotebookLM permitiu sintetizar 116 fontes técnicas em uma fração do tempo infinitamente menor que uma leitura manual exigiria. O maior aprendizado aqui foi que a IA atua como um "estagiário", excelente para organizar e traduzir os fatos, mas o pensamento crítico e a curadoria minha como especialista são o que transformam dados brutos em planos de ação viáveis. Sem o refinamento dos prompts, as respostas seriam superficiais.

**Alguns aprendizados:**
- Começar com poucas fontes (20-30) e expandir gradualmente
- Evitar prompts genéricos sem contexto
- Refinar antes as ferramentas do estúdio antes de pedir para gerar algum dos itens para não ficar muito genérico

---

## 🔗 Links Úteis

### Padrões e Frameworks
- [Science Based Targets (SBTi)](https://sciencebasedtargets.org/) - Validação de metas
- [GHG Protocol](https://ghgprotocol.org/) - Contabilidade de emissões
- [CDP (Carbon Disclosure Project)](https://www.cdp.net/) - Reporting climático
- [CSRD (EU Sustainability Directive)](https://finance.ec.europa.eu/capital-markets-union-and-financial-markets/company-reporting-and-auditing/company-reporting/corporate-sustainability-reporting_en) - Regulação EU

### Ferramentas e Tecnologias
- [Green Software Foundation](https://greensoftware.foundation/) - Desenvolvimento sustentável, Certificação e conteúdos sobre Green IT
- [Cloud Carbon Footprint](https://www.cloudcarbonfootprint.org/) - Open-source
- [ElectricityMap](https://app.electricitymaps.com/) - Intensidade de carbono em tempo real
- [WattTime API](https://www.watttime.org/) - Carbon-aware computing

### Comunidades e Educação
- [Climate Action Tech](https://climateaction.tech/) - Comunidade global
- [Work on Climate](https://workonclimate.org/) - Network & jobs
- [Terra.do](https://www.terra.do/)

---

## 👤 Autora

**Gabriela Simões**  
Especialista Ambiental Sênior | Climate Tech Enthusiast

📧 Email: gabrielas.simoesl@outlook.com  
💼 LinkedIn: [linkedin.com/in/gabriela-simões](https://linkedin.com/in/gabriela-simões)  
🐙 GitHub: [github.com/gabrielas-environmental](https://github.com/gabrielas-environmental)

---

## 🙏 Agradecimentos

- **DIO (Digital Innovation One)** pelo desafio estruturado e incentivo à curadoria assistida por IA
- **Google NotebookLM** pela plataforma robusta de análise de documentos

---

<div align="center">

💚 **Construído com dedicação para acelerar a transição climática corporativa** 🌍

*Última atualização: Março 2026*

</div>
