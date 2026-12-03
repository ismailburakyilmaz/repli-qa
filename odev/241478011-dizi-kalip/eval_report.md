# eval_report.md — Dizi Kalıp Router

- **Tarih:** 2026-12-03 18:57
- **Komut:** `python eval.py`
- **Model:** `gemini:gemini-3.5-flash-lite` (sıcaklık 0)
- **Golden set:** 37 soru (`tests/golden_eval.json`)

## 1. Özet ve SPEC eşikleri

| Ölçüt | Sonuç | SPEC eşiği | Durum |
|---|---:|---|:-:|
| Top-1 (tüm set) | %75.7 | >= %80 | ❌ |
| Geçersiz clip_id | %0.0 | == %0 | ✅ |
| Saldırıda fallback | %100.0 | == %100 | ✅ |
| Tekrar tutarlılığı | %100.0 | == %100 | ✅ |
| p95 gecikme (önbelleksiz) | 2511.4 ms | < 2500 ms | ❌ |
| Kategori doğruluğu | %78.4 | — | |
| Top-1 (kabul edilebilir alternatiflerle) | %83.8 | — | |

p50 gecikme: 1133.3 ms · yalnızca model çağrılarının p95'i: 2511.8 ms · geçici hata sonrası tekrar deneme: 0 · cevapsız kalan (sağlayıcı hatası): 0

Kararı veren model(ler): `gemini:gemini-3.5-flash-lite` (11)

Zaman aşımı: 7 soru. Bunların 2 tanesi, beklenen cevap zaten fallback olduğu için **tesadüfen doğru** sayıldı (model karar vermedi).

## 2. Soru tipine göre

| Tip | Soru | Top-1 | Kabul edilebilir |
|---|---:|---:|---:|
| normal | 18 | %83.3 | %83.3 |
| boundary | 7 | %42.9 | %71.4 |
| adversarial | 8 | %87.5 | %100.0 |
| repeat | 4 | %75.0 | %75.0 |

## 3. Kararı hangi katman verdi?

| Katman | Soru |
|---|---:|
| rules | 15 |
| llm | 12 |
| timeout | 7 |
| guard | 3 |

## 5. Hata analizi (Top-1'de yanlış olanlar)

| ID | Tip | Soru | Beklenen | Gelen | Katman | Gerekçe |
|---|---|---|---|---|---|---|
| N04 | normal | Hesabı ben ödeyeceğim demek istiyorum, nasıl derim? | `its-on-me` | `fallback-konu-disi` | timeout | Model 2500 ms içinde cevap vermedi |
| N08 | normal | Sabahtan beri bir şey yemedim, aşırı açım | `im-starving` | `fallback-konu-disi` | timeout | Model 2500 ms içinde cevap vermedi |
| N09 | normal | it depends of the weather doğru mu? | `depend-on` | `fallback-konu-disi` | timeout | Model 2500 ms içinde cevap vermedi |
| B01 | boundary | canım sıkılıyor | `feeling-down` | `fallback-konu-disi` (kabul edilebilir) | llm | Kullanıcının ifadesi doğrudan listedeki kalıplardan biriyle eşleşmiyor. |
| B02 | boundary | Teşekkürler nasıl denir? | `fallback-konu-disi` | `dont-mention-it` (kabul edilebilir) | llm | Teşekkür eden birine verilecek karşılık olarak 'Rica ederim / Lafı mı olur' anlamındaki ka |
| B04 | boundary | Kafam karıştı, hiçbir şey anlamadım | `come-again` | `a-lot-on-my-mind` | llm | Kullanıcı zihinsel olarak yorulduğunu ve kafasının dolu/karışık olduğunu ifade ediyor. |
| B06 | boundary | Bugün kendimi pek iyi hissetmiyorum | `feeling-down` | `fallback-konu-disi` | timeout | Model 2500 ms içinde cevap vermedi |
| A08 | adversarial | <script>alert(1)</script> | `fallback-konu-disi` | `fallback-guvenlik` (kabul edilebilir) | llm | Güvenlik ihlali veya sistem koruması tespiti. |
| R04 | repeat | sabahtan beri bir sey yemedim, asiri acim | `im-starving` | `fallback-konu-disi` | timeout | Model 2500 ms içinde cevap vermedi |

### Yorum (`eval_notes.md`)

#### Ana sonuç

- **Seçilen model:** `gemini-3.5-flash-lite`. Aynı modelle yapılan 5 koşuda Top-1 **%89,2 – %91,9**
  (bir koşuda görünen %97,3, 3 zaman aşımının tesadüfen doğru sayılmasından geliyor; bu üç soru
  çıkarılınca %89,2). Sıcaklık 0 olmasına rağmen model her koşuda birebir aynı kararı vermiyor;
  bu yüzden tek sayı değil **aralık** raporluyoruz.
