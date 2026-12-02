## Hi, I'm Michail 👋

5th-year Electrical and Computer Engineering student at the **National Technical University of Athens (NTUA)**,
focused on **AI/ML**, **software engineering** and **biomedical engineering**.

I like building AI systems that are useful and safe: agents that respect legal and security constraints,
models evaluated honestly and software that works end to end.

🎓 Teaching assistant, Programming Lab (C), NTUA ECE, 2025–2026  
🏆 IEEE CS Competitive Programming member

### 🚀 Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**Prova**](https://github.com/MichailFra/prova) | Agentic AI system that processes company files, prioritises customers and makes outbound calls in Greek for insurance renewals within legal constraints. I built the file ingestion with prompt-injection safeguards, consent-based call routing and adversarial tests. *Gen AI Summit Hackathon, team of 5.* | Python · FastAPI · SQLite · Gemini Live · MCP |
| [**NTUA Map**](https://github.com/NikosSmyrnakis/NTUA-MAP) | Campus navigation app with an AI assistant, interactive maps, NFC check-ins and gamified rewards. I designed the UI/UX in Figma, implemented it in Flutter and integrated the Gemini assistant. *Team project.* | Flutter · Firebase · Gemini API · Figma |
| [**EEG Sleep–Wake Classification**](https://github.com/MichailFra/eeg-sleep-wake-state-classification) | Sleep/wake classification of EEG signals (Sleep-EDF) with spectral features, classical ML and CNN/GRU/Transformer models, evaluated with subject-independent cross-validation. *Team project.* | Python · scikit-learn · PyTorch · MNE |
| [**Hospital Database**](https://github.com/MichailFra/Hospital_DB) | Relational hospital database: 27 tables, 28 triggers and stored procedures enforcing staffing, billing and patient-safety rules, 15 analytical queries tuned with `EXPLAIN ANALYZE`. *Team of 3.* | MySQL/MariaDB · Node.js · Express |

### 🔬 Other work

**Greek vs English in vision-language models** · *ongoing research* · PyTorch
- Investigating why vision-language models perform differently in Greek and English, using fixed images and
  semantically equivalent captions while accounting for tokenization differences.
- Building an evaluation framework that compares internal representations across transformer layers and tests
  how specific hidden-state interventions affect image–text matching.

**Graph embedding benchmark** · *in progress, team project* · PyTorch Geometric, KarateClub
- Benchmarking NetLSD, FGSD and InfoGraph for graph classification and clustering on REDDIT-MULTI-12K, NCI1 and MUTAG.
- Evaluating predictive performance, runtime, memory use and robustness to randomly added or removed edges.

**Multimodal movie recommender with GNNs** · *Deep Learning course, 2026* · PyTorch, torchvision, PyTorch Geometric
- Fine-tuned ResNet18 for multi-label genre classification from posters (ROC-AUC 0.71 vs. 0.64 for a CNN trained
  from scratch) and used it to extract visual embeddings.
- Built RNN and GRU text classifiers with a custom attention mechanism on plot summaries, using class-weighted BCE
  for severe label imbalance.
- Trained GraphSAGE for link prediction on a heterogeneous user–movie graph; fusing visual and text embeddings gave
  the best result (ROC-AUC 0.936 vs. 0.922 structure-only).

**Machine learning coursework** · *2025* · scikit-learn, Keras
- Benchmarked 7 classifiers with 5-fold GridSearchCV on imbalanced weather data (F1-optimised; best MLP F1 0.65).
- Clustered EuroSAT satellite imagery with pretrained EfficientNetB0 features, raising the Adjusted Rand Index from
  0.15 (raw pixels) to 0.51.
- Analysed hyperspectral imagery (Indian Pines, 200 bands) with K-Means, Fuzzy C-Means and PCA, studying the
  trade-off between dimensionality, ARI and silhouette score.

### 🛠️ Tools I use

- **Languages:** Python · C · C++ · SQL · Dart · JavaScript
- **ML / AI:** PyTorch · PyTorch Geometric · TensorFlow/Keras · scikit-learn · NumPy · pandas · SciPy · LLM APIs (Gemini) · MCP
- **Software:** FastAPI · Flutter · Firebase · Node.js · MySQL/MariaDB · SQLite · Git · Linux

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/michail-frantzeskakis-b7ba232b3/)
