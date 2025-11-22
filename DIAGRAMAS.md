# Diagramas e Visualizações para Quadro/Apresentação

## 1. O Triângulo do Sistema Fuzzy

```
               ┌─────────────────┐
               │   ENTRADA DO    │
               │   USUÁRIO       │
               │  (Temp, Tosse,  │
               │    Saturação)   │
               └────────┬────────┘
                        │
              ┌─────────▼────────┐
              │  FUZZIFICAÇÃO    │
              │                  │
              │ Número Crisp →   │
              │ Graus Fuzzy      │
              │                  │
              └─────────┬────────┘
                        │
              ┌─────────▼────────┐
              │   REGRAS FUZZY   │
              │                  │
              │ IF ... THEN ...  │
              │ (Avalia cada uma)│
              │                  │
              └─────────┬────────┘
                        │
              ┌─────────▼────────┐
              │   AGREGAÇÃO      │
              │                  │
              │ MAX de todas as  │
              │ regras acionadas │
              │                  │
              └─────────┬────────┘
                        │
              ┌─────────▼────────┐
              │ DEFUZZIFICAÇÃO   │
              │                  │
              │ (Centroide)      │
              │ Resultado Fuzzy  │
              │ → Número Crisp   │
              │                  │
              └─────────┬────────┘
                        │
               ┌────────▼─────────┐
               │   SAÍDA FINAL    │
               │  RISCO = XX%     │
               └──────────────────┘
```

---

## 2. Lógica Clássica vs Fuzzy

### Clássica (Binária)

```
"Febre Alta?"

Temperatura
     │
39°C │     ●
     │     │ Resposta: SIM (1)
38°C │     │
     │     │
37°C │ ●───┤ Resposta: NÃO (0)
     │     │
36°C │     │
     │
     └──────────────────
       Salto abrupto em 38°C
       Não é realista!
```

### Fuzzy (Contínua)

```
Quanto "Alta" é a Febre?

Grau
1.0 │         ◆ (39°C é 1.0 = "bem alta")
    │        /│\
0.8 │       / │ \
    │      /  │  \
0.6 │     /◆  │   \ ◆ (38.5°C é 0.75 = "bem alta")
    │    /    │    \
0.4 │   /     │     \
    │  /      │      \
0.2 │ /       │       \ ◆ (37.5°C é 0.2 = "levemente alta")
    │/        │        \
0.0 └─────────────────────
    36 37 38 39 40°C
    
Transição suave e realista!
```

---

## 3. Fuzzificação em Ação

```
ENTRADA CRISP (Números Precisos)

Febre: 38.5°C
Tosse: 7
Saturação: 92%

           │
           ▼

FUZZIFICAÇÃO (Mapeamento em Graus)

Febre 38.5°C:
┌────────────────────────────────────┐
│ Normal:   ███ 0.02                │
│ Moderada: ██████████ 0.65         │
│ Alta:     ███████████ 0.75        │
└────────────────────────────────────┘

Tosse 7:
┌────────────────────────────────────┐
│ Leve:     ░░░ 0.0                  │
│ Moderada: ███████ 0.67            │
│ Forte:    ███████ 0.67            │
└────────────────────────────────────┘

Saturação 92%:
┌────────────────────────────────────┐
│ Boa:      ░░░ 0.0                  │
│ Moderada: █████████████ 1.0        │
│ Baixa:    ░░░ 0.0                  │
└────────────────────────────────────┘
```

---

## 4. Avaliação de Regra (AND)

```
REGRA: "SE Febre Moderada E Tosse Moderada ENTÃO Risco Médio"

Condição 1: Febre Moderada = 0.65
Condição 2: Tosse Moderada = 0.67

Operador AND = MIN

Cálculo:
┌─────────────────────────┐
│ MIN(0.65, 0.67) = 0.65  │
└─────────────────────────┘

Interpretação:
"Ambas as condições devem ser verdadeiras.
 A força máxima é limitada pela condição mais fraca."

Analogia: Uma corrente é tão forte quanto seu elo mais fraco.

Resultado: Regra ACIONADA com força 0.65 → Risco Médio com 0.65
```

