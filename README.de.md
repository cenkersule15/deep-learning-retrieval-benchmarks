# Deep Learning & Retrieval Benchmarks

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [Polski](README.pl.md)

Vier Experimente zur Bildklassifikation, Zeitreihenanalyse, Modellierung tabellarischer Daten und dokumentengestützten Fragebeantwortung.

## Experimente

- [CNN](notebooks/01_fashion_mnist_cnn.ipynb) — Fashion-MNIST: Mini-VGG erreichte **91,35 % Testgenauigkeit**. Enthält Architektur- und Optimierervergleiche, eine Konfusionsmatrix und Grad-CAM.
- [LSTM](notebooks/02_time_series_lstm.ipynb) — AAPL-Zeitreihe: LSTM-Autoencoder und rekurrente Prognose mit chronologischer Aufteilung. In diesem Lauf übertrafen die Modelle in den Hauptvergleichen die einfachen Referenzmethoden nicht.
- [MLP](notebooks/03_adult_income_mlp.ipynb) — Adult Census Income: Das MLP wurde auf Validierungsdaten ausgewählt. Auf dem separaten Testsatz: **F1: 0,6971; ROC-AUC: 0,9107; Average Precision: 0,7798**.
- [RAG](notebooks/04_retrieval_augmented_generation.ipynb) — RAG: MiniLM, FAISS und FLAN-T5 mit fiktiven Dokumenten. Bei sieben beantwortbaren Fragen betrug die mittlere Abdeckung der Referenztokens **0,119 ohne Kontext, 0,929 für die rohe Modellausgabe mit Retrieval und 1,000 für die Ebene mit Quellenzitaten** (k=3). Bei der einzigen Frage ohne Beleg enthielt sich das System. Lexikalische Abdeckung ist kein Maß für Antwortgenauigkeit.

## Ausführung

Jedes Notebook einzeln in Colab oder Jupyter öffnen und von oben nach unten ausführen. Die Bild- und Zeitreihenexperimente nutzen TensorFlow/Keras, das Tabellenexperiment nutzt scikit-learn. Für Daten und Abhängigkeiten kann Internetzugang erforderlich sein. Gespeicherte Ausgaben dokumentieren die berichteten Läufe. Die explorativen Ergebnisse sind keine Garantie für Generalisierbarkeit und nicht für Finanz- oder Einkommensentscheidungen gedacht. Für RAG empfiehlt sich Colab mit GPU und Internetzugang zum Laden der Modellgewichte.
