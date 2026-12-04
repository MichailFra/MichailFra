## Hi, I'm Michail 👋

5th-year Electrical and Computer Engineering student at the **National Technical University of Athens (NTUA)**,
focused on **AI/ML**, **software engineering** and **biomedical engineering**.

I like building AI systems that are useful *and* safe: agents that respect legal and security constraints,
models evaluated honestly, and software that works end to end.

🎓 Lab assistant, Programming (C++), NTUA ECE, 2025–2026  
🏆 IEEE CS Competitive Programming member

### 🚀 Featured projects

**[Clinical Notes RAG Q&A Assistant](https://github.com/MichailFra/ClinicalRagAssistant)** · *personal project* · Python, LangChain, Hugging Face, Qdrant, Gemini API, Pydantic, Whisper
- Built a RAG pipeline that answers questions about patients' clinical notes, using Hugging Face embeddings and a Qdrant vector database.
- Used the Gemini API with Pydantic to return structured answers with sources. Integrated speech recognition in English and German using Whisper and evaluated the system on 17 questions, all answered correctly.

**[Prova](https://github.com/MichailFra/prova): agentic AI for outbound contract renewal calls** · *Gen AI Summit Hackathon, team of 5* · Python, FastAPI, SQLite, Gemini Live, MCP
- Agentic AI system that processes company files, prioritises customers and makes outbound calls in Greek for
  insurance policy renewals within legal constraints.
- Built the setup agent's file ingestion and setup workflow with prompt-injection safeguards, and implemented
  consent-based call routing and prioritisation.
- Tested that the system blocks unauthorised actions, using adversarial tests with malicious instructions planted
  in documents.

**[NTUA Map](https://github.com/NikosSmyrnakis/NTUA-MAP): campus navigation app with AI assistant** · *team project* · Flutter, Firebase, Gemini API, Figma
- Integrated an AI assistant using the Gemini API, grounded in a structured reference file to answer questions on
  course and exam schedules and other campus information.
- Collaborated to design the UI/UX in Figma and implement it in Flutter, featuring interactive maps, live location, voice search,
  NFC check-ins, a gamified rewards system and Firebase authentication.

**[EEG sleep–wake classification](https://github.com/MichailFra/eeg-sleep-wake-state-classification)** · *team project* · Python, scikit-learn, PyTorch, MNE
- Preprocessed Sleep-EDF EEG recordings with signal filtering and spectral feature extraction (Welch's method).
- Trained and compared classical ML models and CNN, GRU and Transformer networks, using subject-independent
  5-fold cross-validation and appropriate evaluation metrics, in collaboration with fellow students.

**[Hospital database](https://github.com/MichailFra/Hospital_DB)** · *team of 3* · MySQL/MariaDB, Node.js, Express
- Co-designed a relational database with 27 tables covering staffing, triage, admissions, ICD-10 diagnoses,
  DRG-based billing and EMA-coded prescriptions, and 15 SQL queries for hospital reporting and analysis.
- Implemented 28 triggers and stored procedures enforcing shift composition and rest periods, room and staff
  overlap checks, cyclic-supervision prevention and allergy checks.
- Added indexes and assessed query performance with `EXPLAIN ANALYZE`.

### 🔬 Other work

**Greek vs English in vision-language models** · *ongoing research* · PyTorch
- Investigating why vision-language models perform differently in Greek and English, using fixed images and
  semantically equivalent captions while accounting for tokenisation differences.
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

- **Languages:** Python · C++ · SQL · Bash · Dart · JavaScript
- **ML / AI:** PyTorch · PyTorch Geometric · TensorFlow/Keras · scikit-learn · NumPy · pandas · SciPy · LLM APIs
- **Software:** Linux · Git · Flutter · Firebase · MySQL/MariaDB · SQLite · FastAPI

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/michail-frantzeskakis-b7ba232b3/)
