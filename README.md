# Deep Learning & Retrieval Benchmarks

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [Polski](README.pl.md)

Four experiments in image classification, time series, tabular modelling and retrieval-augmented question answering.

## Experiments

- [CNN](notebooks/01_fashion_mnist_cnn.ipynb) — Fashion-MNIST: Mini-VGG reached **91.35% test accuracy**. Includes architecture and optimizer comparisons, a confusion matrix and Grad-CAM.
- [LSTM](notebooks/02_time_series_lstm.ipynb) — AAPL time series: LSTM autoencoder and recurrent forecasting with chronological splits. In this run, the models did not beat the simple baselines on the primary comparisons.
- [MLP](notebooks/03_adult_income_mlp.ipynb) — Adult Census Income: an MLP was selected on validation data. Held-out **F1: 0.6971; ROC-AUC: 0.9107; average precision: 0.7798**.
- [RAG](notebooks/04_retrieval_augmented_generation.ipynb) — RAG: MiniLM embeddings, FAISS and FLAN-T5 on fictional documents. Across seven answerable questions, mean reference-token coverage was **0.119 without context, 0.929 for the raw generator with retrieval, and 1.000 for the source-quoting evidence layer** at k=3. The final system abstained on the one question without supporting evidence. Lexical coverage is not answer accuracy; this is a small demonstration.

## Run

Open one notebook at a time in Colab or Jupyter and run from top to bottom. Image and time-series experiments use TensorFlow/Keras; the tabular experiment uses scikit-learn. Internet access may be needed for dependencies and data. Saved outputs document the reported runs. These are exploratory experiments; metrics are not guarantees of generalisation or suitability for financial or income decisions. For RAG, use Colab with a GPU and internet access to download model weights.