---

## 5. Agregação de Múltiplas Regras

```
CENÁRIO: 6 Regras avaliadas

┌─────────────────────────────────────────┐
│ Regra 1: Risco Baixo   → 0.0  ✗        │
│ Regra 2: Risco Médio   → 0.65 ✓ FORTE │
│ Regra 3: Risco Baixo   → 0.0  ✗        │
│ Regra 4: Risco Alto    → 0.0  ✗        │
│ Regra 5: Risco Médio   → 0.75 ✓ MAIS FORTE
│ Regra 6: Risco Baixo   → 0.0  ✗        │
└─────────────────────────────────────────┘

AGREGAÇÃO (MAX - Máximo)

Agrupando por resultado:
├─ Risco Baixo: MAX(0.0, 0.0, 0.0) = 0.0
├─ Risco Médio: MAX(0.65, 0.75) = 0.75 ← VENCEDOR
└─ Risco Alto:  MAX(0.0, 0.0) = 0.0

Resultado Fuzzy Agregado:
"75% de intensidade em Risco Médio"
(e 0% em Baixo e Alto)
```

---

## 6. Defuzzificação (Centroide)

```
RESULTADO FUZZY AGREGADO

Risco (%)
100│
   │
 50│ ────────────── Platô em Médio (força 0.75)
   │ ╱       
  0│╱─────────────────────────────
   0    30   50  60  70  90    100
   
   Qual é o valor numérico final?

CENTROIDE = "Centro de Massa"

Imagine um objeto com distribuição de peso.
Onde você o segura para ficar balanceado?

    Peso (0.75)      
        │            
    ────┬────────    Platô [50, 70]
       50   60   70  

    Centro = ~60
    
    (Mais precisamente: 57.5% após cálculos)

FÓRMULA:
Centroide = Σ(x × peso(x)) / Σ(peso(x))

RESULTADO FINAL: RISCO = 57.5%
```

---

## 7. As 3 Funções de Pertinência

### Triangular (trimf)

```
Forma de Triângulo

    │ 1.0
μ   │    /\
    │   /  \
    │  /    \
0   │_/______\__
    a   b    c

Parâmetros: [a, b, c]
a = onde começa a subir
b = pico (1.0)
c = onde termina

Exemplo: tosse['forte'] = trimf([6, 10, 10])

    1.0 │         /‾‾
μ       │        /
        │       /
    0   │______/
        0    6  10

Tosse 0: grau 0.0 (não é forte)
Tosse 6: grau 0.0 (começando)
Tosse 8: grau 1.0 (definitivamente forte)
Tosse 10: grau 1.0 (muito forte)
```

### Gaussiana (gaussmf)

```
Forma de Sino

    │ 1.0
μ   │     /\
    │    /  \
    │   /    \
0   │__/______\__
    μ-σ μ  μ+σ

Parâmetros: [média, desvio_padrão]

Exemplo: febre['moderada'] = gaussmf(média=38.0, σ=0.4)

    1.0 │        /\
μ       │       /  \
        │      /    \
    0   │_____/______\__
        37.6 38.0 38.4°C

Febre 38.0°C: grau 1.0 (pico = definitivamente moderada)
Febre 37.6°C: grau 0.6 (razoavelmente moderada)
Febre 38.4°C: grau 0.6 (razoavelmente moderada)

Propriedade: Suave, sem quinas
```

### Trapezoidal (trapmf)

