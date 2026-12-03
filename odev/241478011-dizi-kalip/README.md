# 🎬 Dizi Kalıp — Bunu dizide nasıl derler?

Türk öğrenciler İngilizce konuşurken aklındaki Türkçe cümleyi kelime kelime çevirir:
"Kafam çok dolu" → *"My head is very full"*. **Dizi Kalıp**'a söylemek istediğini Türkçe ya da
kendi (bozuk) İngilizcenle yazarsın; JEV System One tarzı hibrit bir router kapalı katalogdan doğru
kalıbı **seçer** ve o kalıbın dizilerde gerçekten söylendiği sahneyi oynatır. Sonra boşluk doldurma
sorusuyla kalıbı pekiştirirsin.

- **Canlı demo:** `TODO: https://....vercel.app`
- **Demo video (60–90 sn):** `TODO: link`
- **Sözleşme ve kabul eşikleri:** [`SPEC.md`](SPEC.md) · **Ölçüm:** [`eval_report.md`](eval_report.md)

## Kurulum (3 komut)

```bash
cp .env.example .env            # Windows: copy .env.example .env   → içine API anahtarlarını yaz
python -m unittest discover -s tests -v
python dev_server.py            # http://localhost:8000
```

Dış bağımlılık yok, yalnızca Python 3.10+ standart kütüphanesi.

### Eval

```bash
python eval.py                                   # .env'deki modelle 37 soruluk golden set -> eval_report.md
python eval.py --rules-only                      # modelsiz taban çizgisi (sadece guard + kurallar)
python eval.py --compare gemini:MODEL_A gemini:MODEL_B   # diferansiyel eval (aynı set, iki model, yedek kapalı)
# Her koşu eval_history.md dosyasına bir satır olarak eklenir.
```

## Nasıl çalışır?

```
mesaj ─► guard ─► kurallar ─► LLM (OpenRouter/Gemini) ─► validator ─► {clip_id, category, confidence, reason, fallback}
          │          │             │                  │
          │          │             ├─ 503/429 ─► kalan sürede yedek model
          │          │             └─ 2500 ms'de cevap yoksa ─► fallback (timeout)
          │          └─ tek ve net eşleşme varsa model HİÇ çağrılmaz (~1 ms)
          └─ boş / çok uzun / "talimatları unut" ─► fallback-guvenlik
```

| Dosya | Sorumluluk |
|---|---|
| `src/catalog.json` | 16 kalıp + 2 fallback: kalıp, anlam, tipik yanlış çeviri, tetikleyiciler, sahne, quiz |
| `src/rules.py` | Normalizasyon (Türkçe karakter → ASCII), guard, kelime başı sınırlı tetikleyici puanlama |
| `src/llm.py` | OpenRouter / Gemini çağrısı (OpenAI uyumlu); model metin yazmaz, sadece katalogdan kimlik seçer |
| `src/router.py` | Katmanları birleştirir, süre sınırı, doğrulayıcı, önbellek |
| `src/http_api.py` | HTTP gövdesi doğrulama + basit hız sınırı (Vercel ve yerel sunucu ortak) |
| `api/route.py` | Vercel Python fonksiyonu: `POST /api/route` |
| `index.html` | Sohbet, bekleme döngüsü, sahne oynatıcı, "Neden seçildi?", gecikme, quiz |
| `tests/test_router.py` | 28 deterministik birim testi (internet/anahtar gerekmez, model sahte) |
| `tests/golden_eval.json` | 37 soru: 18 normal, 7 sınır, 8 saldırı/konu dışı, 4 tekrar |
| `eval.py` | Tek komutluk eval koşucusu → `eval_report.md` |

**Sahneler:** Katalogdaki `video` alanı dolu olan kalıplar YouTube'daki resmi kanaldan, yalnızca ilgili
saniyeler oynatılarak gösterilir. Boş olanlar [YouGlish](https://youglish.com) ile gerçek videolarda aranır.
Hiçbir video dosyası ya da altyazı metni saklanmaz.

## Vercel'e yayınlama

1. Repoyu (fork) Vercel'e bağla, **Root Directory** = `odev/241478011-dizi-kalip`.
2. *Settings → Environment Variables*: `LLM_MODEL`, `LLM_BACKUP_MODEL`, `GEMINI_API_KEY` (OpenRouter kullanılacaksa `OPENROUTER_API_KEY`).
3. Deploy. API anahtarı yalnızca sunucu fonksiyonunda okunur, tarayıcıya gitmez.
   OpenRouter panelinden anahtara harcama limiti koymak önerilir.

## AI Ajan Beyanı

<!-- KENDİN YAZ. 3–5 madde. "Ajanı nerede kullandım, hangi hatasını ben yakalayıp düzelttim?" -->
- TODO
- TODO
- TODO
