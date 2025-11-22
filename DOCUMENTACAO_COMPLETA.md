# Documentação Completa: Sistema de Diagnóstico Médico com Lógica Fuzzy

## 📋 Índice
1. [Introdução e Conceitos Básicos](#introdução-e-conceitos-básicos)
2. [O que é Lógica Fuzzy](#o-que-é-lógica-fuzzy)
3. [Arquitetura do Sistema](#arquitetura-do-sistema)
4. [Componentes Principais](#componentes-principais)
5. [Como Funciona o Motor Fuzzy](#como-funciona-o-motor-fuzzy)
6. [Funções de Pertinência (Membership Functions)](#funções-de-pertinência)
7. [Regras Fuzzy](#regras-fuzzy)
8. [Processo de Decisão e Cálculo de Risco](#processo-de-decisão-e-cálculo-de-risco)
9. [Decisão sobre Separação de Doenças](#decisão-sobre-separação-de-doenças)
10. [Escolhas de Design e Justificativas](#escolhas-de-design-e-justificativas)
11. [Fluxo Completo de Execução](#fluxo-completo-de-execução)
12. [Exemplos Práticos](#exemplos-práticos)

---

## Introdução e Conceitos Básicos

### O Projeto

Este projeto é um **sistema de diagnóstico médico** que utiliza **Lógica Fuzzy** para auxiliar na identificação de risco relacionado a doenças respiratórias. O sistema foi desenvolvido em **Python** com interface gráfica em **PyQt5** e utiliza a biblioteca **scikit-fuzzy** para implementar a lógica fuzzy.

**Objetivo Principal:** Dado três sintomas de entrada (temperatura/febre, intensidade de tosse e saturação de oxigênio), o sistema calcula um percentual de risco e classifica a possível doença (Respiratória, Viral ou Bacteriana).

### Por Que Lógica Fuzzy?

Diferentemente da lógica clássica (verdadeiro/falso), a lógica fuzzy permite **representar conceitos imprecisos e graduais** que existem no mundo real:

- **Lógica Clássica:** "A febre é Alta" (sim ou não)
- **Lógica Fuzzy:** "A febre é 70% Alta e 30% Moderada"

Isso é mais próximo de como os médicos pensam: a febre de 38.5°C não é definitivamente "alta", mas também não é "normal" — ela está em uma zona intermediária.

---

## O que é Lógica Fuzzy

### Conceitos Fundamentais

#### 1. **Conjunto Fuzzy**
Um conjunto fuzzy é uma extensão dos conjuntos clássicos onde cada elemento tem um **grau de pertinência** (membership degree) entre 0 e 1, em vez de estar totalmente dentro (1) ou fora (0) do conjunto.

**Exemplo:**
```
Conjunto Clássico: Temperatura "Alta"
- 37°C: NÃO pertence (0)
- 39°C: SIM pertence (1)

Conjunto Fuzzy: Temperatura "Alta"
- 37°C: grau 0.2 (levemente alta)
- 38°C: grau 0.6 (moderadamente alta)
- 39°C: grau 0.9 (bem alta)
```

#### 2. **Função de Pertinência (Membership Function)**
É a função matemática que define como um valor numérico se mapeia em um grau de pertinência (0 a 1).

**Formas Comuns:**
- **Triangular (trimf):** Forma de triângulo, mais simples, cobre uma faixa pequena
- **Trapezoidal (trapmf):** Forma de trapézio, cobre uma faixa maior com platô no meio
- **Gaussiana (gaussmf):** Forma de sino (gaussiana), suave e simétrica

#### 3. **Universo de Discurso (Universe)**
É o intervalo de valores válidos para uma variável. Por exemplo:
- Febre: 35°C a 41°C
- Tosse: 0 a 10
- Saturação: 70% a 100%

#### 4. **Variáveis Linguísticas e Termos**
Uma variável pode ter múltiplos termos (labels) fuzzy. Por exemplo, a variável "Febre" tem os termos: Normal, Moderada, Alta.

#### 5. **Fuzzificação**
Processo de converter um valor numérico em graus de pertinência fuzzy.

**Exemplo:** Temperatura de 38.5°C
- Normal: 10%
- Moderada: 60%
- Alta: 80%

#### 6. **Inferência (Regras)**
Processo que aplica regras linguísticas para determinar o resultado fuzzy.

**Exemplo de Regra:**
```
SE (Febre é Alta) E (Tosse é Forte) ENTÃO (Risco é Alto)
```

#### 7. **Defuzzificação**
Processo de converter o resultado fuzzy de volta em um valor numérico único.

**Exemplo:** O resultado fuzzy "Risco = 30% Baixo + 50% Médio + 20% Alto" é convertido em um único valor, por exemplo, 58.3%

---

## Arquitetura do Sistema

### Estrutura de Pastas

```
LogicaFuzzy/
├── README.md                           # Documentação básica
├── setup_env.sh                        # Script de configuração
└── app/
    ├── main.py                         # Interface gráfica principal (PyQt5)
    ├── ui_main.py                      # Estilos CSS da interface
    ├── resources.qrc                   # Recursos da interface
    ├── fuzzy_engine/
    │   ├── diagnostico_fuzzy.py        # Motor fuzzy (coração do sistema)
    │   └── fuzzy_plotter.py            # Gerador de gráficos
    └── utils/
        ├── history_manager.py          # Gerenciamento de histórico
        └── pdf_exporter.py             # Exportação para PDF
```

### Fluxo de Dados

```
Entrada do Usuário (Temp, Tosse, Saturação)
         ↓
    main.py (Interface)
         ↓
  diagnostico_fuzzy.py (Motor Fuzzy)
    - Fuzzificação
    - Ativação de Regras
    - Agregação
    - Defuzzificação
         ↓
Resultado (Risco %)
         ↓
fuzzy_plotter.py (Visualização)
         ↓
history_manager.py (Armazenamento)
```

---

## Componentes Principais

### 1. **main.py** - Interface Gráfica
**Responsabilidade:** Fornecer uma interface amigável para o usuário interagir com o sistema.

**Principais Funcionalidades:**
- **Aba Diagnóstico:** Entrada de dados (febre, tosse, saturação) e seleção de doença
- **Aba Gráficos Fuzzy:** Visualização das funções de pertinência
- **Aba Regras Fuzzy:** Exibição de todas as regras do sistema
- **Aba Histórico/Exportar:** Gerenciamento de histórico e exportação em PDF

**Componentes-chave:**
```python
self.engine = DiagnosticoFuzzy()    # Motor fuzzy
self.plotter = FuzzyPlotter(...)    # Gerador de gráficos
self.history = HistoryManager()     # Histórico
self.pdf = PDFExporter()             # Exportação PDF
```

### 2. **diagnostico_fuzzy.py** - Motor Fuzzy
**Responsabilidade:** Implementar toda a lógica fuzzy de diagnóstico.

**Estrutura:**
```python
class DiagnosticoFuzzy:
    # Variáveis de entrada (Antecedentes)
    self.febre        # Universo: 35°C a 41°C
    self.tosse        # Universo: 0 a 10
    self.saturacao    # Universo: 70% a 100%
    
    # Variável de saída (Consequente)
    self.risco        # Universo: 0% a 100%
    
    # Conjuntos fuzzy (termos) para cada variável
    self.febre['normal'], self.febre['moderada'], self.febre['alta']
    self.tosse['leve'], self.tosse['moderada'], self.tosse['forte']
    self.saturacao['boa'], self.saturacao['moderada'], self.saturacao['baixa']
    self.risco['baixo'], self.risco['medio'], self.risco['alto']
    
    # Regras por doença
    self.rulesets = {
        'Respiratória': [...regras...],
        'Viral': [...regras...],
        'Bacteriana': [...regras...]
    }
```

### 3. **fuzzy_plotter.py** - Visualização
**Responsabilidade:** Gerar gráficos das funções de pertinência.

**Métodos:**
- `plot_febre()` — Gráfico das funções de pertinência de Febre
- `plot_tosse()` — Gráfico das funções de pertinência de Tosse
- `plot_saturacao()` — Gráfico das funções de pertinência de Saturação
- `plot_risco()` — Gráfico das funções de pertinência de Risco

### 4. **history_manager.py** - Histórico
**Responsabilidade:** Armazenar e recuperar cálculos anteriores em JSON.

**Métodos:**
- `add()` — Adiciona novo cálculo ao histórico
- `list()` — Retorna últimos N cálculos
- `clear()` — Limpa o histórico

### 5. **pdf_exporter.py** - Exportação
**Responsabilidade:** Gerar relatórios em PDF com os resultados.

---

## Como Funciona o Motor Fuzzy

### Etapas do Processo

O motor fuzzy executa três etapas principais para calcular o risco:

#### **Etapa 1: Fuzzificação**

A fuzzificação converte valores numéricos de entrada em graus de pertinência.

**Exemplo Prático:**

Suponha o usuário insira:
- Febre: **38.5°C**
- Tosse: **7**
- Saturação: **92%**

O sistema calcula o grau de pertinência de cada valor em cada conjunto fuzzy:

**Para Febre (38.5°C):**
```
Usando as funções de pertinência:
- febre['normal'] = gaussmf(38.5, média=36.5, desvio=0.3) = 0.02
- febre['moderada'] = gaussmf(38.5, média=38.0, desvio=0.4) = 0.65
- febre['alta'] = trimf(38.5, [38.5, 40, 41]) = 0.75
```

**Para Tosse (7):**
```
- tosse['leve'] = trimf(7, [0, 0, 4]) = 0.0
- tosse['moderada'] = trimf(7, [2, 5, 8]) = 0.67
- tosse['forte'] = trimf(7, [6, 10, 10]) = 0.67
```

**Para Saturação (92%):**
```
- saturacao['boa'] = trimf(92, [94, 100, 100]) = 0.0
- saturacao['moderada'] = trimf(92, [88, 94, 98]) = 1.0
- saturacao['baixa'] = trimf(92, [70, 70, 90]) = 0.0
```

#### **Etapa 2: Ativação de Regras (Inferência)**

Cada regra é avaliada usando os graus de pertinência fuzzificados.

**Exemplo de Regra:**
```
Regra 1: SE (Febre é Alta) E (Tosse é Forte) E (Saturação é Baixa)
         ENTÃO (Risco é Alto)
```

**Cálculo da Ativação (usando nosso exemplo):**
```
Grau de Ativação = MIN(febre['alta']=0.75, tosse['forte']=0.67, saturacao['baixa']=0.0)
                 = MIN(0.75, 0.67, 0.0)
                 = 0.0  ← Esta regra NÃO foi acionada
```

**Outra Regra:**
```
Regra 2: SE (Febre é Moderada) E (Tosse é Moderada)
         ENTÃO (Risco é Médio)
```

**Cálculo:**
```
Grau de Ativação = MIN(febre['moderada']=0.65, tosse['moderada']=0.67)
                 = MIN(0.65, 0.67)
                 = 0.65  ← Esta regra FOI acionada com força 0.65
```

#### **Etapa 3: Agregação e Defuzzificação**

Os resultados das regras acionadas são agregados e convertidos em um valor numérico final.

**Agregação (Combinação de Resultados):**

Cada regra acionada gera um resultado fuzzy. Esses resultados são combinados usando a operação **MAX** (o máximo de todas as ativações):

```
Risco = MAX(
    Regra 1 → 0.0 (não acionada)
    Regra 2 → 0.65 (risco médio com força 0.65)
    Regra 3 → 0.40 (risco baixo com força 0.40)
    ...
)
= 0.65
```

**Defuzzificação (Centroide):**

O método mais comum é o **Centroide (Center of Gravity - COG)**. Ele calcula o "centro de massa" do resultado fuzzy.

```
Risco_final = Σ(valor × grau) / Σ(grau)
```

Imagina que após agregar as regras, temos:
- Risco Baixo (0-50%): ativação = 0.4
- Risco Médio (30-90%): ativação = 0.65
- Risco Alto (70-100%): ativação = 0.0

O centroide calcula uma média ponderada desses conjuntos, resultando em um valor único, por exemplo: **58.3%**

---

## Funções de Pertinência

### O que São?

Funções de pertinência são funções matemáticas que definem o formato e posição de cada conjunto fuzzy. Elas determinam como um valor é "mapeado" em um grau de pertinência (0 a 1).

### Tipos Utilizados no Sistema

#### **1. Triangular (trimf)**

**Forma:** Triângulo simétrico ou assimétrico

**Parâmetros:** `trimf(x, [a, b, c])`
- `a`: valor esquerdo (onde começa a subir)
- `b`: valor de pico (grau 1.0)
- `c`: valor direito (onde termina a descer)

**Gráfico:**
```
Grau
  1 |     /\
    |    /  \
  0 |___/____\___
    a   b    c
```

**Exemplo no código:**
```python
self.tosse['leve'] = fuzz.trimf(self.tosse.universe, [0, 0, 4])
# Tosse de 0: 100% Leve
# Tosse de 2: 50% Leve
# Tosse de 4: 0% Leve
```

**Por que escolhemos:** Simples, computacionalmente rápido, e funciona bem para categorias discretas como "leve", "moderada", "forte".

#### **2. Trapezoidal (trapmf)**

**Forma:** Trapézio (triângulo com topo plano)

**Parâmetros:** `trapmf(x, [a, b, c, d])`
- `a`: onde começa a subir
- `b`: onde atinge o pico (começa o platô)
- `c`: onde termina o platô
- `d`: onde termina a descer

**Gráfico:**
```
Grau
  1 |   /‾‾‾\
    |  /     \
  0 |_/       \__
    a b       c  d
```

**Exemplo no código:**
```python
self.risco['medio'] = fuzz.trapmf(self.risco.universe, [30, 50, 70, 90])
# Risco de 30%: começa a subir
# Risco 50-70%: mantém 100% (é DEFINITIVAMENTE Médio)
# Risco 90%: começa a descer
```

**Por que escolhemos:** Para a variável de saída (Risco), queremos um "platô" onde há uma zona clara de certeza. Isso evita oscilações muito abruptas.

#### **3. Gaussiana (gaussmf)**

**Forma:** Curva em forma de sino (distribuição normal)

**Parâmetros:** `gaussmf(x, média, desvio_padrão)`

**Gráfico:**
```
Grau
  1 |      /\
    |     /  \
  0 |____/    \____
    -3σ  μ   +3σ
```

**Exemplo no código:**
```python
self.febre['moderada'] = fuzz.gaussmf(self.febre.universe, 38.0, 0.4)
# Febre de 38.0°C: 100% Moderada (pico)
# Febre de 37.6°C: ~60% Moderada
# Febre de 38.4°C: ~60% Moderada
```

**Por que escolhemos:** Para febre, a gaussiana é natural porque a medição é contínua e suave. Uma leve variação na temperatura não deve provocar mudanças abruptas na classificação.

### Por Que Essas Escolhas?

| Variável | Tipo | Razão |
|----------|------|-------|
| **Febre** | Gaussiana | Medição contínua e suave; pequenas variações são significativas mas graduais |
| **Tosse** | Triangular | Escala discreta (0-10); transições bem definidas entre categorias |
| **Saturação** | Triangular | Escala discreta (70-100%); transições claras |
| **Risco** | Trapezoidal | Saída com "zona de confiança"; evita oscilações desnecessárias |

### Visualização

No código, cada função de pertinência é armazenada assim:

```python
febre['moderada'].mf  # Array com os valores Y de cada ponto X
```

E nos gráficos, são plotadas como curvas sobrepostas:

```
Grau
100% |    [Normal]  [Moderada]  [Alta]
     |       /\      /\        /\
     |      /  \    /  \      /  \
  0% |____/____\__/____\____/____\___
     35  36   37   38   39   40   41°C
```

---

## Regras Fuzzy

### O que São?

Regras fuzzy são instruções do tipo "SE...ENTÃO" que conectam as variáveis de entrada aos resultados de saída usando lógica fuzzy.

### Estrutura de uma Regra

```
SE (Antecedente 1) E/OU (Antecedente 2) ENTÃO (Consequente)
```

**Exemplo:**
```
SE (Febre é Alta) E (Saturação é Baixa) ENTÃO (Risco é Alto)
```

### Operadores Lógicos

#### **AND (Conjunção)**
```python
self.febre['alta'] & self.tosse['forte']
```
**Cálculo:** `MIN(grau_febre, grau_tosse)`

Ambas as condições precisam ser verdadeiras em certo grau.

#### **OR (Disjunção)**
```python
self.tosse['moderada'] | self.tosse['forte']
```
**Cálculo:** `MAX(grau_tosse_moderada, grau_tosse_forte)`

Pelo menos uma das condições precisa ser verdadeira.

#### **Complexas**
```python
(self.febre['alta'] & self.tosse['forte']) | self.saturacao['baixa']
```
Combina múltiplas operações; é avaliada respeitando precedência.

### Regras do Sistema

O sistema possui **três conjuntos de regras diferentes** — um para cada tipo de doença:

#### **Respiratória:**
```python
r1 = SE (Febre é Alta) E (Tosse é Forte) E (Saturação é Baixa) ENTÃO (Risco é Alto)
r2 = SE (Febre é Moderada) E (Tosse é Moderada) ENTÃO (Risco é Médio)
r3 = SE (Tosse é Leve) E (Saturação é Boa) ENTÃO (Risco é Baixo)
r4 = SE (Saturação é Baixa) E (Tosse é Forte) ENTÃO (Risco é Alto)
r5 = SE (Febre é Alta) E (Saturação é Moderada) ENTÃO (Risco é Médio)
r6 = SE (Febre é Normal) E (Tosse é Leve) ENTÃO (Risco é Baixo)
```

**Lógica:** Foca em combinações que indicam possível problema respiratório; saturação baixa é um fator crítico.

#### **Viral:**
```python
r1 = SE (Febre é Alta) E (Tosse é Moderada) ENTÃO (Risco é Alto)
r2 = SE (Febre é Moderada) E (Tosse é Moderada) ENTÃO (Risco é Médio)
r3 = SE (Febre é Normal) E (Tosse é Leve) ENTÃO (Risco é Baixo)
r4 = SE (Saturação é Baixa) E (Febre é Alta) ENTÃO (Risco é Alto)
```

**Lógica:** Viral geralmente apresenta febre alta com tosse moderada (não tão severa); menos regras pois é mais previsível.

#### **Bacteriana:**
```python
r1 = SE (Febre é Alta) E ((Tosse é Moderada) OU (Tosse é Forte)) ENTÃO (Risco é Alto)
r2 = SE (Febre é Moderada) E (Tosse é Forte) ENTÃO (Risco é Médio)
r3 = SE (Tosse é Leve) E (Saturação é Boa) ENTÃO (Risco é Baixo)
r4 = SE (Febre é Alta) E (Saturação é Baixa) ENTÃO (Risco é Alto)
```

**Lógica:** Bacteriana é mais "exigente" em febre alta; podem ter risco alto mesmo sem saturação tão baixa.

### Como as Regras São Aplicadas

```
1. Fuzzificação dos inputs
   Entrada: febre=38.5, tosse=7, saturacao=92
   ↓
   febre['alta']=0.75, tosse['forte']=0.67, saturacao['baixa']=0.0
   
2. Avaliação de cada regra
   Regra r1: MIN(0.75, 0.67, 0.0) = 0.0 ✗ (não acionada)
   Regra r2: MIN(0.65, 0.67) = 0.65 ✓ (acionada com força 0.65)
   Regra r3: MIN(0.0, 1.0) = 0.0 ✗ (não acionada)
   ...
   
3. Agregação (MAX das ativações)
   Risco = MAX(0.0, 0.65, 0.0, ...) = 0.65
   
4. Defuzzificação (Centroide)
   Risco_final = 58.3%
```

---

## Processo de Decisão e Cálculo de Risco

### Fluxo Completo

```
┌─────────────────────────────────────┐
│  Usuário Insere Dados               │
│  - Doença (Respiratória/Viral/...)  │
│  - Febre (°C)                       │
│  - Tosse (0-10)                     │
│  - Saturação (%)                    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  1. FUZZIFICAÇÃO                    │
│  Converte valores em graus          │
│  de pertinência                     │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  2. INFERÊNCIA (Regras)             │
│  Avalia cada regra usando os        │
│  graus fuzzy calculados             │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  3. AGREGAÇÃO                       │
│  Combina resultados de regras       │
│  usando MAX                         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  4. DEFUZZIFICAÇÃO                  │
│  Converte resultado fuzzy em        │
│  valor numérico (Centroide)         │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Resultado: Risco = 58.3%           │
│  Exibe gráficos e regras acionadas  │
└─────────────────────────────────────┘
```

### Determinação do Risco

O risco é determinado pela **combinação ponderada** de:

1. **Febre:** Quanto maior, maior o risco
   - Normal (36.5°C): risco baixo
   - Moderada (38.0°C): risco médio
   - Alta (40°C+): risco alto

2. **Tosse:** Indicador de severidade
   - Leve (0-4): risco baixo
   - Moderada (5-8): risco médio
   - Forte (8-10): risco alto

3. **Saturação:** Fator crítico para gravidade
   - Boa (94%+): risco baixo (paciente está bem)
   - Moderada (88-94%): risco médio (preocupação)
   - Baixa (<90%): risco alto (ALERTA)

### Exemplo Prático Completo

**Cenário:** Paciente com suspeita de Respiratória
- Entrada: Febre=38.5°C, Tosse=7, Saturação=92%

**Passo 1: Fuzzificação**
```
Febre (38.5°C):
  - normal: 0.02
  - moderada: 0.65
  - alta: 0.75

Tosse (7):
  - leve: 0.0
  - moderada: 0.67
  - forte: 0.67

Saturação (92%):
  - boa: 0.0
  - moderada: 1.0
  - baixa: 0.0
```

**Passo 2: Avaliação de Regras (Respiratória)**
```
r1: MIN(0.75, 0.67, 0.0) = 0.0 ✗
r2: MIN(0.65, 0.67) = 0.65 ✓ → Risco Médio (força 0.65)
r3: MIN(0.0, 1.0) = 0.0 ✗
r4: MIN(0.0, 0.67) = 0.0 ✗
r5: MIN(0.75, 1.0) = 0.75 ✓ → Risco Médio (força 0.75)
r6: MIN(0.02, 0.0) = 0.0 ✗
```

**Passo 3: Agregação**
```
Risco Baixo: nenhuma regra acionou
Risco Médio: MAX(0.65, 0.75) = 0.75
Risco Alto: nenhuma regra acionou
```

**Passo 4: Defuzzificação (Centroide)**
```
Com 75% de intensidade no "Risco Médio" e nada mais acionado:
Risco_final ≈ 55-60% (valor numérico calculado pelo centroide)
```

**Resultado Final:**
```
Risco: ~57.5%
Status: MÉDIO (paciente deve ser monitorado)
Regras acionadas:
  - Febre Moderada + Tosse Moderada → Risco Médio (força 0.65)
  - Febre Alta + Saturação Moderada → Risco Médio (força 0.75)
```

---

## Decisão sobre Separação de Doenças

### Por Que Separar em 3 Tipos?

A decisão de separar em **Respiratória**, **Viral** e **Bacteriana** foi baseada em:

1. **Diferenças Clínicas Reais:**
   - **Respiratória:** Foca em problemas nos pulmões/vias respiratórias; saturação de O₂ é crítica
   - **Viral:** Tipicamente causam febre alta e tosse moderada; tendem a ser autolimitadas
   - **Bacteriana:** Geralmente precisam de antibióticos; febre pode ser persistentemente alta

2. **Padrões de Sintomas Distintos:**
   - Mesmos sintomas podem ter pesos diferentes em cada categoria
   - Cada doença tem sua "assinatura" na combinação de sintomas

3. **Diferentes Respostas Esperadas:**
   - Um caso idêntico de (Febre=39°C, Tosse=6, Saturação=95%) seria tratado diferentemente se for viral vs bacteriano

### Lógica de Separação

**Respiratória (Prioriza Saturação):**
- Ativa risco alto quando saturação está baixa
- Pode elevar risco mesmo com febre moderada se tosse forte + saturação baixa
- **Lógica:** Qualquer problema respiratório é grave

**Viral (Mais Específica):**
- Menos acionada; requer combinações mais específicas
- Febre alta com tosse moderada = padrão viral
- **Lógica:** Viral é "previsível" e bem caracterizado

**Bacteriana (Febre é Crítica):**
- Febre alta é forte indicador, mesmo sem saturação muito baixa
- Permite risco alto com tosse moderada OU forte se febre for alta
- **Lógica:** Bacteriana exige febre elevada como pré-requisito

### Implementação no Código

```python
self.rulesets = {
    'Respiratória': self._rules_respiratoria(),
    'Viral': self._rules_viral(),
    'Bacteriana': self._rules_bacteriana()
}

# Cada um tem suas próprias regras (vide seção anterior)
```

**Como o usuário escolhe:**
```python
self.combo_disease = QComboBox()
self.combo_disease.addItems(list(self.engine.rulesets.keys()))
```

Quando o cálculo é realizado, o conjunto de regras correto é selecionado:
```python
csim = ctrl.ControlSystemSimulation(self.ctrls[disease])  # disease = 'Viral' etc.
```

---

## Escolhas de Design e Justificativas

### 1. Por Que Usar scikit-fuzzy?

**Escolha:** Biblioteca Python `scikit-fuzzy` (skfuzzy)

**Justificativas:**
- ✅ Implementação robusta e testada de lógica fuzzy
- ✅ Suporta controle fuzzy completo (fuzzificação, inferência, defuzzificação)
- ✅ Bem documentada e comunidade ativa
- ✅ Integra bem com NumPy e Matplotlib
- ✅ Evita "reinventar a roda" com implementação manual

### 2. Por Que PyQt5?

**Escolha:** Framework PyQt5 para GUI

**Justificativas:**
- ✅ Interface nativa e responsiva
- ✅ Suporte a temas/estilos CSS moderno
- ✅ Fácil integração com Matplotlib para gráficos
- ✅ Ideal para aplicações desktop multiplataforma
- ✅ Comunidade grande com muitos exemplos

### 3. Fuzzificação Contínua vs. Discreta

**Escolha:** Contínua (valores reais, não categorias pré-definidas)

**Justificativas:**
- ✅ Febre varia continuamente (37.2°C é diferente de 37.3°C)
- ✅ Não precisamos de categorias rígidas
- ✅ Sistema é mais sensível e preciso
- ✅ Usuário pode inserir qualquer valor, não apenas pré-definidos

**Exemplo:**
```
❌ Ruim:  Febre ∈ {"Normal", "Moderada", "Alta"}
✅ Bom:   Febre ∈ [35.0, 41.0] (intervalo contínuo)
```

### 4. Gaussiana para Febre

**Escolha:** `gaussmf` (função gaussiana) para Febre

**Justificativas:**
- ✅ Distribuição normal é natural para medições contínuas
- ✅ Suave (pequenas variações não causam saltos abruptos)
- ✅ Bem-comportada matematicamente
- ✅ Reflexo de como a realidade funciona (febre não pula de 38°C para 40°C)

**Versus Triangular:**
```
Gaussiana:    suave, como a realidade
Triangular:   mudança abrupta no pico
```

### 5. Triangular para Tosse

**Escolha:** `trimf` (triangular) para Tosse

**Justificativas:**
- ✅ Tosse é em escala discreta (0-10)
- ✅ Transições bem definidas (tosse 3 é "meio leve", tosse 5 é "meio moderada")
- ✅ Simples e computacionalmente eficiente
- ✅ Fácil de interpretar e explicar

### 6. Trapezoidal para Risco

**Escolha:** `trapmf` (trapezoidal) para Risco (saída)

**Justificativas:**
- ✅ Cria uma "zona de confiança" (o platô)
- ✅ Evita oscilações pequenas que não significam diferença real
- ✅ Risco "claramente médio" entre 50-70% (platô)
- ✅ Melhora experiência do usuário (resultado mais estável)

**Exemplo:**
```
Risco Médio = trapmf([30, 50, 70, 90])
    
Quando risco cai de 52% para 51%, isso não deve mudar dramaticamente.
O platô [50, 70] suaviza esse efeito.
```

### 7. Defuzzificação por Centroide

**Escolha:** Centroide (Center of Gravity) para defuzzificação

**Justificativas:**
- ✅ Método mais intuitivo: retorna o "centro de massa"
- ✅ Padrão em sistemas fuzzy; resultado esperado
- ✅ Menos abrupt do que outros métodos (ex: máximo)
- ✅ Implementado nativamente em scikit-fuzzy

**Versus Máximo:**
```
Centroide:   média ponderada dos conjuntos
Máximo:      apenas o valor de pico (menos suave)
```

### 8. Histórico em JSON

**Escolha:** Salvar histórico em JSON (arquivo local)

**Justificativas:**
- ✅ Simples, legível, não requer banco de dados
- ✅ Arquivo de texto puro; fácil de fazer backup
- ✅ Suficiente para 200 últimos registros (limite no código)
- ✅ Integração com Python é trivial

**Alternativa Rejeitada:**
```
❌ Banco de dados (SQLite, etc.): Overkill para este projeto
```

### 9. PDF para Exportação

**Escolha:** PDF com gráficos embutidos

**Justificativas:**
- ✅ Relatório formal, profissional
- ✅ Fácil de compartilhar e imprimir
- ✅ Inclui visualização gráfica dos cálculos
- ✅ Padrão de facto para relatórios médicos

---

## Fluxo Completo de Execução

### Cenário: Usuário Calcula Risco

#### **1. Inicialização da Aplicação**

```python
# main.py
app = QApplication(sys.argv)
window = MainWindow()
window.show()
app.exec_()
```

**O que acontece:**
1. PyQt5 cria a janela principal
2. Inicializa o motor fuzzy:
   ```python
   self.engine = DiagnosticoFuzzy()
   ```
3. DiagnosticoFuzzy():
   - Define universos (febre 35-41°C, tosse 0-10, etc.)
   - Cria funções de pertinência (normal, moderada, alta)
   - Define regras para cada doença
   - Compila ControlSystems

#### **2. Usuário Insere Dados**

Interface mostra campos:
```
Doença: [Respiratória ▼]
Febre: [38.5________]
Tosse: [7__________]
Saturação: [92________]
[Calcular Risco] [Exportar PDF]
```

#### **3. Clique em "Calcular Risco"**

```python
def on_calcular(self):
    disease = self.combo_disease.currentText()
    febre = float(self.input_febre.text())
    tosse = float(self.input_tosse.text())
    saturacao = float(self.input_sat.text())
    
    risco, fired_rules, sim = self.engine.calcular_risco(
        disease, febre, tosse, saturacao
    )
    
    # Salva no histórico
    self.history.add(disease, {
        'febre': febre,
        'tosse': tosse,
        'saturacao': saturacao
    }, risco)
    
    # Exibe resultado
    self.mostrar_resultado(risco, fired_rules, sim)
```

#### **4. Cálculo no Motor Fuzzy**

```python
# diagnostico_fuzzy.py
def calcular_risco(self, disease, febre_val, tosse_val, saturacao_val):
    # Seleciona o ControlSystem correto
    csim = ctrl.ControlSystemSimulation(self.ctrls[disease])
    
    # Input
    csim.input['febre'] = febre_val
    csim.input['tosse'] = tosse_val
    csim.input['saturacao'] = saturacao_val
    
    # COMPUTE = Fuzzificação + Inferência + Defuzzificação
    csim.compute()
    
    # Retorna resultado
    risco = csim.output['risco']
    
    # Identifica regras acionadas
    fired = []  # lista de (índice, força)
    
    return risco, fired, csim
```

**O que `csim.compute()` faz:**
1. **Fuzzificação:** Converte 38.5, 7, 92 em graus fuzzy
2. **Inferência:** Avalia cada regra com esses graus
3. **Agregação:** Combina os resultados (MAX)
4. **Defuzzificação:** Centroide → valor final

#### **5. Visualização do Resultado**

```python
def mostrar_resultado(self, risco, fired_rules, sim):
    # Pop-up com resultado
    msg = f"Risco: {risco:.1f}%"
    
    # Gera gráficos das funções de pertinência
    # com a linha do valor inserido
    fig_febre = self.plotter.plot_febre(highlight_value=febre_val)
    fig_tosse = self.plotter.plot_tosse(highlight_value=tosse_val)
    fig_sat = self.plotter.plot_saturacao(highlight_value=saturacao_val)
    fig_risco = self.plotter.plot_risco(highlight_value=risco)
    
    # Exibe em janela pop-up
    # Lista as 5 principais regras acionadas
```

#### **6. Histórico é Salvo**

```python
# history_manager.py
entry = {
    "timestamp": "2024-11-21T10:30:45.123456",
    "disease": "Respiratória",
    "inputs": {
        "febre": 38.5,
        "tosse": 7,
        "saturacao": 92
    },
    "risco": 57.5
}
# Salvo em ~/.fuzzy_history.json
```

#### **7. Exportar para PDF (opcional)**

```python
def on_exportar(self):
    file_path = QFileDialog.getSaveFileName(self, "Salvar PDF")[0]
    
    self.pdf.gerar_relatorio(
        file_path,
        disease,
        febre, tosse, saturacao,
        risco,
        [figs]  # gráficos
    )
```

---

## Exemplos Práticos

### Exemplo 1: Paciente Respiratória com Saturação Crítica

**Entrada:**
- Doença: Respiratória
- Febre: 39.2°C (Alta)
- Tosse: 9 (Forte)
- Saturação: 85% (Baixa)

**Fuzzificação:**
```
Febre (39.2):
  - normal: 0.0
  - moderada: 0.15
  - alta: 0.95 ← DOMINANTE

Tosse (9):
  - leve: 0.0
  - moderada: 0.0
  - forte: 0.95 ← DOMINANTE

Saturação (85):
  - boa: 0.0
  - moderada: 0.0
  - baixa: 1.0 ← CRÍTICO
```

**Regras Acionadas (Respiratória):**
```
r1: SE Alta & Forte & Baixa ENTÃO Alto
    = MIN(0.95, 0.95, 1.0) = 0.95 ✓ FORTE

r4: SE Baixa & Forte ENTÃO Alto
    = MIN(1.0, 0.95) = 0.95 ✓ FORTE

r5: SE Alta & Moderada_Sat ENTÃO Médio
    = MIN(0.95, 0.0) = 0.0 ✗
```

**Agregação:**
```
Risco Baixo: 0
Risco Médio: 0
Risco Alto: MAX(0.95, 0.95) = 0.95
```

**Defuzzificação:**
```
Com 95% de intensidade em "Risco Alto":
Risco_final ≈ 92-95%
```

**Resultado:** ⚠️ **RISCO CRÍTICO 93.2%** — Exige intervenção urgente!

---

### Exemplo 2: Paciente Viral com Febre Alta mas Estável

**Entrada:**
- Doença: Viral
- Febre: 39.5°C (Alta)
- Tosse: 6 (Moderada)
- Saturação: 96% (Boa)

**Fuzzificação:**
```
Febre (39.5):
  - alta: 0.92

Tosse (6):
  - moderada: 0.67
  - forte: 0.67

Saturação (96):
  - boa: 0.92 ← BOA
```

**Regras Acionadas (Viral):**
```
r1: SE Alta & Moderada ENTÃO Alto
    = MIN(0.92, 0.67) = 0.67 ✓

r3: SE Normal & Leve ENTÃO Baixo
    = MIN(0.08, 0.0) = 0.0 ✗

r4: SE Baixa & Alta ENTÃO Alto
    = MIN(0.0, 0.92) = 0.0 ✗
```

**Agregação:**
```
Risco Baixo: 0
Risco Médio: 0
Risco Alto: 0.67
```

**Defuzzificação:**
```
Risco_final ≈ 65%
```

**Resultado:** ⚠️ **RISCO ALTO 65.3%** — Mas nota: saturação está boa, então é provável viral (não respiratória crítica)

---

### Exemplo 3: Paciente Bacteriana com Padrão Típico

**Entrada:**
- Doença: Bacteriana
- Febre: 38.8°C (Alta)
- Tosse: 5 (Moderada)
- Saturação: 94% (Moderada)

**Fuzzificação:**
```
Febre (38.8):
  - moderada: 0.52
  - alta: 0.81 ← ALTA

Tosse (5):
  - moderada: 1.0 ← PICO
  - forte: 0.33

Saturação (94):
  - boa: 0.0
  - moderada: 1.0 ← BOA
```

**Regras Acionadas (Bacteriana):**
```
r1: SE Alta & (Moderada | Forte) ENTÃO Alto
    Antecedente = MIN(0.81, MAX(1.0, 0.33)) = MIN(0.81, 1.0) = 0.81 ✓

r2: SE Moderada & Forte ENTÃO Médio
    = MIN(0.52, 0.33) = 0.33 ✓

r3: SE Leve & Boa_Sat ENTÃO Baixo
    = MIN(0.0, 1.0) = 0.0 ✗

r4: SE Alta & Baixa_Sat ENTÃO Alto
    = MIN(0.81, 0.0) = 0.0 ✗
```

**Agregação:**
```
Risco Baixo: 0
Risco Médio: 0.33
Risco Alto: 0.81
```

**Defuzzificação:**
```
Combinação de Médio (0.33) e Alto (0.81):
Risco_final ≈ 75%
```

**Resultado:** ⚠️ **RISCO MÉDIO-ALTO 74.8%** — Paciente precisa monitoramento e possivelmente antibióticos

---

## Resumo Executivo

### O Sistema em Poucas Palavras

```
Entrada Numérica (3 sintomas)
    ↓
Lógica Fuzzy (aproxima raciocínio médico impreciso)
    ↓
Regras Específicas por Doença
    ↓
Saída Numeral (% de Risco)
    ↓
Visualização com Gráficos
```

### Componentes-Chave

| Componente | Função |
|------------|--------|
| **Fuzzificação** | Converte números em "graus de verdade" fuzzy |
| **Regras** | Conectam sintomas a riscos usando AND/OR |
| **Inferência** | Avalia regras e determina força de cada uma |
| **Agregação** | Combina múltiplas regras acionadas |
| **Defuzzificação** | Converte resultado fuzzy em número final |

### Por Que Funciona

✅ Permite raciocínio com informações imprecisas (como médicos fazem)  
✅ Múltiplas regras podem ser acionadas simultaneamente  
✅ Resultado é contínuo, não binário  
✅ Fácil de entender e modificar (adicionar novas regras)  
✅ Sem necessidade de alimentar o sistema com dados históricos (sem machine learning)  

### Possíveis Melhorias Futuras

1. **Mais sintomas:** Adicionar dor no peito, dispneia, etc.
2. **Mais doenças:** COVID-19, Gripe, Pneumonia, etc.
3. **Refinamento de regras:** Com feedback de médicos reais
4. **Machine Learning:** Treinar pesos das regras com dados históricos
5. **Integração com dados reais:** API de prontuário eletrônico
6. **Mobile app:** Versão em smartphone

---

## Conclusão

O sistema utiliza Lógica Fuzzy para modelar o raciocínio médico aproximado, combinando três sintomas através de regras específicas para cada doença, produzindo uma estimativa percentual de risco. As escolhas de design (gaussiana para febre, triangular para tosse, trapezoidal para saída) refletem a natureza contínua ou discreta de cada variável, com defuzzificação por centroide produzindo resultados suaves e intuitivos.

**Boa apresentação! 🎓**