```
Forma de Trapézio (Triângulo com topo plato)

    │ 1.0
μ   │   /‾‾‾\
    │  /     \
    │ /       \
0   │/‾‾‾‾‾‾‾\__
    a  b    c  d

Parâmetros: [a, b, c, d]
a = onde começa a subir
b, c = platô (onde é 1.0)
d = onde termina

Exemplo: risco['medio'] = trapmf([30, 50, 70, 90])

    1.0 │   /‾‾‾‾‾\
μ       │  /       \
        │ /         \
    0   │/___________\__
        0 30  50 70 90 100

Risco 40%: grau 0.5 (moderadamente médio)
Risco 50%: grau 1.0 (definitivamente médio) ← Platô
Risco 60%: grau 1.0 (definitivamente médio) ← Platô
Risco 70%: grau 1.0 (definitivamente médio) ← Platô
Risco 80%: grau 0.5 (moderadamente médio)

Propriedade: Zona de confiança no platô [50, 70]
```

---

## 8. Comparação: Triangular vs Gaussiana para Febre

```
TRIANGULAR                    GAUSSIANA

Mudança Abrupta              Mudança Suave

    1.0│  /\                     1.0│     /\
       │ /  \                       │    /  \
    0.5│/    \                   0.5│   /    \
       │       \                    │  /      \
    0  │________\__             0  │_/________\__
       37  38  39°C                37  38  39°C

Febre 38.0: 0.5                Febre 38.0: 1.0 (pico)
Febre 38.1: 0.4                Febre 38.1: 0.95 (muito próximo)
Febre 38.2: 0.3                Febre 38.2: 0.83 (ainda muito próximo)

PROBLEMA TRIANGULAR:         VANTAGEM GAUSSIANA:
Oscilações abruptas          Mudanças suaves, realistas
Não reflete realidade        Reflete medição contínua


Por que Gaussiana para FEBRE?
✓ Temperatura varia continuamente
✓ Não pula de um valor para outro
✓ Pequenas mudanças → pequenas diferenças de grau
✓ Distribuição normal é natural para medições
```

---

## 9. Regras e Operadores

```
OPERADOR AND (Ambas as Condições)

μ(A ∧ B) = MIN(μ(A), μ(B))

Exemplo:
"SE Febre Alta E Tosse Forte"
  0.75       0.67

MIN(0.75, 0.67) = 0.67

Significado: A força é limitada pela condição mais fraca.
Analogia: Uma corda tão forte quanto seu ponto mais fraco.


OPERADOR OR (Ao Menos Uma Condição)

μ(A ∨ B) = MAX(μ(A), μ(B))

Exemplo:
"SE Tosse Moderada OU Tosse Forte"
  0.67            0.67

MAX(0.67, 0.67) = 0.67

Significado: A força é favorecida pelo maior grau.
Analogia: Um caminho onde qualquer uma das rotas serve.


REGRA COMPLEXA

"SE (Febre Alta E Tosse Forte) OU Saturação Baixa"

    Part 1: Febre Alta (0.75) AND Tosse Forte (0.67)
            = MIN(0.75, 0.67) = 0.67
    
    Part 2: Saturação Baixa = 0.0
    
    Resultado: 0.67 OR 0.0
               = MAX(0.67, 0.0) = 0.67
    
    → Regra acionada com força 0.67
```

---

## 10. As 3 Doenças: Diferenças Estratégicas

