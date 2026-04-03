# 📊 Análise Comparativa de Perfil de Candidatos em Processo Seletivo para Bolsas

**Análise estatística de 3.000 candidatos** em um processo seletivo para bolsas, identificando disparidades demográficas e padrões de seleção.

---

## 📋 Conteúdo do Projeto

- **Notebook Principal**: `Analise_Processo_Seletivo.ipynb`
- **Visualizações**: 4 gráficos principais (Baseline, Categorias, Deficiências, Heatmaps)
- **Relatório Completo**: `Relatorio_Analise_ProcessoSeletivo_13696050.pdf`

---

## 🎯 Objetivo

Comparar o perfil demográfico de candidatos selecionados versus não selecionados, identificando:
- Disparidades por sexo
- Disparidades por raça-cor
- Disparidades por orientação sexual
- Inclusão de pessoas com deficiência
- Diferenças etárias

---

## 📊 Principais Achados

### Taxa Geral de Seleção
- **64.23%** dos candidatos foram selecionados (1.927 de 3.000)

### Análises por Variável

| Variável | Teste | p-valor | Significância |
|----------|-------|---------|---------------|
| **Sexo** | Chi-quadrado | 0.791 | ❌ Não Significante |
| **Orientação Sexual** | Chi-quadrado | 0.816 | ❌ Não Significante |
| **Raça-Cor** | Chi-quadrado | <0.001 | ✅ **SIGNIFICANTE** |
| **Deficiência** | Chi-quadrado | 0.643 | ❌ Não Significante |
| **Idade** | Mann-Whitney U | 0.228 | ❌ Não Significante |

### 🔴 Descoberta Importante: Disparidade por Raça-Cor

A **raça-cor é a única variável com associação estatisticamente significante** (p < 0.05) com a taxa de seleção:

```
Raça Preta:        79.0% selecionada
Raça Parda:        72.3% selecionada
Raça Amarela:      52.4% selecionada
Raça Branca:       57.0% selecionada
Prefiro não informar: 68.0% selecionada
Indígena:          33.3% selecionada
```

---

## 📈 Variáveis Analisadas

### Demográficas
- **Sexo**: Feminino (52.47%), Masculino (47.53%)
- **Orientação Sexual**: Heterossexual (61.70%), Bissexual (20.67%), Homossexual (9.13%), Others
- **Raça-Cor**: Branca, Parda, Preta, Amarela, Não informada, Indígena
- **Idade**: variação de 17 a 62 anos (média: 22.36 anos)
- **Deficiência**: 96.20% sem deficiência, 3.80% com deficiência

---

## 📝 Metodologia

### Técnicas Utilizadas
1. **Análise Descritiva**: Distribuições de frequência, medidas de tendência central
2. **Análise Comparativa**: Tabelas de contingência, taxa de seleção por grupo
3. **Testes Inferenciais**: 
   - **Chi-quadrado** para variáveis categóricas
   - **Mann-Whitney U** para variáveis contínuas
4. **Análise de Risco**: Odds Ratio (OR) e Risco Relativo (RR)

### Amostra
- **Total**: 3.000 candidatos
- **Selecionados**: 1.927 (64.23%)
- **Não selecionados**: 1.073 (35.77%)

---

## 📊 Visualizações

### Figura 1: Distribuição de Seleção e Idade
- Distribuição de candidatos selecionados vs não selecionados
- Taxa de seleção por sexo
- Histogramas e boxplots de idade

### Figura 2: Taxa de Seleção por Orientação Sexual e Raça-Cor
- Gráficos de barras horizontais por categoria
- Distribuição demográfica

### Figura 3: Análise de Deficiências
- Distribuição de tipos de deficiência
- Taxa de seleção para pessoas com deficiência
- Comparação com vs sem deficiência

### Figura 4: Heatmaps de Proporções
- Heatmaps para Sexo, Raça-cor, Orientação Sexual, Deficiência
- Percentuais de seleção/não seleção por categoria

---

## 💡 Recomendações

1. **Revisar critérios de seleção** para garantir equidade
2. **Investigar disparidades por raça-cor** com profundidade
3. **Implementar monitoramento contínuo** de indicadores de diversidade
4. **Coletar dados adicionais**: socioeconômicos, acadêmicos, de origem
5. **Documentar decisões** de seleção para auditoria futura
6. **Realizar análises complementares**: Regressão logística, análise de interação entre variáveis

---

## 📚 Análises Adicionais Possíveis

Com dados complementares, seria possível realizar:
- Análise de renda familiar/classe social
- Correlação com desempenho acadêmico (notas, histórico escolar)
- Comparação de instituições de origem (pública vs privada)
- Análise de experiência prévia (bolsas anteriores)
- **Regressão logística** para modelar probabilidade de seleção
- **Clustering** para identificar perfis de candidatos
- **Análise temporal** de padrões de seleção

---

## 🛠️ Como Usar

### Executar o Notebook
```bash
jupyter notebook Analise_Processo_Seletivo.ipynb
```

### Dependências
```bash
pip install pandas numpy matplotlib seaborn scipy reportlab
```

---

## 📄 Autor

**Lucas de Aguiar**  
Número USP: 13696050  
Data: 2 de Abril de 2026

---

## 📌 Estrutura do Repositório

```
Case-USP/
├── README.md (este arquivo)
├── Analise_Processo_Seletivo.ipynb (análise completa)
├── Relatorio_Analise_ProcessoSeletivo_13696050.pdf (relatório final)
├── Visualizacao_1_Baseline.png (gráfico 1)
├── Visualizacao_2_Categoricas.png (gráfico 2)
├── Visualizacao_3_Deficiencias.png (gráfico 3)
├── Visualizacao_4_Heatmap.png (gráfico 4)
└── .gitignore
```

---

## ⚠️ Importante

Este é um **caso de estudo acadêmico** para análise de disparidades em processos de seleção. As recomendações visam melhorar a **equidade** e a **transparência** do processo, não criticar decisões passadas.

---

## 📞 Contato

Para dúvidas sobre a análise, consulte o relatório PDF incluído ou revise o notebook Jupyter.

