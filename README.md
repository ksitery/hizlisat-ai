# 🏷️ HızlıSat AI — Yapay Zeka Destekli İkinci El İlan & Fiyat Asistanı

**HızlıSat AI**; Dolap, Gardrops, Sahibinden ve Letgo gibi ikinci el satış platformları için ürün fotoğraflarından saniyeler içinde piyasa fiyatı, kargo paket boyutu ve satışa hazır ilan metni üreten ücretsiz bir yapay zeka asistanıdır.

🔗 **Canlı Uygulama:** [hizlisat-ai.streamlit.app](https://hizlisat-ai.streamlit.app/)

---

## ✨ Öne Çıkan Özellikler

* **Çoklu Fotoğraf Analizi (En Fazla 3 Görsel):** Ürünün ön yüzü, marka/beden etiketi ve varsa kusur detayını aynı anda analiz ederek isabetli fiyat ve durum tespiti yapar.
* **Fiyat ve Kargo Boyutu Tahmini:** 24–48 saatlik hızlı satış fiyatı, pazarlık paylı ideal piyasa fiyatı ve tahmini kargo paket boyutunu (*Küçük / Orta / Büyük Paket*) hesaplar.
* **Hibrit AI ve Kesintisiz Akış (Auto-Resume):** Düşük gecikme için birincil motor olarak **Groq Vision / Llama**, yedekte **Google Gemini** modellerini kullanır. Bağlantı kesilirse yanıtı baştan başlatmadan kaldığı kelimeden otomatik tamamlar.
* **Tek Tıkla Kopyalama Kutuları:** Üretilen ilan başlığı, açıklama ve etiketleri Markdown işaretlerinden arındırılmış şekilde tek dokunuşla kopyalanabilir kutular halinde sunar.
* **Hızlı Revizyon ve Doğal Dil Düzenleme:** *"Fiyatı %15 Düşür"*, *"Pazarlık Ekle"*, *"Daha Kısa Yaz"* butonlarıyla veya özel komutlarla mevcut ilanı anında günceller.
* **7/24 Aktif Altyapı:** GitHub Actions ve Playwright tabanlı zamanlanmış görev (`keep_alive.yml`) ile ücretsiz bulut sunucusunun uyku moduna geçmesini önler.

---

## 📸 Ekran Görüntüleri

### Ana Ekran ve Çoklu Fotoğraf Yükleme
![HızlıSat AI Ana Ekran](assets/ana-ekran.png)

### Fiyat Analizi ve Tek Tıkla Kopyalama
![HızlıSat AI İlan Sonucu](assets/sonuc-ekrani.png)

---

## 🛠️ Kullanılan Teknolojiler

* **Arayüz & Tema:** Python, Streamlit (Özel aydınlık tema yapılandırması ve CSS)
* **Yapay Zeka Motorları:** Groq API (`llama-4-scout-17b`, `llama-3.3-70b-versatile`) & Google GenAI SDK (`gemini-3.5-flash-lite`, `gemini-3.8-flash`)
* **Görsel İşleme:** Pillow (Otomatik RGB dönüşümü ve `512x512` JPEG optimizasyonu)
* **Otomasyon & Geri Bildirim:** GitHub Actions + Playwright, Formspree API

---

## 🚀 Yerel Kurulum

1. **Depoyu klonlayın:**
   ```bash
   git clone [https://github.com/ksitery/hizlisat-ai.git](https://github.com/ksitery/hizlisat-ai.git)
   cd hizlisat-ai
   ```

2. **Gerekli paketleri yükleyin:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Ortam değişkenlerini tanımlayın:**
   Ana dizinde `.env` dosyası oluşturup API anahtarlarınızı ekleyin:
   ```env
   GROQ_API_KEY=gsk_...
   GEMINI_API_KEYS=AIza...
   FEEDBACK_URL=[https://formspree.io/f/](https://formspree.io/f/)...
   ```

4. **Uygulamayı başlatın:**
   ```bash
   streamlit run app.py
   ```