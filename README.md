Project Title:
Early Detection of Depression Risk from Text Using Machine Learning and Transformer Models

Execution Environment:
Google Colab (Python)

Code Link:
https://colab.research.google.com/drive/1gmu7bzrHhZHMi8GL7h-twFrEXwGLp27Q?usp=sharing

Dataset:
Suicide Watch Dataset (Kaggle)
https://www.kaggle.com/datasets/nikhileswarkomati/suicide-watch

Execution Steps:

Installed required libraries:
pandas, numpy, scikit-learn, matplotlib, transformers, datasets, torch, kagglehub
Downloaded dataset using KaggleHub
Loaded dataset using pandas
Performed preprocessing:
Lowercasing
Removing special characters and URLs
Cleaning text
Trained traditional models:
Logistic Regression
Support Vector Machine (SVM)
(using TF-IDF features)
Trained LLM model:
DistilBERT (Transformer)
Fine-tuned using HuggingFace Trainer
Evaluated models using:
Accuracy
Precision
Recall
F1-score
Generated outputs:
Classification reports
Model comparison graph
Sample predictions

Key Result:
DistilBERT achieved the best performance (97% accuracy and F1-score), outperforming traditional models.

Notes:

GPU was used for faster training
Warnings during model loading are expected

LLM Usage Statement:
LLM-based tools were used only for coding assistance. All execution and results were generated independently.

Authors:
Arjun Vooturi
Chenna Keshava Reddy Kodidala