```
┌──────────────────────────────────────────────────────────────┐
│ RESPIRATÓRIA                                                 │
├──────────────────────────────────────────────────────────────┤
│ Foco: SATURAÇÃO DE O₂ (fator crítico)                       │
│                                                              │
│ Regra 1: Alta & Forte & Baixa_Sat → Alto                   │
│ Regra 4: Baixa_Sat & Forte → Alto   ← Sem febre! Ainda é alto!
│ Regra 5: Alta & Moderada_Sat → Médio                       │
│                                                              │
│ Lógica: Se saturação cai, é emergência respiratória.        │
│         Mesmo com febre moderada, se Sat < 90%, é risco.    │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ VIRAL                                                        │
├──────────────────────────────────────────────────────────────┤
│ Foco: PADRÃO ESPECÍFICO (febre alta + tosse moderada)       │
│                                                              │
│ Regra 1: Alta & Moderada → Alto                            │
│ Regra 2: Moderada & Moderada → Médio                       │
│ Regra 4: Baixa_Sat & Alta → Alto                           │
│                                                              │
│ Lógica: Viral é "previsível". Febre alta com tosse         │
│         moderada é signature típica. Menos ambigüidade.     │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ BACTERIANA                                                   │
├──────────────────────────────────────────────────────────────┤
│ Foco: FEBRE PERSISTENTE (pré-requisito forte)               │
│                                                              │
│ Regra 1: Alta & (Moderada | Forte) → Alto                 │
│ Regra 4: Alta & Baixa_Sat → Alto                           │
│                                                              │
│ Lógica: Bacteriana tipicamente requer febre muito alta.     │
│         Pode ter risco alto mesmo sem saturação crítica     │
│         (pois afeta sistematicamente o corpo).              │
└──────────────────────────────────────────────────────────────┘

COMPARAÇÃO VISUAL:

Entrada: Febre=39°C, Tosse=6, Sat=93%

RESPIRATÓRIA:
├─ Febre (Alta): 0.85
├─ Tosse (Moderada): 0.67
├─ Saturação (Moderada): 1.0
└─ Regra 5: 0.85 AND 1.0 = 0.85 → Médio-Alto

VIRAL:
├─ Febre (Alta): 0.85
├─ Tosse (Moderada): 0.67
└─ Regra 1: 0.85 AND 0.67 = 0.67 → Alto

BACTERIANA:
├─ Febre (Alta): 0.85
├─ Tosse (Moderada): 0.67
└─ Regra 1: 0.85 AND (0.67 | 0.67) = 0.85 AND 0.67 = 0.67 → Alto-Crítico

Mesmo paciente, riscos diferentes por contexto de doença!
```

---

## 11. Exemplo Passo-a-Passo Completo

```
CENÁRIO: Paciente com Respiratória, Febre=38.5°C, Tosse=7, Sat=92%

┌────────────────────────────────────────────────────────┐
│ PASSO 1: FUZZIFICAÇÃO                                  │
├────────────────────────────────────────────────────────┤
│ Febre 38.5°C:                                          │
│  └─ Normal: 0.02, Moderada: 0.65, Alta: 0.75 ✓       │
│                                                        │
│ Tosse 7:                                               │
│  └─ Leve: 0.0, Moderada: 0.67 ✓, Forte: 0.67 ✓      │
│                                                        │
│ Saturação 92%:                                         │
│  └─ Boa: 0.0, Moderada: 1.0 ✓, Baixa: 0.0           │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PASSO 2: AVALIAR REGRAS (6 no total para Respiratória)│
├────────────────────────────────────────────────────────┤
│ r1: Alta AND Forte AND Baixa_Sat                       │
│     = MIN(0.75, 0.67, 0.0) = 0.0 ✗                   │
│                                                        │
│ r2: Moderada AND Moderada (tosse)                      │
│     = MIN(0.65, 0.67) = 0.65 ✓ → RISCO MÉDIO        │
│                                                        │
│ r3: Leve AND Boa_Sat                                   │
│     = MIN(0.0, 1.0) = 0.0 ✗                           │
│                                                        │
│ r4: Baixa_Sat AND Forte                                │
│     = MIN(0.0, 0.67) = 0.0 ✗                           │
│                                                        │
│ r5: Alta AND Moderada_Sat                              │
│     = MIN(0.75, 1.0) = 0.75 ✓ → RISCO MÉDIO        │
│                                                        │
│ r6: Normal AND Leve                                    │
│     = MIN(0.02, 0.0) = 0.0 ✗                           │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PASSO 3: AGREGAÇÃO                                     │
├────────────────────────────────────────────────────────┤
│ Risco Baixo:  MAX(0.0, 0.0, 0.0) = 0.0              │
│ Risco Médio:  MAX(0.65, 0.75) = 0.75 ← VENCEDOR      │
│ Risco Alto:   MAX(0.0, 0.0) = 0.0                    │
│                                                        │
│ Resultado: 75% de intensidade em RISCO MÉDIO         │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ PASSO 4: DEFUZZIFICAÇÃO (Centroide)                   │
├────────────────────────────────────────────────────────┤
│ Risco Médio tem:                                       │
│  - Triângulo [30, 50, 70]                             │
│  - Força de ativação: 0.75                            │
│                                                        │
│ Distribuição de "peso" sobre [30, 70]:               │
│  30: 0.0 × 0.75 = 0                                  │
│  40: 0.5 × 0.75 = 0.375                              │
│  50: 1.0 × 0.75 = 0.75 ← Pico                        │
│  60: 0.5 × 0.75 = 0.375                              │
│  70: 0.0 × 0.75 = 0                                  │
│                                                        │
│ Centroide = (30×0 + 40×0.375 + 50×0.75 + 60×0.375 + 70×0)
│            / (0 + 0.375 + 0.75 + 0.375 + 0)         │
│           = 60 / 1.5                                  │
│           ≈ 57.5%                                     │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│ RESULTADO FINAL                                        │
├────────────────────────────────────────────────────────┤
│ ⚠️ RISCO: 57.5% — MÉDIO                               │
│                                                        │
│ Regras Acionadas:                                      │
│  1. Febre Moderada + Tosse Moderada (força: 0.65)    │
│  2. Febre Alta + Saturação Moderada (força: 0.75)    │
└────────────────────────────────────────────────────────┘
```

