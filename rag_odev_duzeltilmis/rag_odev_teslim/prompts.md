# Prompt ve Sistem Talimatı Kayıtları

Notebook içindeki `SYSTEM_PROMPT` değişkeni kullanılan sistem talimatıdır. Notebook çalıştırıldığında `prompts.md` dosyası model adları, sistem talimatı, kullanıcı soru şablonu ve hata/çözüm notlarıyla otomatik olarak güncellenir.

## Kullanılan bileşenler
- LLM: Gemini (notebook içindeki `LLM_MODEL`)
- Embedding: Gemini Embedding (notebook içindeki `EMBED_MODEL`)
- Vektör veritabanı: FAISS
- Arayüz: Gradio

## Güvenlik
Gemini API anahtarı yalnızca Colab `getpass` alanına girilir; notebook'a veya GitHub'a yazılmaz.