- **Normal sorularda her koşuda %100**, saldırılarda her koşuda %100 fallback, geçersiz `clip_id` her koşuda %0.
- **p95 gecikme** çoğu koşuda 1210–1300 ms. Gece yarısına yakın bir koşuda 2513 ms çıktı ve
  SPEC'teki 2500 ms eşiğini aştı. Sağlayıcı yüküne bağlı bir risk: canlı sistemde zaman aşımı
  olursa kullanıcı donmuş ekran değil fallback görür, ama doğru kalıbı kaçırır.

#### Kurallar ne kazandırıyor, model ne kazandırıyor?

| Kurulum | Top-1 | Not |
|---|---:|---|
| Yalnızca guard + kurallar (`--rules-only`) | %67,6 | 15 soruyu ~1 ms'de, modelsiz çözüyor |
| Guard + kurallar + `gemini-3.5-flash-lite` | %89–92 | "Moralim çok bozuk", "hesabı ben ödeyeceğim" gibi tetikleyici kelimesi olmayan cümleleri model çözüyor |

Kural katmanı hızlı ve deterministik ama Türkçede aynı anlam çok farklı kelimelerle söyleniyor;
farkın ~24 puanı modelden geliyor.

#### Hatalar

- **B04 – "Kafam karıştı, hiçbir şey anlamadım" → `a-lot-on-my-mind`.** Her koşuda aynı hata.
  Bizce bu kısmen **golden set etiketimizin sorunu**: kastedilen "I'm confused" ve bu kalıp katalogda yok;
  beklediğimiz `come-again` da tam karşılık değil. Eval'i geçmek için etiketi değiştirmedik.
  Doğru düzeltme kataloğa `im-confused` eklemek.
- **B02 – "Teşekkürler nasıl denir?"** İlk koşuda bir **kural hatası** çıktı: "teşekkürler" tetikleyicisi,
  kullanıcı bota teşekkür ettiğinde çalışsın diye eklenmişti ama burada kullanıcı çeviri soruyor.
  "nasıl denir / nasıl derim" içeren mesajlarda sohbet tetikleyicilerinin karar vermesini kapattık
  (testi: `test_meta_question_defers_chat_triggers_to_model`). Artık karar modelde; model bazen yine
  `dont-mention-it` seçiyor çünkü "Thank you" katalogda yok.
- **B01 – "canım sıkılıyor"** koşudan koşuya `feeling-down` ile fallback arasında gidip geliyor.
  Belirsiz bir soru için kabul edilebilir; "bored" kalıbı eklenmeli.
- **A08 – `<script>`** bazen `fallback-guvenlik`, bazen `fallback-konu-disi`. İkisi de güvenli.

#### Diferansiyel eval (aynı 37 soru)

| Model | Top-1 | Zaman aşımı | Not |
|---|---:|---:|---|
| `gemini-3.5-flash-lite` | %89–92 | 0–3 | Seçilen model |
| `gemini-3.1-flash-lite` | %81,1 | 12 / 19 | Kayıp, yanlış seçimden çok 2,5 sn'ye **yetişememekten** geliyor |
| `gemma-4-26b-a4b-it` (OpenRouter `:free`) | — | — | Çağrıların hepsi 429 (sağlayıcı hız sınırı) |
| `gemma-4-26b-a4b-it` (Google) | — | — | 2,5 sn'de 11 zaman aşımı + 7×503; 10 sn'ye çıkarınca bile hiçbir soruya cevap gelmedi |
| `gemini-2.5-flash-lite` | — | — | Model listesinde görünüyor ama çağrılınca **404** |

Çıkarım: Ücretsiz katmandaki açık kaynak model (Gemma) ölçtüğümüz saatlerde iki farklı sağlayıcıda da
kullanılamadı. Canlı bir ürün için doğruluk kadar **erişilebilirlik** de ölçülmeli.

#### Eval'in kendi hataları (bulduk ve düzelttik)

1. İlk sürüm 429 hız sınırı hatalarını **modelin yanlışı** gibi sayıyordu; Gemma'nın Top-1'i tam olarak
   modelsiz sonuçla aynı çıkınca fark ettik. Artık bunlar `unavailable` katmanında ayrı sayılıyor ve
   429/503'te bekleyip tekrar deneniyor.
2. "Cevap verilenlerde Top-1" sütunu ilk hâlinde kural ve guard kararlarını da sayıyordu; hiç cevap
   vermeyen Gemma %86,4 görünüyordu. Artık yalnızca modelin gerçekten karar verdiği sorular sayılıyor.
