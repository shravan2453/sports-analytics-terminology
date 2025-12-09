# Attribution & Credits

This document provides detailed attributions for all data sources, tools, libraries, and AI assistance used in this project.

---

## 🤖 AI Assistance

### Code Formatting & Organization
- **AI Tool Used**: Claude (Anthropic) via Cursor IDE
- **Purpose**: AI assistance was used for:
  - Code formatting and organization
  - Debugging errors and version compatibility issues
- **Note**: All core logic, feature engineering decisions, and model selection were human-directed. AI assisted with presentation and documentation clarity.

### Documentation Generation
- This README and SETUP.md were drafted with AI assistance
- Content was reviewed and verified for accuracy

---

## Data Sources

### NBA Team Statistics
- **Source**: [NBA Stats API](https://www.nba.com/stats/) via [nba_api](https://github.com/swar/nba_api)
- **Data Retrieved**: Regular season team statistics (2000-2025)
- **Statistics Include**:
  - Basic stats: Points, rebounds, assists, steals, blocks, field goals, etc.
  - Advanced stats: Offensive/Defensive Rating, Net Rating, Pace, True Shooting %, etc.
- **License**: Data is publicly available from NBA.com; usage subject to NBA's terms of service
- **Attribution**: NBA and the NBA team identifications are trademarks of NBA Properties, Inc.

### Sports Glossaries (RAG Chatbot)
- **Source**: [Wikipedia](https://www.wikipedia.org/)
- **Pages Used**:
  - [Glossary of basketball terms](https://en.wikipedia.org/wiki/Glossary_of_basketball_terms)
  - [Glossary of American football](https://en.wikipedia.org/wiki/Glossary_of_American_football)
  - [Glossary of baseball terms](https://en.wikipedia.org/wiki/Glossary_of_baseball_terms)
  - [Glossary of ice hockey terms](https://en.wikipedia.org/wiki/Glossary_of_ice_hockey_terms)
  - [Glossary of association football terms](https://en.wikipedia.org/wiki/Glossary_of_association_football_terms)
  - [Glossary of golf](https://en.wikipedia.org/wiki/Glossary_of_golf)
  - [Glossary of tennis terms](https://en.wikipedia.org/wiki/Glossary_of_tennis_terms)
- **License**: Wikipedia content is available under [Creative Commons Attribution-ShareAlike 3.0](https://creativecommons.org/licenses/by-sa/3.0/)
- **Usage**: Glossary terms are scraped, embedded, and used for retrieval-augmented generation

### NBA Finals Historical Results
- **Source**: Historical NBA Finals results are public knowledge
- **Years Covered**: 1996-2025
- **Usage**: Used as target variable (FINALS) for prediction model

---

## Libraries & Frameworks

### Machine Learning & Data Science
| Library | Version | License | Purpose |
|---------|---------|---------|---------|
| [pandas](https://pandas.pydata.org/) | Latest | BSD-3-Clause | Data manipulation |
| [numpy](https://numpy.org/) | Latest | BSD-3-Clause | Numerical computing |
| [scikit-learn](https://scikit-learn.org/) | Latest | BSD-3-Clause | ML models, preprocessing |
| [XGBoost](https://xgboost.readthedocs.io/) | Latest | Apache-2.0 | Gradient boosting classifier |
| [imbalanced-learn](https://imbalanced-learn.org/) | Latest | MIT | SMOTE oversampling |
| [matplotlib](https://matplotlib.org/) | Latest | PSF-based | Visualization |

### LangChain & AI Stack
| Library | Version | License | Purpose |
|---------|---------|---------|---------|
| [LangChain](https://langchain.com/) | 0.3.12 | MIT | RAG pipeline framework |
| [langchain-openai](https://python.langchain.com/) | 0.3.19 | MIT | OpenAI integration |
| [langchain-chroma](https://python.langchain.com/) | 0.2.4 | MIT | ChromaDB integration |
| [ChromaDB](https://www.trychroma.com/) | 1.3.5 | Apache-2.0 | Vector database |
| [OpenAI](https://openai.com/) | 1.109.1 | MIT | LLM and embeddings API |

### Web Scraping & Utilities
| Library | Version | License | Purpose |
|---------|---------|---------|---------|
| [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/) | 4.14.3 | MIT | HTML parsing |
| [requests](https://requests.readthedocs.io/) | Latest | Apache-2.0 | HTTP requests |
| [lxml](https://lxml.de/) | Latest | BSD-3-Clause | XML/HTML processing |
| [python-dotenv](https://github.com/theskumar/python-dotenv) | 1.2.1 | BSD-3-Clause | Environment variables |
| [pydantic](https://pydantic.dev/) | 2.12.4 | MIT | Data validation |

### User Interface
| Library | Version | License | Purpose |
|---------|---------|---------|---------|
| [Gradio](https://gradio.app/) | 6.1.0 | Apache-2.0 | Chat interface |

### Data Collection
| Library | Version | License | Purpose |
|---------|---------|---------|---------|
| [nba_api](https://github.com/swar/nba_api) | Latest | MIT | NBA Stats API wrapper |

---

## API Services

### OpenAI API
- **Service**: OpenAI Platform
- **Models Used**:
  - `gpt-4o-mini` - Chat completions for RAG responses
  - `text-embedding-3-small` - Document embeddings for vector search
- **Website**: https://platform.openai.com/
- **Terms**: Subject to OpenAI's [Terms of Use](https://openai.com/policies/terms-of-use)

### NBA Stats API
- **Service**: stats.nba.com (unofficial access via nba_api)
- **Data**: Team-level regular season statistics
- **Note**: This is an unofficial API wrapper; not affiliated with the NBA

---

## References & Inspiration

### Basketball Analytics
- Oliver, Dean. *Basketball on Paper* (2004) - Four Factors framework
- NBA Advanced Stats methodology documentation
- Basketball-Reference.com statistical glossaries

### Machine Learning
- scikit-learn documentation and examples
- XGBoost documentation and tutorials
- Imbalanced-learn SMOTE methodology

### RAG Architecture
- LangChain documentation and tutorials
- ChromaDB documentation
- OpenAI Cookbook examples

---

## ⚖️ License Compliance

All libraries used in this project are open source with permissive licenses (MIT, BSD, Apache-2.0). This project complies with the terms of all included libraries.

---

## Acknowledgments

- **Wikipedia Contributors** - For maintaining comprehensive sports glossaries
- **NBA Stats** - For providing publicly accessible team statistics
- **Open Source Community** - For the excellent ML and NLP libraries
- **Anthropic/Claude** - For AI assistance in code organization and documentation

---

*Last Updated: December 2025*
