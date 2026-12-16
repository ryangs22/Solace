---
title: "Arquitetura e Estrutura de Pastas — SOLACE"
description: "Organização técnica das camadas de Ciência de Dados (ML Pipeline), Backend (FastAPI) e Frontend (Next.js) do projeto SOLACE."
---

# 🏗️ Arquitetura & Estrutura do Projeto — SOLACE

O repositório do **SOLACE** é dividido em três camadas independentes (`ml-pipeline`, `backend` e `frontend`) para isolar o treinamento e a experimentação dos modelos de Machine Learning da API de inferência e da interface do usuário.

---

## 📁 Árvore de Diretórios

```text
Solace/
├── ml-pipeline/                        # Laboratório de Ciência de Dados e Treinamento
│   ├── data/
│   │   ├── raw/                        # CSVs originais baixados (Kaggle) - não alterados
│   │   │   ├── dass21_mental.csv
│   │   │   ├── sleep_health.csv
│   │   │   └── mental_text_nlp.csv
│   │   └── processed/                  # CSVs limpos após tratamento com Pandas
│   ├── notebooks/                      # Exploração visual e prototipagem (Jupyter)
│   │   ├── 01_eda_analise_exploratoria.ipynb
│   │   └── 02_comparacao_modelos.ipynb
│   ├── src/                            # Scripts Python limpos e reproduzíveis
│   │   ├── preprocess.py               # Limpeza, encoding e divisão treino/teste
│   │   ├── train_mental.py             # Treina XGBoost/RF (Ansiedade/Estresse) + SHAP
│   │   ├── train_sleep.py              # Treina modelo de Qualidade do Sono
│   │   ├── train_nlp.py                # Treina TF-IDF + Regressão Logística (Desabafo)
│   │   └── generate_plots.py           # Gera e salva gráficos PNG (Matplotlib/Seaborn)
│   ├── artifacts/                      # Arquivos finais exportados (consumidos pelo backend)
│   │   ├── mental_model.joblib
│   │   ├── sleep_model.joblib
│   │   ├── nlp_model.joblib
│   │   ├── tfidf_vectorizer.joblib
│   │   └── metrics_summary.json        # Acurácia, F1-Score e dados para exibir no front
│   ├── reports/                        # Imagens .png geradas para o README e portfólio
│   │   ├── correlation_heatmap.png
│   │   ├── feature_importance_shap.png
│   │   └── model_comparison.png
│   └── requirements.txt                # pandas, numpy, scikit-learn, xgboost, shap, matplotlib, seaborn, joblib
│
├── backend/                            # API FastAPI (inferência em tempo real)
│   ├── app/
│   │   ├── main.py                     # Inicialização do FastAPI + CORS + carregamento dos .joblib
│   │   ├── schemas/
│   │   │   └── prediction.py           # Modelos Pydantic (validação do JSON de entrada/saída)
│   │   ├── services/
│   │   │   ├── predictor_service.py    # Executa os 3 modelos e calcula o Score Global
│   │   │   └── shap_service.py         # Calcula o impacto de cada variável na predição
│   │   └── routers/
│   │       ├── analyze.py              # POST /api/analyze (avaliação + simulador "E se...")
│   │       └── insights.py             # GET /api/insights (métricas dos modelos e estatísticas)
│   └── requirements.txt                # fastapi, uvicorn, pydantic, joblib, scikit-learn, xgboost, shap, numpy
│
├── frontend/                           # Aplicação Next.js + TypeScript + Tailwind CSS
│   ├── src/
│   │   ├── app/
│   │   │   ├── layout.tsx
│   │   │   ├── page.tsx                # Landing / Início com propósito ético e acesso rápido
│   │   │   ├── assessment/
│   │   │   │   └── page.tsx            # Formulário em 3 etapas (Rotina, Sono, Desabafo)
│   │   │   ├── dashboard/
│   │   │   │   └── page.tsx            # Resultado preditivo, gráficos SHAP e Simulador "E se..."
│   │   │   └── data-science/
│   │   │       └── page.tsx            # Vitrine técnica: métricas, matriz de confusão e gráficos EDA
│   │   ├── components/
│   │   │   ├── assessment/
│   │   │   │   ├── StepRoutine.tsx     # Sliders de estresse, gatilhos e rotina
│   │   │   │   ├── StepSleep.tsx       # Indicadores de sono e energia
│   │   │   │   └── StepJournal.tsx     # Caixa de desabafo livre (NLP)
│   │   │   ├── dashboard/
│   │   │   │   ├── RiskGauge.tsx       # Medidor visual do Índice de Sobrecarga Emocional
│   │   │   │   ├── ShapChart.tsx       # Gráfico de barras mostrando o peso de cada fator
│   │   │   │   ├── WhatIfSimulator.tsx # Sliders interativos que recalculam o risco ao vivo
│   │   │   │   └── SupportBanner.tsx   # Acolhimento ético e contatos de apoio (CVV 188)
│   │   │   └── ui/                     # Componentes base (cards, botões, sliders)
│   │   ├── services/
│   │   │   └── api.ts                  # Chamadas tipadas para o FastAPI
│   │   └── types/
│   │       └── solace.ts               # Interfaces TypeScript das respostas da API
│   └── package.json
│
├── .gitignore                          # Ignora venv/, node_modules/, .env e CSVs pesados (>50MB)
├── ARCHITECTURE.mdx                    # Documentação da arquitetura e árvore de diretórios
└── README.md                           # Visão geral do projeto
