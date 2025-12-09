# 🏀 Setup Guide

Follow these step-by-step instructions to set up and run both components of this project:
1. **NBA Finals Prediction Model** - Machine learning model to predict Finals appearances
2. **Sports RAG Chatbot (WhistleBot)** - AI-powered sports terminology assistant

---

## Prerequisites

### Required Software
- **Python 3.10+** (3.12 recommended)
- **pip** for package installation
- **Jupyter Notebook** or **VS Code** with Jupyter extension

### Required API Keys
- **OpenAI API Key** - Required for the RAG chatbot (embeddings and chat)
  - Get one at: https://platform.openai.com/api-keys

---

## Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/sports-predictor-ai.git
cd sports-predictor-ai
```

---

## Step 2: Create Virtual Environment (Recommended)

```bash
# Create virtual environment
python -m venv sportsrag

# Activate it
# On macOS/Linux:
source sportsrag/bin/activate

# On Windows:
sportsrag\Scripts\activate
```

---

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

This installs all required packages including:
- **Data Science**: pandas, numpy, scikit-learn, xgboost, imbalanced-learn, matplotlib
- **LangChain Stack**: langchain, langchain-openai, langchain-chroma, chromadb
- **Web Scraping**: beautifulsoup4, requests, lxml
- **UI**: gradio
- **Utilities**: python-dotenv, pydantic

---

## Step 4: Set Up API Keys

### For the RAG Chatbot (Required)

Create a `.env` file in the project root:

```bash
# Create .env file
echo "OPENAI_API_KEY=your_openai_api_key_here" > .env
```

Or manually create a file named `.env` with:
```
OPENAI_API_KEY=sk-your-actual-key-here
```

⚠️ **Important**: Never commit your `.env` file to version control!

---

## Step 5: Data Setup (For NBA Prediction Model)

### Option A: Use Existing Data
The data files are already included in `nba_model_path/data/`:
```
nba_model_path/data/
├── data_2000.csv
├── data_2001.csv
├── ...
└── data_2025.csv
```

### Option B: Fetch Fresh Data from NBA API
Run the data preparation notebook to fetch the latest data:

1. Open `nba_model_path/nba_data_preparation.ipynb`
2. Run all cells (this may take several minutes due to API rate limits)
3. CSV files will be saved to `nba_model_path/data/`

---

## Running the Projects

### NBA Finals Prediction Model

1. **Open the modeling notebook**:
   ```
   nba_model_path/nba_modeling.ipynb
   ```

2. **Run all cells** to:
   - Load and merge 25 years of NBA data (2000-2024)
   - Create baseline model (DummyClassifier)
   - Engineer 60+ advanced basketball features
   - Train and compare models (SVM, Decision Tree, XGBoost)
   - Apply SMOTE oversampling for class imbalance
   - Perform hyperparameter tuning
   - Select top 35 features and compare performance

3. **Expected outputs**:
   - Model performance metrics (Accuracy, Precision, Recall, F1, ROC-AUC)
   - Confusion matrices
   - Feature importance plots
   - Training time comparisons

### 🤖 Sports RAG Chatbot 

1. **Ensure your `.env` file has the OpenAI API key**

2. **Open the chatbot notebook**:
   ```
   sports_chatbot/sports_rag_bot.ipynb
   ```

3. **Run all cells** to:
   - Install required packages (if needed)
   - Scrape sports glossaries from Wikipedia
   - Create embeddings with OpenAI's text-embedding-3-small
   - Build ChromaDB vector store
   - Create RAG chain with GPT-4o-mini
   - Launch Gradio chat interface

4. **Access the chatbot**:
   - Public URL: A shareable link will be generated (expires in 72 hours)

5. **Ask questions like**:
   - "What is a three point play?"
   - "What is a hole in one?"
   - "What is a hat trick?"
   - "What sport is that?" (follow-up questions work!)

---

## Troubleshooting

### "ModuleNotFoundError: No module named 'langchain'"
```bash
pip install --upgrade langchain langchain-openai langchain-chroma chromadb
```

### "OPENAI_API_KEY not found"
- Ensure `.env` file exists in project root
- Check the key format: `OPENAI_API_KEY=sk-...`
- Restart the Jupyter kernel after creating `.env`

### "langchain_core.pydantic_v1" error
This is a version mismatch. Run:
```bash
pip install --upgrade langchain langchain-core langchain-openai pydantic
```

### NBA API rate limiting
The data preparation notebook includes delays between API calls. If you still get rate limited:
- Wait a few minutes and try again
- Reduce the number of years fetched

### ChromaDB telemetry errors
These warnings can be safely ignored:
```
Failed to send telemetry event...
```

---

## Project Structure

```
sports-predictor-ai/
├── nba_model_path/
│   ├── data/                    # NBA season CSV files
│   ├── nba_data_preparation.ipynb   # Fetch data from NBA API
│   └── nba_modeling.ipynb          # ML model training & evaluation
├── sports_chatbot/
│   ├── chroma_db/               # Vector store (created on first run)
│   └── sports_rag_bot.ipynb     # RAG chatbot with Gradio UI
├── .env                         # API keys (create this!)
├── requirements.txt             # Python dependencies
├── SETUP.md                     # This file
├── ATTRIBUTION.md               # Credits and sources
└── README.md                    # Project overview
```

---

## Notes

- **No external services required** besides the OpenAI API
- **All processing runs locally** in Jupyter notebooks
- **Vector store is persisted** - you don't need to re-embed data on every run
- **Gradio provides a shareable link** for demo purposes

---

## Support

If you encounter issues:
1. Check the Troubleshooting section above
2. Ensure all dependencies are installed correctly
3. Verify your API key is valid and has credits
