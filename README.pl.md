# Deep Learning & Retrieval Benchmarks

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [Polski](README.pl.md)

Cztery eksperymenty dotyczące klasyfikacji obrazów, szeregów czasowych, danych tabelarycznych i odpowiedzi na pytania na podstawie dokumentów.

## Eksperymenty

- [CNN](notebooks/01_fashion_mnist_cnn.ipynb) — Fashion-MNIST: Mini-VGG uzyskał **91,35% trafności na zbiorze testowym**. Porównano architektury i optymalizatory; pokazano macierz pomyłek i Grad-CAM.
- [LSTM](notebooks/02_time_series_lstm.ipynb) — Szereg czasowy AAPL: autoenkoder LSTM i prognozowanie rekurencyjne z podziałem chronologicznym. W tej próbie modele nie przewyższyły prostych metod bazowych w głównych porównaniach.
- [MLP](notebooks/03_adult_income_mlp.ipynb) — Adult Census Income: model MLP wybrano na zbiorze walidacyjnym. Na osobnym zbiorze testowym: **F1: 0,6971; ROC-AUC: 0,9107; średnia precyzja: 0,7798**.
- [RAG](notebooks/04_retrieval_augmented_generation.ipynb) — RAG: MiniLM, FAISS i FLAN-T5 na fikcyjnych dokumentach. Dla siedmiu pytań z odpowiedzią średnie pokrycie tokenów referencyjnych wyniosło **0,119 bez kontekstu, 0,929 dla surowej odpowiedzi z wyszukiwaniem i 1,000 dla warstwy cytującej źródła** (k=3). System powstrzymał się od odpowiedzi na jedyne pytanie bez dowodu w dokumentach. Pokrycie leksykalne nie jest miarą poprawności odpowiedzi.

## Uruchomienie

Otwórz każdy notatnik osobno w Colab lub Jupyter i uruchom komórki od góry do dołu. Eksperymenty obrazowe i czasowe używają TensorFlow/Keras, a eksperyment tabelaryczny korzysta ze scikit-learn. Pobranie danych i zależności może wymagać internetu. Zapisane wyniki pochodzą z opisanych uruchomień. Są to eksperymenty eksploracyjne; wyniki nie gwarantują uogólnienia i nie są przeznaczone do decyzji finansowych ani dochodowych. Do RAG użyj Colab z GPU i dostępem do internetu potrzebnym do pobrania wag modeli.