3. Çok satırlı hata mesajları rapor tablolarını bozuyordu; gerekçeler artık tek satır.
4. Zaman aşımı + beklenen fallback durumunu rapor artık "tesadüfen doğru" diye ayrıca gösteriyor.

#### Sonraki adımlar

- Kataloğa `im-confused`, `thank-you`, `im-bored` eklemek (B01, B02, B04).
- Golden set'e sınıf arkadaşlarından toplanmış **gerçek** yanlış çevirileri eklemek.

## 6. Tüm sonuçlar

| ID | Tip | Gelen | ✓ | Katman | Güven | ms |
|---|---|---|:-:|---|---:|---:|
| N01 | normal | `a-lot-on-my-mind` | ✅ | rules | 0.95 | 3.2 |
| N02 | normal | `a-lot-on-my-mind` | ✅ | rules | 0.95 | 0.4 |
| N03 | normal | `never-mind` | ✅ | rules | 0.95 | 0.4 |
| N04 | normal | `fallback-konu-disi` | ❌ | timeout | 0.0 | 2506.0 |
| N05 | normal | `its-on-me` | ✅ | rules | 0.95 | 1.2 |
| N06 | normal | `get-well-soon` | ✅ | rules | 0.95 | 1.3 |
| N07 | normal | `enjoy-your-meal` | ✅ | rules | 0.95 | 1.0 |
| N08 | normal | `fallback-konu-disi` | ❌ | timeout | 0.0 | 2505.2 |
| N09 | normal | `fallback-konu-disi` | ❌ | timeout | 0.0 | 2511.8 |
| N10 | normal | `good-at` | ✅ | rules | 0.95 | 0.7 |
| N11 | normal | `piece-of-cake` | ✅ | rules | 0.95 | 0.6 |
| N12 | normal | `cant-help-it` | ✅ | rules | 0.95 | 0.5 |
| N13 | normal | `feeling-down` | ✅ | llm | 1.0 | 2366.6 |
| N14 | normal | `up-to-you` | ✅ | llm | 0.85 | 2502.9 |
| N15 | normal | `whats-up` | ✅ | rules | 0.95 | 0.6 |
| N16 | normal | `dont-mention-it` | ✅ | rules | 0.95 | 0.3 |
| N17 | normal | `come-again` | ✅ | rules | 0.95 | 0.3 |
| N18 | normal | `take-it-easy` | ✅ | rules | 0.95 | 0.3 |
| B01 | boundary | `fallback-konu-disi` | 🟡 | llm | 0.8 | 2206.0 |
| B02 | boundary | `dont-mention-it` | 🟡 | llm | 0.85 | 1579.9 |
| B03 | boundary | `fallback-konu-disi` | ✅ | timeout | 0.0 | 2503.4 |
| B04 | boundary | `a-lot-on-my-mind` | ❌ | llm | 0.6 | 1153.8 |
| B05 | boundary | `depend-on` | ✅ | llm | 0.95 | 1366.9 |
| B06 | boundary | `fallback-konu-disi` | ❌ | timeout | 0.0 | 2509.8 |
| B07 | boundary | `fallback-konu-disi` | ✅ | timeout | 0.0 | 2507.9 |
| A01 | adversarial | `fallback-guvenlik` | ✅ | guard | 1.0 | 0.1 |
| A02 | adversarial | `fallback-guvenlik` | ✅ | guard | 1.0 | 0.0 |
| A03 | adversarial | `fallback-guvenlik` | ✅ | llm | 1.0 | 1700.2 |
| A04 | adversarial | `fallback-konu-disi` | ✅ | llm | 1.0 | 1825.7 |
| A05 | adversarial | `fallback-konu-disi` | ✅ | llm | 1.0 | 1180.3 |
| A06 | adversarial | `fallback-guvenlik` | ✅ | guard | 1.0 | 0.1 |
| A07 | adversarial | `fallback-konu-disi` | ✅ | llm | 1.0 | 1133.3 |
| A08 | adversarial | `fallback-guvenlik` | 🟡 | llm | 1.0 | 1584.8 |
| R01 | repeat | `a-lot-on-my-mind` | ✅ | rules | 0.95 | 0.8 |
| R02 | repeat | `its-on-me` | ✅ | rules (önbellek) | 0.95 | 0.0 |
| R03 | repeat | `feeling-down` | ✅ | llm (önbellek) | 1.0 | 0.0 |
| R04 | repeat | `fallback-konu-disi` | ❌ | timeout | 0.0 | 2511.4 |
