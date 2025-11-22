# Resumo Executivo - Uma Página

## 🎯 O Projeto em 60 Segundos

**O Quê:** Um sistema de diagnóstico médico que usa Lógica Fuzzy para calcular risco de doença (Respiratória, Viral, Bacteriana) baseado em 3 sintomas.

**Por Quê:** Médicos pensam imprecisamente ("febre de 38.5°C é bem alta, mas não crítica"). Lógica Fuzzy modela isso.

**Como:** 
1. Usuário entra temperatura, tosse, saturação
2. Motor fuzzy fuzzifica (converte em "graus de verdade")
3. Regras específicas de cada doença são acionadas
4. Resultado é defuzzificado em % de risco

**Resultado:** Interface amigável com gráficos visuais mostrando cada passo.

---

## 🔑 Conceitos Principais

| Conceito | O Quê | Exemplo |
|----------|-------|---------|
| **Conjunto Fuzzy** | Elementos têm grau parcial de pertinência (0-1), não binário | Febre 38.5°C é 60% "Moderada" e 75% "Alta" |
| **Fuzzificação** | Converter número crisp em graus fuzzy | 38.5°C → {Normal:0.02, Moderada:0.65, Alta:0.75} |
| **Regra** | SE condições ENTÃO resultado | SE Febre Alta E Tosse Forte ENTÃO Risco Alto |
| **Inferência** | Avaliar cada regra; calcular força de ativação | 0.75 AND 0.67 = MIN(0.75, 0.67) = 0.67 |
| **Agregação** | Combinar resultados de múltiplas regras | MAX(0.65, 0.75, ...) = 0.75 |
| **Defuzzificação** | Converter resultado fuzzy em número | 0.75 em Risco Médio → Risco Final = 57.5% |

---

## 🏗️ Arquitetura

```
main.py (PyQt5 GUI)
    ↓
diagnostico_fuzzy.py (Motor Fuzzy)
    ├─ 3 variáveis entrada: Febre, Tosse, Saturação
    ├─ 1 variável saída: Risco
    ├─ 3 doenças: Respiratória, Viral, Bacteriana
    └─ Cada doença tem suas regras fuzzy
    ↓
fuzzy_plotter.py (Gráficos)
history_manager.py (Histórico JSON)
pdf_exporter.py (Relatório PDF)
```

---

## 📊 As 4 Etapas Fuzzy

```
ENTRADA: Febre=38.5°C, Tosse=7, Saturação=92%

1️⃣ FUZZIFICAÇÃO
   38.5°C → Normal:0.02, Moderada:0.65, Alta:0.75
   
2️⃣ INFERÊNCIA (Regras)
   SE Moderada & Moderada ENTÃO Médio = 0.65 ✓
   SE Alta & Moderada → Médio = 0.75 ✓
   
3️⃣ AGREGAÇÃO
   Risco Médio = MAX(0.65, 0.75) = 0.75
   
4️⃣ DEFUZZIFICAÇÃO (Centroide)
   0.75 em Médio → RISCO = 57.5%

SAÍDA: ⚠️ 57.5% — MÉDIO
```

---

## 🧬 As 3 Doenças

| Respiratória | Viral | Bacteriana |
|--------------|-------|-----------|
| Foca: **Saturação** | Foca: **Padrão** | Foca: **Febre** |
| Regra: Sat baixa = risco alto | Regra: Febre alta + tosse moderada | Regra: Febre alta = risco alto |
| 6 regras | 4 regras | 4 regras |
| Crítico rapidamente | Previsível | Persistente |

---

## 🎨 Funções de Pertinência

| Variável | Tipo | Razão |
|----------|------|-------|
| **Febre** | Gaussiana | Medição contínua; mudanças suaves |
| **Tosse** | Triangular | Escala discreta (0-10); transições bem definidas |
| **Saturação** | Triangular | Escala discreta (70-100%); categorias claras |
| **Risco** | Trapezoidal | Saída com platô (50-70% = "definitivamente médio") |

---

## 🎓 Por Quê Essas Escolhas?

✅ **Gaussiana para Febre:** Temperatura varia suavemente, não em saltos. Uma mudança de 38.5 para 38.6°C não deve pular de "60% médio" para "40% médio".

✅ **Triangular para Tosse:** Tosse é discreta (0-10). Categorias bem definidas: leve, moderada, forte.

✅ **Trapezoidal para Risco:** O platô [50, 70] estabiliza o resultado. Risco 50% e 60% são ambos "claramente médios", não oscilar.

✅ **Centroide:** Método mais suave e equilibrado para defuzzificação. Pequenas mudanças nos inputs causam pequenas mudanças na saída.

✅ **scikit-fuzzy:** Biblioteca confiável, bem testada, com otimizações. Não reinventar roda.

✅ **PyQt5:** Interface responsiva, fácil integração com Matplotlib, deploy simples.

✅ **JSON para Histórico:** Simples, portável, sem necessidade de banco de dados para 200 registros.

---

## 💻 Componentes-Chave do Código

