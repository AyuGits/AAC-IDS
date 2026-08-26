AAC-CIDS

Adaptive Agreement-Aware Cascading Intrusion Detection System for Multi-Class Network Attack Detection

AAC-CIDS is a multi-stage intrusion detection framework evaluated on the CICIDS2017 dataset. It combines:

Logistic Regression
Random Forest
XGBoost
Residual Deep Neural Network

The framework uses a weighted soft-voting ensemble and an Adaptive Decision Score based on confidence, margin, classifier agreement, and entropy. High-confidence samples are classified by the ensemble, while uncertain samples are forwarded to the deep learning stage.

Results
Metric	Result
Accuracy	88.14%
Weighted F1	0.9102
Macro F1	0.4612
Average Inference Time	~0.212 ms/sample

Dataset: CICIDS2017
Framework: TensorFlow / Scikit-learn
Platform: Google Colab
Language: Python
