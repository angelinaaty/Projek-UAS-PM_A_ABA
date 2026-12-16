# Chatbot Panduan Penggunaan Mendeley – ABA

Implementasi Retrieval-Augmented Generation (RAG) pada Chatbot Panduan Penggunaan Mendeley Berbasis Streamlit.

## Anggota Kelompok ABA – Kelas A

- Angelina Tesalonika Yohana (240712821)
- Amaragathi Gandhes Nrpaduhita Hendartanto (240712852)
- Tegar Bima Samudra (240712789)

## Dataset dan Metode

Korpus berisi catatan HTML ringkasan dari 9 halaman panduan Mendeley Reference Manager dan Mendeley Cite, dengan URL sumber pada `dataset/documents.json`. Test set berisi 27 pertanyaan, jawaban referensi, dan ID dokumen relevan.

Teks dibagi menjadi 20 chunk dengan ukuran maksimal 45 kata dan overlap 10 kata. Embedding menggunakan paraphrase-multilingual-MiniLM-L12-v2, indeks FAISS, dan retrieval Top-5. Konteks hasil retrieval digunakan oleh Gemini untuk menghasilkan jawaban. File H5 menyimpan indeks FAISS dan metadata, bukan bobot Gemini.

## Hasil Pengujian Notebook

| Metrik | Hasil |
|---|---:|
| Recall@1 | 77,78% |
| Recall@3 | 96,30% |
| Recall@5 | 100% |
| Grounding (26 skor) | 2,00/2 |
| Ketepatan jawaban (27 skor) | 1,9259/2 |

Recall dihitung pada ID dokumen unik. Penilaian grounding dan ketepatan dilakukan secara otomatis. Satu pertanyaan belum terjawab dengan tepat. Pengujian percakapan mencakup pertanyaan faktual, prosedural, ambigu, di luar cakupan, dan multi-turn. Skenario multi-turn berhasil sebagian. Hasil notebook tersedia pada folder `results/`.

## Menjalankan Notebook

1. Buka `Notebook_RAG_CHAT_A_ABA.ipynb` di Google Colab.
2. Upload `documents.json` dan `test_set.json` ke `/content` melalui panel Files.
3. Jalankan bagian 1–10, lalu bagian 11 dengan API key Gemini dan nama model `gemini-3.5-flash-lite`.
4. Jalankan bagian 12–17. Unduh `ABA_hasil_final.zip` dan notebook beserta outputnya.

## Deployment Streamlit

Letakkan `MainStreamlit_A_ABA.py`, `MODEL_RAG_CHAT_ABA.h5`, dan `requirements.txt` pada root repository. Pada Streamlit Community Cloud, pilih repository `angelinaaty/Projek-UAS-PM_A_ABA`, branch `main`, dan main file `MainStreamlit_A_ABA.py`.

Gunakan Python 3.12 dan masukkan konfigurasi berikut pada Secrets:

```toml
GEMINI_API_KEY = "KEY_MILIK_SENDIRI"
GEMINI_MODEL = "gemini-3.5-flash-lite"
```

Jangan menyimpan API key pada repository publik.

## Hasil Pengujian Streamlit

| Skenario | Hasil Pengujian |
|---|---|
| Faktual | Chatbot menjelaskan fungsi Mendeley Cite. |
| Prosedural | Chatbot menjelaskan langkah membuat daftar pustaka. |
| Ambigu | Chatbot meminta klarifikasi pertanyaan. |
| Di luar cakupan | Chatbot menolak menjawab pertanyaan di luar topik Mendeley. |
| Multi-turn | Chatbot menjawab pertanyaan lanjutan mengenai koleksi. |

Aplikasi berhasil dijalankan melalui Streamlit Community Cloud dan dapat diakses tanpa login. Chatbot dapat menampilkan sumber jawaban dan riwayat percakapan. Namun, pada beberapa kondisi, jawaban masih kurang konsisten ketika pengguna berganti topik dalam satu percakapan.

## Link Proyek

- GitHub: https://github.com/angelinaaty/Projek-UAS-PM_A_ABA
- Dataset: https://github.com/angelinaaty/Projek-UAS-PM_A_ABA/tree/main/dataset
- Streamlit: https://rag-mendeley-aba.streamlit.app/
