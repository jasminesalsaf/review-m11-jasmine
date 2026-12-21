# Review Paper dan GitHub: Analisis Sentimen Teks Ulasan Film Menggunakan Machine Learning

**Nama:** Jasmine Salsabila Firdaus  
**NPM:** 1052600026  
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## 1. Permasalahan

Setiap hari, ribuan pengguna meninggalkan ulasan teks di platform digital seperti situs film, e-commerce, atau media sosial. Membaca dan mengklasifikasikan ulasan tersebut secara manual satu per satu untuk mengetahui apakah sentimen pengguna positif atau negatif memakan waktu yang sangat lama dan tidak efisien. Dengan memanfaatkan *Machine Learning* untuk analisis sentimen teks, opini publik dapat dikategorikan secara otomatis dan cepat sehingga membantu pengambilan keputusan bisnis maupun peningkatan kualitas layanan.

**Jenis data:** teks

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Learning Word Vectors for Sentiment Analysis |
| **Penulis & tahun** | Andrew L. Maas, Raymond E. Daly, Peter T. Pham, Dan Huang, Andrew Y. Ng, Christopher Potts (2011) |
| **Jurnal / konferensi** | Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics (ACL 2011) |
| **DOI / link paper** | https://aclanthology.org/P11-1015/ |
| **Repositori GitHub** | https://github.com/scikit-learn/scikit-learn |

## 3. Metode

Paper ini memperkenalkan pendekatan berbasis **Machine Learning** dan representasi vektor kata (*word vectors* / *bag-of-words* & *TF-IDF*) untuk menangkap makna semantik sekaligus polaritas sentimen pada teks ulasan. Dalam implementasi praktisnya di repositori acuan, teks diubah menjadi fitur numerik menggunakan **TF-IDF (Term Frequency–Inverse Document Frequency)**, lalu diklasifikasikan menggunakan algoritma linear seperti **Logistic Regression** atau **Linear SVM**. Pendekatan ini dipilih karena efisien secara komputasi, mudah diinterpretasi, dan sangat efektif untuk data teks berdimensi tinggi.

## 4. Alur Proses

1. **Data:** Menggunakan dataset ulasan film **IMDB Large Movie Review Dataset** yang terdiri dari 50.000 ulasan (25.000 data latih dan 25.000 data uji) dengan label seimbang (positif dan negatif).
2. **Pra-pemrosesan:** Pembersihan teks (menghapus tag HTML, tanda baca tidak relevan, mengubah huruf ke *lowercase*), tokenisasi, penanganan *stopword* (dengan hati-hati agar kata negasi seperti *"not"* atau *"tidak"* tidak hilang), serta ekstraksi fitur menggunakan **TF-IDF Vectorizer**.
3. **Pemodelan:** Melatih model klasifikasi *Machine Learning* (seperti **Logistic Regression** atau **LinearSVC**) menggunakan fitur vektor teks dari data latih.
4. **Evaluasi:** Menguji model pada data uji terpisah menggunakan metrik **Accuracy**, **Precision**, **Recall**, **F1-Score**, serta *confusion matrix*. Pendekatan ini umumnya mencapai akurasi sekitar **88%–90%** pada dataset IMDB.

## 5. Kelebihan

- Sangat cepat dilatih dan ringan dijalankan bahkan hanya dengan CPU biasa (seperti di Google Colab tanpa GPU).
- Hasil model mudah diinterpretasi (kita bisa melihat kata-kata apa saja yang paling memengaruhi sentimen positif atau negatif).
- Dataset IMDB yang diperkenalkan dalam paper ini bersifat terbuka, besar, dan seimbang, sehingga sangat baik untuk standar pengujian (*benchmark*) penelitian NLP.

## 6. Keterbatasan

- Representasi klasik seperti *Bag-of-Words* atau *TF-IDF* standar kurang mampu memahami konteks kalimat yang kompleks, sarkasme, atau urutan kata jangka panjang.
- Model sangat bergantung pada domain bahasa dan data latih; jika diuji pada teks ulasan bahasa gaul (*slang*), singkatan, atau domain lain, performa akurasi bisa menurun drastis.
- Perlu penanganan khusus pada kata negasi (misalnya *"not good"* atau *"tidak bagus"*), jika tidak maka makna kalimat bisa terbalik.

## 7. Insight

Kualitas pra-pemrosesan teks dan pemilihan fitur (seperti menjaga kata negasi dan menggunakan kombinasi kata/*n-gram*) sering kali memberikan dampak besar pada peningkatan akurasi, bahkan sebelum kita beralih ke model *Deep Learning* yang lebih berat. Untuk implementasi di dunia nyata pada teks bahasa Indonesia, penggunaan *stemming*/normalisasi kata tidak baku dan pemilihan *stopword* yang tepat sangat krusial agar model tetap akurat.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** Eksperimen klasifikasi sentimen teks menggunakan TF-IDF dan Logistic Regression di Google Colab.

<img width="1600" height="900" alt="WhatsApp Image 2026-12-21 at 21 19 48" src="https://github.com/user-attachments/assets/38991c74-5d7e-4044-ad7c-057ab5e436d4" />
<img width="1600" height="899" alt="WhatsApp Image 2026-12-21 at 21 19 39" src="https://github.com/user-attachments/assets/f8bb86f9-20fc-4490-b407-472eae79e442" />
<img width="1600" height="900" alt="WhatsApp Image 2026-12-21 at 21 19 26" src="https://github.com/user-attachments/assets/f795c7c4-145d-4adc-8bb3-812c622935e3" />


## 9. Sumber

1. Maas, A. L., Daly, R. E., Pham, P. T., Huang, D., Ng, A. Y., & Potts, C. (2011). Learning Word Vectors for Sentiment Analysis. *Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics: Human Language Technologies*, 142–150. https://aclanthology.org/P11-1015/
2. Repositori GitHub scikit-learn: https://github.com/scikit-learn/scikit-learn
