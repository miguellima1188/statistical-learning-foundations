# Formação Cientista de Dados Sênior - Trilha de 8 Semanas
## Semana 1: Estatística Moderna e Modelagem Quantitativa

Este repositório contém o progresso, implementações e análises teóricas desenvolvidas durante a **Semana 1**, focada em fundamentos estatísticos profundos e a mecânica por trás da aprendizagem de parâmetros.

### 📝 Visão Geral
Nesta semana, o objetivo é dominar como modelos "aprendem" a partir de dados reais, saindo do uso de bibliotecas *black-box* para a implementação manual de estimadores.

---

### 🟦 Dia 1: Máxima Verossimilhança (MLE) & Estimadores
**Status:** Concluído ✅

#### 🎯 Objetivos Técnicos:
- Compreender a função de Verossimilhança ($L(\theta)$) e Log-Verossimilhança ($\ell(\theta)$).
- Implementar manualmente o estimador para uma distribuição de Bernoulli.
- Calcular a incerteza estatística através da Informação de Fisher e Erro Padrão.

#### 📊 Dataset Utilizado:
- **Heart Disease UCI (Cleveland):** Análise de prevalência de doenças cardíacas.
- **Contexto:** Estimativa da probabilidade basal ($p$) de ocorrência de eventos cardíacos em uma população clínica.

#### 🛠️ Implementações Realizadas:
- [x] Função de **Log-Likelihood** customizada para dados binários.
- [x] Otimização numérica via `scipy.optimize.minimize` (Métodos Nelder-Mead e BFGS).
- [x] Cálculo da **Hessiana Inversa** para obtenção do Erro Padrão do estimador.
- [x] Construção do **Intervalo de Confiança de Wald (95%)**.

#### 🧠 Principais Insights:
- **MLE vs. Intuição:** O estimador de Máxima Verossimilhança para uma Bernoulli converge para a média aritmética da amostra, mas a abordagem via MLE permite quantificar a confiança nessa estimativa através da curvatura da função.
- **Informação de Fisher:** Quanto maior o volume de dados, mais "pontuda" é a curva de verossimilhança, resultando em menor variância e intervalos de confiança mais estreitos.
- **IC Observado:** O intervalo de $[0.4046, 0.5180]$ indica a precisão do nosso parâmetro populacional, fundamental para decisões de saúde pública.