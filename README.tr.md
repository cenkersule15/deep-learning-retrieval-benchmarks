# Deep Learning & Retrieval Benchmarks

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [Polski](README.pl.md)

Görüntü, zaman serisi, tablo verisi ve belge üzerinden soru-cevap üzerine dört deney.

## Deneyler

- [CNN](notebooks/01_fashion_mnist_cnn.ipynb) — Fashion-MNIST: Mini-VGG testte **%91,35 doğruluk** aldı. Mimari ve optimizasyon karşılaştırmaları, karışıklık matrisi ve Grad-CAM içerir.
- [LSTM](notebooks/02_time_series_lstm.ipynb) — AAPL zaman serisi: Kronolojik ayrımla LSTM autoencoder ve tekrarlayan ağlarla tahmin. Bu çalıştırmada modeller ana karşılaştırmalarda basit referans yöntemleri geçemedi.
- [MLP](notebooks/03_adult_income_mlp.ipynb) — Adult Census Income: MLP doğrulama verisinde seçildi. Ayrı test setinde **F1: 0,6971; ROC-AUC: 0,9107; ortalama kesinlik: 0,7798**.
- [RAG](notebooks/04_retrieval_augmented_generation.ipynb) — RAG: Kurgusal belgelerde MiniLM, FAISS ve FLAN-T5. Cevaplanabilir yedi soruda ortalama referans token kapsamı **bağlamsız 0,119; erişilen bağlamla ham model çıktısında 0,929; kaynak alıntısı yapan son katmanda 1,000** (k=3). Son sistem, kaynakta yanıtı olmayan tek soruda cevap vermekten kaçındı. Bu küçük deneyde ölçülen kapsam, cevap doğruluğu değildir.

## Çalıştırma

Notebook’ları Colab veya Jupyter’da ayrı ayrı açıp yukarıdan aşağıya çalıştır. Görüntü ve zaman serisi deneyleri TensorFlow/Keras, tablo deneyi scikit-learn kullanır. Veri ve bağımlılıklar için internet gerekebilir. Kayıtlı çıktılar raporlanan çalıştırmaları gösterir. Bunlar keşif amaçlı deneylerdir; sonuçlar genelleme garantisi vermez ve finans veya gelir kararlarında kullanılmamalıdır. RAG için GPU’lu Colab ve model ağırlıklarını indirmek için internet kullan.
