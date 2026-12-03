# Laura Ortega

**Machine learning for music, audio and the brain**

Barcelona · [Email](mailto:laura.ortega.garre@gmail.com) · [Website](https://lauraortegagarre.com/) · [LinkedIn](https://www.linkedin.com/in/laura-ortega-338014357/)

I study how models of musical structure and audio representations relate to what listeners and performers do. Current work covers EEG responses to musical surprise in Bach and audio models of flamenco grounded in its theory. I care about evaluation: leakage checks, piece-wise and temporal validation, permutation tests, and reporting what did not work.

## Research

**surprisal-eeg** (in progress, code on request). Does note-level musical surprise explain EEG responses to Bach? 24 GRU sequence models in PyTorch and temporal response functions in MNE, with cross-validation nested by piece. Pitch surprisal from the augmented GRU improved EEG prediction in 16 of 20 listeners (Cohen's d = 1.15), more than IDyOM or IDyOMpy, and held across seeds. The rhythm result did not.

**[flamenco-classifier](https://github.com/1lauraog15-cloud/flamenco-classifier)**. Four flamenco *palos* from audio, with features based on mode, cadence and the 12-beat compás. Random Forest on 40 cante100 recordings: cross-validated F1-macro 0.645 ± 0.115 on one split, 0.61 on average over 20 splits. Includes a working note on why standard tempo estimation fails on flamenco. [Live demo](https://flamenco-palo-classifier.streamlit.app/)

**[cante-embeddings](https://github.com/1lauraog15-cloud/cante-embeddings)**. Who is singing, independently of the palo. Triplet-loss projection head on pretrained OpenL3 features, 109 recordings. Closed-set verification AUC 0.80, with a dataset confound measured and documented.

## Engineering

**[disruption-api](https://github.com/1lauraog15-cloud/disruption-api)**. REST API for airline disruption tracking on synthetic data: Flask, PostgreSQL, Alembic, Celery, Docker, tests and CI.

## Applied machine learning

**[customer-segmentation-clustering](https://github.com/1lauraog15-cloud/customer-segmentation-clustering)**. 68,300 customer profiles from 951,668 transactions; K-Means, hierarchical clustering, PCA and t-SNE.

**Student dropout prediction** (report not public). XGBoost and a neural network on 25,059 students; traced a too-good ROC-AUC of 0.993 to leakage from imputed records.

**Customer review analysis** (client under NDA). BERTopic, LDA, transformer emotion classification and a local LLM for theme labelling.

## Tools

PyTorch, scikit-learn, XGBoost, Keras, Hugging Face  
librosa, OpenL3, MNE-Python  
Python, SQL, PostgreSQL, Flask, Docker, GitHub Actions, pytest

## Education

- Data Science with Machine Learning & AI Career Accelerator, University of Cambridge PACE (in progress)
- Master's in Neuromusic, UCAM (título propio, 60 ECTS)
- Master's in Advanced Artistic Studies in Flamenco, Flamenco Piano, ESMUC (9.5/10)
- Título Superior in Piano Performance, Musical Arts, Madrid (9/10)

I am looking for a PhD position in machine learning for music and audio.
