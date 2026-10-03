# 🎯 Job Analyze AI

**Job Analyze AI**, yapay zekâ destekli bir kariyer ve iş ilanı analiz aracıdır. Kullanıcının mevcut özgeçmişi (`cv.txt`) ile hedeflenen iş ilanı metnini karşılaştırır; adayın güçlü yönlerini, eksik kaldığı gereksinimleri çıkarır, 100 üzerinden bir uyumluluk skoru hesaplar ve tüm sonuçları yerel SQLite veritabanında arşivler.

---

## 🚀 Özellikler

- **LLM Tabanlı Uyum Analizi:** Google Gemini (`gemini-2.5-flash`) kullanarak iş ilanı ve CV arasındaki uyumu semantik olarak inceler.
- **Yapılandırılmış Çıktı:** LangChain ve Pydantic (`JsonOutputParser`) ile modelden şirket adı, pozisyon, 3 artı yön, 3 eksi yön ve net uyum puanı elde eder.
- **Geçmiş Takibi (SQLite):** Yapılan her analizi şirket, pozisyon, artı/eksi maddeler ve puan bilgisiyle `gecmis.db` üzerinde saklar.
- **Kullanıcı Dostu Arayüz:** Streamlit ile tek ekrandan hızlı ve pratik analiz imkânı sunar.

---

## 🛠️ Teknolojiler

- **Arayüz:** [Streamlit](https://streamlit.io/)
- **Model & LLM:** Google Gemini (`gemini-2.5-flash` via `langchain-google-genai`)
- **Orkestrasyon & Doğrulama:** LangChain Core, Pydantic
- **Veritabanı:** SQLite3
- **Ortam Yönetimi:** `python-dotenv`

---

## 📂 Proje Yapısı

```text
jobanalyze/
├── cv.txt            # Karşılaştırma için kullanılacak özgeçmiş metni
├── gecmis.db         # Yapılan analizlerin kaydedildiği SQLite veritabanı
├── app.py            # Streamlit web arayüzü
├── main.py           # Analiz zinciri (LangChain, LLM & SQLite kayıt mantığı)
├── requirements.txt  # Proje bağımlılıkları
├── .env              # Gemini API anahtarı
└── README.md