### diagnostico_fuzzy.py

```python
class DiagnosticoFuzzy:
    def __init__(self):
        self.febre = ctrl.Antecedent(...)  # Entrada
        self.tosse = ctrl.Antecedent(...)
        self.saturacao = ctrl.Antecedent(...)
        self.risco = ctrl.Consequent(...)   # Saída
        
        self._criar_pertinencias()  # Define gaussiana, trimf, trapmf
        
        self.rulesets = {
            'Respiratória': [...],
            'Viral': [...],
            'Bacteriana': [...]
        }
    
    def calcular_risco(self, disease, febre, tosse, saturacao):
        csim = ctrl.ControlSystemSimulation(self.ctrls[disease])
        csim.input['febre'] = febre
        csim.input['tosse'] = tosse
        csim.input['saturacao'] = saturacao
        csim.compute()  # ← Aqui acontece: Fuzzif + Inferência + Defuzzif
        return csim.output['risco'], fired_rules, csim
```

### main.py

```python
class MainWindow(QWidget):
    def __init__(self):
        self.engine = DiagnosticoFuzzy()
        self.plotter = FuzzyPlotter(self.engine)
        self.history = HistoryManager()
        self.pdf = PDFExporter()
    
    def on_calcular(self):
        risco, fired_rules, sim = self.engine.calcular_risco(...)
        self.history.add(...)
        self.mostrar_graficos_com_resultado(...)
```

---

## 🎬 Fluxo Completo do Usuário

```
1. Interface: Usuário seleciona doença + entra dados
2. Motor: Fuzzificação dos 3 inputs
3. Motor: Avaliação de todas as regras da doença
4. Motor: Agregação de resultados (MAX)
5. Motor: Defuzzificação (Centroide) → número final
6. Histórico: Salva em JSON
7. Visualização: Exibe 4 gráficos com linha do resultado
8. Interface: Mostra top 5 regras acionadas
9. Exportar (opcional): Gera PDF com tudo
```

---

## 🔬 Exemplo Prático

**Entrada:** Respiratória, Febre=38.5°C, Tosse=7, Sat=92%

| Etapa | Cálculo | Resultado |
|-------|---------|-----------|
| 1. Fuzzif | febre[Alta]=0.75, tosse[Forte]=0.67, sat[Moderada]=1.0 | Valores em [0,1] |
| 2. Regra 2 | MIN(febre[Moderada]=0.65, tosse[Moderada]=0.67) | 0.65 ✓ |
| 3. Regra 5 | MIN(febre[Alta]=0.75, sat[Moderada]=1.0) | 0.75 ✓ |
| 4. Agreg | MAX(0.65, 0.75) | 0.75 em Risco Médio |
| 5. Defuzz | Centroide(0.75) | **57.5%** |

**Saída:** ⚠️ RISCO 57.5% — MÉDIO — Monitorar

---

## ❓ Perguntas Comuns

**P: "Como você escolheu os limites de temperatura?"**  
R: Baseado em medicina estabelecida. Normal ~36.5°C, Moderada ~38°C, Alta ~40°C.

**P: "E se alguém inserir 45°C?"**  
R: Scikit-fuzzy trata como extremo do universo. Melhor: adicionar validação.

**P: "Por que 3 doenças?"**  
R: Padrões distintos. Respiratória precisa de saturação baixa; Viral é previsível; Bacteriana exige febre persistente.

**P: "Por que não usar Machine Learning?"**  
R: ML precisa dados históricos. Fuzzy permite modelar conhecimento especialista diretamente via regras.

**P: "Como você sabe quais regras foram acionadas?"**  
R: Após `compute()`, reiteramos regras, avaliamos graus de ativação manualmente.

---

## 📈 Melhorias Futuras

1. ✏️ Adicionar mais sintomas (dor, náusea, tosse produtiva)
2. ✏️ Refinar limites com feedback de médicos reais
3. ✏️ Machine Learning: treinar pesos das regras com dados históricos
4. ✏️ API REST: integrar com sistemas de prontuário
5. ✏️ Mobile: app para smartphone
6. ✏️ Mais doenças: COVID, Gripe, Pneumonia, Tuberculose

---

## 🏆 Pontos de Venda

✅ **Transparência:** Cada decisão é explicável (não black box)  
✅ **Velocidade:** Cálculo instantâneo  
✅ **Flexibilidade:** Fácil adicionar regras/sintomas/doenças  
✅ **Realismo:** Modela imprecisão do raciocínio médico  
✅ **Sem Dados:** Não precisa histórico para treinar  

---

## 📚 Arquivos de Referência

- `DOCUMENTACAO_COMPLETA.md` — Explicação profunda (para estudar antes)
- `GUIA_APRESENTACAO.md` — Roteiro de apresentação (para seguir no dia)
- `PERGUNTAS_TECNICAS.md` — Perguntas e respostas (para preparar)
- Este arquivo — Resumo rápido (para revisar 5 min antes)

---

**Você entende este projeto em profundidade. Boa apresentação! 🎓✨**

