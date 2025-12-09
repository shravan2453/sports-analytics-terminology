# Sports Predictor AI + RAG Chatbot

## Project Goal

**Can we predict NBA Finals appearances from regular season statistics, and build an intelligent assistant to help users understand sports terminology?** This project answers both questions by combining predictive machine learning with retrieval-augmented generation (RAG) to create a comprehensive sports analytics toolkit. Our end goal is a one-stop shop for sports analytics and terminology; due to time constraints modeling was only possible on basketball data, but future directives include a variety of sports modeling aspects.

---

## What it Does

This project is a unified sports analytics platform with two complementary components. The **NBA Finals Prediction Model** uses 25 years of historical NBA team statistics (2000-2024) to predict whether a team will reach the Finals based on their regular season performance; it engineers 60+ advanced basketball features (Four Factors, efficiency metrics, pace analysis, shooting profiles) and trains multiple classifiers (SVM, Decision Tree, XGBoost) with SMOTE oversampling to handle class imbalance, hyperparameter tuning via cross-validation, and feature importance analysis to identify the most predictive statistics. The **Sports RAG Chatbot (WhistleBot)** is an AI-powered assistant that answers questions about sports terminology across 7 sports (Basketball, Football, Baseball, Hockey, Soccer, Golf, Tennis) by scraping Wikipedia glossaries, embedding them with OpenAI's text-embedding-3-small model, storing them in a ChromaDB vector database, and using GPT-4o-mini with LangChain's RAG pipeline to generate accurate, context-aware responses through a Gradio chat interface.

---

## Quick Start

**Step 1: Install dependencies**
```bash
pip install -r requirements.txt
```

**Step 2: Set up API key** (for chatbot only)
```bash
echo "OPENAI_API_KEY=sk-your-key-here" > .env
```

**Step 3: Run NBA Prediction Model**
- Open `nba_model_path/nba_modeling.ipynb` in Jupyter
- Run all cells to train models and view results

**Step 4: Run Sports Chatbot**
- Open `sports_chatbot/sports_rag_bot.ipynb` in Jupyter
- Run all cells to launch the Gradio chat interface

For detailed instructions, see [SETUP.md](SETUP.md).

---

## Video Links

- **Demo Video**: [https://drive.google.com/file/d/1jh1d13Dp1kQKC2xCgZjqs6u02d3Q-fmK/view?usp=sharing]
- **Technical Walkthrough**: [https://drive.google.com/file/d/1agXnlrFCBfL84kJL3-drTeaOkqe_fmmL/view?usp=sharing]

---

## Evaluation

### NBA Finals Prediction Model - Quantitative Results

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| Baseline (DummyClassifier) | 87.7% | 0.083 | 0.077 | 0.080 | 0.507 |
| SVM (Feature Engineered) | 93.0% | 0.000 | 0.000 | 0.000 | 0.902 |
| Decision Tree | 87.7% | 0.083 | 0.077 | 0.080 | 0.507 |
| Base XGBoost | 93.6% | 0.600 | 0.231 | 0.333 | 0.924 |
| XGBoost Tuned (No SMOTE) | 89.3% | 0.294 | 0.385 | 0.333 | 0.658 |
| **XGBoost + SMOTE (318 Features)** | **90.4%** | **0.353** | **0.462** | **0.400** | **0.921** |
| XGBoost + SMOTE (Top 35 Features) | 91.4% | 0.364 | 0.308 | 0.333 | 0.891 |

**Training Time Comparison:**
| Model | HP Tuning Time | Training Time | Features |
|-------|----------------|---------------|----------|
| XGBoost + SMOTE (All Features) | 282.8 sec (4.7 min) | 1.58 sec | 318 |
| XGBoost + SMOTE (Top 35 Features) | 30.5 sec (0.5 min) | 0.34 sec | 35 |
| **Time Savings** | **89.2% faster** | **78.8% faster** | **89% fewer features** |

**Key Findings:**
- **XGBoost with SMOTE oversampling (all 318 features)** achieved the best F1 score (0.400) and recall (0.462)
- High accuracy (~90%) across all models reflects class imbalance—only ~7% of teams (50 out of 746) reach the Finals
- **Recall is the critical metric** for this problem; SVM achieves 93% accuracy but 0% recall (predicts "no Finals" for everything)
- Feature selection (top 35 features) reduced hyperparameter tuning time by **89.2%** with modest F1 drop (0.400 → 0.333)
- **Most important features**: `ranked_win_pct_squared`, `W_RANK`, `TOP4_SEED_INDICATOR`, `late_season_pct`, `conf_strength`, `OREB_PCT_FF`

**Top 10 Most Predictive Features:**
1. `ranked_win_pct_squared` - Win percentage squared (emphasizes top teams)
2. `W_RANK` - Win ranking among all teams
3. `TOP4_SEED_INDICATOR` - Binary flag for top-4 seeds
4. `late_season_pct` - Late season form proxy
5. `L_RANK` - Loss ranking
6. `conf_strength` - Conference strength proxy
7. `OREB_PCT_FF` - Offensive rebounding (Four Factors)
8. `PLUS_MINUS` - Point differential
9. `NET_RATING_RANK` - Net rating ranking
10. `OFF_RATING` - Offensive efficiency

### Sports RAG Chatbot - Qualitative Evaluation

| Metric | Result |
|--------|--------|
| Sports Covered | 7 (Basketball, Football, Baseball, Hockey, Soccer, Golf, Tennis) |
| Terms Indexed | ~2,000+ from Wikipedia glossaries |
| Response Quality | Accurate, concise (2-3 sentences), sport-specific |
| Conversational Context | Supports multi-turn follow-up questions |
| Response Time | <2 seconds typical |

**Qualitative Outcomes:**
- Successfully retrieves relevant sports terminology definitions
- Handles follow-up questions (e.g., "What sport is that?") using conversation history
- Provides sport-specific context in responses (identifies which sport a term belongs to)
- Gracefully handles unknown terms by acknowledging information gaps

---

## Project Structure

```
sports-predictor-ai/
├── nba_model_path/
│   ├── data/                      # Season CSV files (2000-2025)
│   ├── nba_data_preparation.ipynb # Fetches data from NBA API
│   └── nba_modeling.ipynb         # Complete ML pipeline
├── sports_chatbot/
│   ├── chroma_db/                 # Vector store (auto-generated)
│   └── sports_rag_bot.ipynb       # RAG chatbot with Gradio UI
├── requirements.txt               # Python dependencies
├── SETUP.md                       # Detailed installation guide
├── ATTRIBUTION.md                 # Credits and data sources
└── .env                           # API keys (create this)
```

---

## Documentation

- **[SETUP.md](SETUP.md)** - Step-by-step installation and setup instructions
- **[ATTRIBUTION.md](ATTRIBUTION.md)** - Credits, data sources, and AI assistance disclosure

---

*December 2025*
