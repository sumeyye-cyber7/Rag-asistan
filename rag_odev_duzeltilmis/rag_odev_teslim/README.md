# Belge Tabanlı Soru-Cevap Asistanı (RAG)

## Proje
Üniversite Teknoloji Kulübü Yönetim ve Etkinlik Rehberi belgelerinden yanıt üreten RAG asistanı. Google Colab, Gemini API, FAISS ve Gradio kullanır.

## Dosya yapısı
- `asistan.ipynb`: Colab notebook
- `belgeler/01_kulup_yonetim_yonergesi.txt`: Kulübün amaçları, üyelik ve yönetim esasları
- `belgeler/02_etkinlik_planlama_rehberi.txt`: Etkinlik planlama ve uygulama süreçleri
- `test_sorulari.md`: 10 test sorusu ve çalıştırma sonrası gerçek sonuçlar
- `prompts.md`: Sistem talimatı ve prompt kayıtları
- `screenshots/`: En az üç ekran görüntüsü eklenmelidir

## Belge kaynakları ve lisansı
İki belge de bu ödev için yapay zekâ desteğiyle hazırlanmış kurgusal metinlerdir; gerçek bir üniversitenin yönetmeliği değildir. Kişisel veri içermez. Belgeler [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) lisansıyla paylaşılmaktadır.

## Bağlantılar
- Colab (Görüntüleyici): BURAYA_COLAB_LINKI

## Kurulum ve çalıştırma
1. `asistan.ipynb` dosyasını Google Colab ile açın.
2. `belgeler/` klasöründeki iki TXT dosyasını Colab hücresinin istediği zaman yükleyin.
3. Çalışma zamanı > Tümünü çalıştır seçeneğini kullanın.
4. Gemini API anahtarını yalnızca notebook'un `getpass` giriş alanına yazın.
5. 10 testin, 300/1000 `chunk_size` karşılaştırmasının ve Gradio arayüzünün tamamlandığını kontrol edin.

## Yapay zekâ kullanım beyanı
Bu projede belgelerin hazırlanması, RAG kodunun yazılıp düzeltilmesi, test sorularının yapılandırılması ve dokümantasyon için yapay zekâ araçlarından yararlanılmıştır. Defteri çalıştırmak ve sonuçları belgelerle karşılaştırıp doğrulamak proje sahibinin sorumluluğundadır.

## Ekran görüntüleri
`screenshots/` klasöründedir: Gradio arayüzü, belgede olan soru ve belgede olmayan soru.