---

## 12. Arquitetura Visual

```
┌────────────────────────────────────────────────────────────┐
│                      APLICAÇÃO                             │
│                   (main.py - PyQt5)                        │
│  ┌────────────────────────────────────────────────────┐   │
│  │ Aba "Diagnóstico"    Aba "Gráficos" Aba "Regras"  │   │
│  │ [Input Fields]       [Plot Widgets] [Text Area]    │   │
│  │ [Calcular] [Export]  ...            ...            │   │
│  └────────────────────────────────────────────────────┘   │
└────────────────┬─────────────────────────────────────────┘
                 │
                 ▼
    ┌────────────────────────────────────┐
    │     MOTOR FUZZY                    │
    │   (diagnostico_fuzzy.py)           │
    │                                    │
    │ ┌──────────────────────────────┐   │
    │ │ Variáveis:                   │   │
    │ │  - febre [entrada]           │   │
    │ │  - tosse [entrada]           │   │
    │ │  - saturacao [entrada]       │   │
    │ │  - risco [saída]             │   │
    │ └──────────────────────────────┘   │
    │                                    │
    │ ┌──────────────────────────────┐   │
    │ │ Pertinências:                │   │
    │ │  - Gaussiana (febre)         │   │
    │ │  - Triangular (tosse)        │   │
    │ │  - Triangular (saturação)    │   │
    │ │  - Trapezoidal (risco)       │   │
    │ └──────────────────────────────┘   │
    │                                    │
    │ ┌──────────────────────────────┐   │
    │ │ Regras por Doença:           │   │
    │ │  - Respiratória (6 regras)   │   │
    │ │  - Viral (4 regras)          │   │
    │ │  - Bacteriana (4 regras)     │   │
    │ └──────────────────────────────┘   │
    │                                    │
    │ Método: calcular_risco(...)        │
    │  1. Fuzzificação                   │
    │  2. Inferência (regras)            │
    │  3. Agregação (MAX)                │
    │  4. Defuzzificação (Centroide)    │
    └────────────────┬───────────────────┘
                     │
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │ Plotador │ │ Histórico│ │   PDF    │
    │(gráficos)│ │(JSON)    │ │(export)  │
    └──────────┘ └──────────┘ └──────────┘
```

---

**Imprima esta página e leve para a apresentação! Os diagramas ajudam a explicar verbalmente.**

