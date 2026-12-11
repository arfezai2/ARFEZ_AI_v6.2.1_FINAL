# ARFEZ AI v7.0 — Bağımsız Teknik Analiz, Kontrol ve Yeterlilik Denetimi

**Yöntem ve sınırlar.** Şartnameyi (KISIM I–VI, EK-A..EK-O) satır satır okudum. Aritmetik iddiaların bir kısmını elle yeniden hesapladım. Hiçbir yazılım çalıştırmadım. Yazılımın yokluğunu eksiklik saymadım. Yalnızca ajanların yürüttüğü analiz ve karar süreçlerini ve kuralların mantıksal/matematiksel tutarlılığını denetledim. Bu denetimi yapan ben de bir yapay zekâ ajanıyım. Bulgularım belgeye dayanır ve kendi başına "bağımsız kanıt" sayılmamalıdır (bkz. K3).

---

## 1. Genel teknik değerlendirme

ARFEZ AI, **risk ve süreç disiplini** açısından sıradan bir finansal AI tasarımından belirgin biçimde ileridedir. Finansal analiz derinliği, rejim/makro tanımları ve istatistiksel kabul kriterleri bakımından ise normatif metin (KISIM VI) **öz-yeterli değildir**.

Üç yapısal sorun öne çıkıyor:

1. KISIM VI "tek doğruluk kaynağı" ilan ediliyor. Ancak skorun yaklaşık **%43'ünün** hesaplanma yöntemi, piyasa rejimlerinin işlevsel tanımı ve finansal analiz kalite kontrolleri KISIM VI'da yok. Bunlar "tarihsel iz — yürürlükte değil" ilan edilen KISIM II–V'te kalmış durumda.
2. Anayasanın "hesap yalnızca deterministik kodda yapılır" ilkesi, projenin bugünkü fiili işletim modeliyle (hesapları ajanlar yapıyor) çelişiyor. Ajan hesaplarını denetleyecek bir protokol yok.
3. Birkaç sayısal kural matematiksel olarak uyumsuz (Sharpe/t-stat kabul kapısı, gap stres formülü, skor bantları).

## 2. Projenin güçlü yönleri

- **PIT disiplini:** `asof_date` / `available_at` ayrımı, PIT ihlalinde testin geçersiz sayılması ve split/temettü ayrımı (AK-02, AK-07) doğru bir olgunluk göstergesi.
- **Durum dürüstlüğü:** `SPECIFIED_NOT_IMPLEMENTED`, `RUNTIME_UNVERIFIED` ve `OWNER_DECISION_REQUIRED` etiketleri. Çalıştırılmamış testin PASS sayılmaması.
- **Ayrık çıktılar:** Yön olasılığı, getiri dağılımı ve veri kalitesi ayrı tutuluyor. Kalibrasyonsuz Confidence gösterilmiyor (`INSUFFICIENT_CALIBRATION_DATA`).
- **Güvenlik varsayılanları:** Kilitler, `null == LOCKED` ilkesi ve stop monotonluğu.
- **Çift cezalandırma yasağı:** Likidite riski stop'u açıyorsa risk bütçesi kısılmıyor (79B.3).
- **Güvenilmeyen içerik izolasyonu:** 76.12 prompt-injection koruması, şemasız veya kanıtsız ajan çıktısının reddi.
- **AL/SAT bağımsızlığı** ve kodlanmış WAIT nedenleri.
- **Elle yeniden hesapladığım ve tutan değerler:**
  - Faz-1 payda 0.28+0.24+0.10 = 0.62
  - `w_vol` = 0.22/0.84 → +0.7857 etkisi
  - `Q_signal` ağırlık toplamı 1.0, örnek skor 0.90625
  - `EF_i` = 0.80
  - MAD örneği |z| = 6.0704
  - TRIM_25 kümülatif %43
  - W-2026-11-B toplamı 1.00
  - 77 Adım 5'teki zorunlu faktör toplamı %95

## 3. Kritik eksiklikler

**K1 — Skorun ~%43'ü tanımsız (EKSİK, Kritik)**
- **Bölüm:** 77 Adım 5, 78.1, 78.2–78.4.
- **Mevcut durum:** Adım 5, S_macro, S_sector ve S_sent'in "Bölüm 78'de" hesaplandığını söylüyor. Bölüm 78 yalnızca S_tech, S_fund ve S_val'ı (ve forecast'i) tanımlıyor.
- **Tanımsız kalanlar:** Makro %13, Cross-Asset %8, Sektör %9, Haber %8, Analist %3, Options %2 = **%43**.
- **Risk:** Ajanlar bu bileşenleri serbest yorumla üretir. Sonuç tekrarlanamaz ve ajanlar arası tutarsız olur. Skor "denetlenebilir" görünür ama değildir.
- **Öneri:** Her bileşen için girdi listesi, dönüşüm formülü (ör. PIT filtreli z-skorunun `clip(z/2, −1, +1)` ile dönüşümü), eksik veri kuralı ve veri penceresi tanımlayın. Tanımlanamayanın ağırlığını sıfırlayıp diğerlerine dağıtın. Analist ve Options bunun için ilk adaylardır.
- **Etki:** Ekler, mevcut kuralı değiştirmez. Ağırlıklar değişirse W-2026-11-B yeniden sürümlenir.
- **Doğrulama:** Aynı ham veriyle iki ajan aynı S değerini üretmeli. Fark tolerans dışıysa tanım belirsizdir.

**K2 — Rejim sınıflandırıcısının işlevsel tanımı yok (EKSİK, Kritik)**
- **Bölüm:** 77 Adım 4, 76.11.1, EK-F `regimes:`.
- **Mevcut durum:** M, α, TRIM eşikleri, S_Regime ve Kill Switch override 6 rejime bağlı. Adım 4 tanımı Bölüm 61.16 ve 38.3'e (tarihsel iz) havale ediyor. EK-F yalnızca CRISIS (≥2 kriter, VIX 40) ve HIGH_VOL (VIX 25) için sayı veriyor. RISK_ON, NEUTRAL, TRANSITION ve RISK_OFF'un sayısal tanımı yok. Rejim değişiminde minimum bekleme veya teyit kuralı da yok.
- **Ek çelişki:** 38.3'ün 6. kriteri "portföy günlük kaybı VaR99'u aşması". 61.16 ise portföy riskinin piyasa rejimine girdi olmasını yasaklıyor.
- **Risk:** Aynı veride farklı ajanlar farklı rejim seçer. Rejim günden güne oynarsa stop çarpanı 2.5↔3.5 arasında zıplar.
- **Öneri:** KISIM VI'ya deterministik bir rejim tablosu ekleyin. Girdiler VIX seviyesi/yüzdeliği, SPX/200G konumu, genişlik, HY kredi spreadi ve 10Y hızı olabilir. Ekleyin: N günlük teyit, minimum 5 gün kalış, öncelik sırası ve portföy-kaybı kriterinin çıkarılması. Eşikleri `null` taslak olarak bırakıp sahibe onaylatın.
- **Doğrulama:** Son 15 yıl için sınıflandırmayı geriye doğru çalıştırın (PIT). Rejim değişim sıklığı ve ortalama kalış süresine bakın.

**K3 — Anayasa ilkesi ile fiili işletim modeli çelişiyor; ajan denetim protokolü yok (EKSİK, Kritik)**
- **Bölüm:** 74 İlke 4, 76.12, 87.2, EK-K; KISIM II 50.2 (tarihsel).
- **Mevcut durum:** İlke 4 "hesap yalnızca deterministik kodda" diyor. Gerçekte tüm hesaplar ajanlarda. "Ajanlar arası mutabakat doğrulama değildir" kuralı yalnızca tarihsel 50.2'de. v7.0 ise tek ajanın (Google/Gemini) hem sentezi hem karar hem de "bağımsız doğrulamayı" yürüttüğünü söylüyor.
- **Risk:** Hesaplar kanıtsız (zihinden aritmetik) yapılır. Aynı ajan hem üretir hem onaylar. Ajanlar birbirinin çıktısını görüp uyum gösterebilir. Hatalı bir varsayım çoğalarak "teyit edilmiş" görünür.
- **Öneri (yeni kural, mevcut ilkeyi değiştirmez, geçiş dönemi ekidir):** "Ajan İşletim Protokolü"
  1. Her sayısal çıktı kod çalıştırma izi (tool trace) veya açık formül adımlarıyla üretilir.
  2. Kritik hesaplar iki ajan tarafından kör ve bağımsız yapılır. Sonuçlar karşılaştırılır; fark, tolerans ve gerekçe kayda geçer.
  3. Üretici ile doğrulayıcı farklı ajan olur.
  4. Çözülmeyen ihtilaf nihai çıktıda görünür ve güveni düşürür.
  5. Her iddia `claim_id → kaynak → asof/available_at → erişim zamanı` satırıyla bağlanır.
  6. Bir kırmızı-takım ajanı yalnızca çürütmekle görevlendirilir.
- **Doğrulama:** Bilinen hatalı girdi (tohumlanmış yanlış EPS vb.) enjekte edin ve kaç ajanın yakaladığını ölçün.

**K4 — KISIM VI'da finansal analiz derinliği eksik; KISIM V'teki içerik yürürlükte değil (YETERSİZ, Kritik)**
- **Bölüm:** 78.3, 78.4 ve 68.1–68.6 (tarihsel).
- **Sorunlar:**
  - EV→Equity köprüsü: `EV − Total Debt + Cash`. Kira yükümlülükleri, azınlık payı, imtiyazlı hisse, emeklilik açığı, dönüştürülebilir borç ve seyreltilmiş hisse sayısı yok.
  - DCF yalnızca tek nokta. Bear/base/bull ve WACC/terminal duyarlılığı (68.4) yürürlükte değil. S_val tek bir MoS'u `clip(MoS/0.30)` ile doğrusal çeviriyor.
  - FCF kalite kontrolü (68.2) ve muhasebe kalite işaretleri (68.6: alacak/stok şişmesi, tahakkuk, SBC, restatement) yürürlükte değil.
  - Net Debt/EBITDA < 2 ve ROIC−WACC bütün sektörlere uygulanıyor. Bankalar, sigorta ve REIT'ler için anlamsız. Yalnızca EBITDA ≤ 0 istisnası var.
  - Negatif EPS istisnasındaki "Brüt marj ≥ %40 ve büyüme ≥ %20" eşikleri keyfi. Nakit erimesi ve seyrelme kontrolü yok. Aksi hâl "sağlık = −1.0" süreksiz bir sıçrama.
  - 78.1 ağırlıkları 13/8 (Büyüme/Sağlık) iken 78.3 iç ağırlığı 0.5/0.5. Bu tutarsızlık.
- **Risk:** Şirketin gerçek finansal durumu yanlış ölçülür. Skor görünürde matematiksel, özünde yüzeysel olur.
- **Öneri:** 68.2–68.6'nın zorunlu çekirdeğini KISIM VI'ya taşıyın. Sektör sınıfına göre değerleme yöntemi seçimi ekleyin: banka için P/TBV ve ROTCE, REIT için FFO/AFFO, sigorta için özsermaye bazlı yöntem. DCF için en az 3 senaryo ve WACC×g duyarlılık tablosu ekleyin. FCF'yi SBC-sonrası raporlayın. Her S_fund için "kalite bayrağı" üretin; kırmızı bayrak varsa güveni sınırlayın.
- **Doğrulama:** 10–15 şirkette (bank, REIT, yazılım, yarı iletken karması) iki ajanın DCF/EV köprüsünü elle karşılaştırın.

**K5 — Gap stres formülü stop'u aşan gap'i modellemiyor (YETERSİZ, Kritik)**
- **Bölüm:** 79.2.
- **Mevcut:** `Exit_stress = min(Stop_active, Entry × (1 − |Gap_99|))`.
- **Sorun:** Gap Entry'den ölçülüyor. Gap, stop mesafesinden küçükse (ör. stop %5, Gap_99 %4) `Exit_stress = Stop` olur. Yani gap-sonrası kötüleşme sıfır varsayılır ve `Q_gap ≈ Q_planned` olur. Oysa gap stop'tan sonra gerçekleşirse dolum yaklaşık `Stop × (1 − gap)` olur. Ayrıca `Gap_99` 252 günlük örnekte 1. yüzdelik, yani ~2–3 gözlem. Çok gürültülü.
- **Risk:** "Stres bütçesi" fiilen çalışmaz. En kötü günde gerçekleşen zarar planlanandan fazla olur.
- **Öneri (mevcut kuralı değiştirir):** `Exit_stress = Stop_active × (1 − G)`. `G`, hisseye özgü ve bilanço günlerini ayrı gösteren gap dağılımından (ör. 3–5 yıl, olay-ayrımlı) türetilir. Küçük örnekte sektör/likidite sınıfı üst sınırı uygulanır.
- **Doğrulama:** Geçmiş stop-through olaylarında gerçekleşen zarar / planlanan risk oranının dağılımı (R-kayması).

**K6 — İstatistiksel kabul kriterleri aritmetik olarak uyumsuz (YETERSİZ, Kritik)**
- **Bölüm:** 76.1, 81.5.
- **Mevcut:** Sharpe > 1.0, t-stat > 2.0, %95 CI alt sınırı > 0.5, 12 ay OOS (günlük strateji).
- **Sorun:** Yıllık Sharpe için yaklaşık t ≈ SR × √(yıl). 12 ayda t > 2 için SR ≥ 2 gerekir. SR = 1 ile t > 2 için yaklaşık 4 yıl OOS gerekir. Sharpe'ın standart hatası SR=1'de yaklaşık 1.2 olduğundan, CI alt sınırının 0.5'i geçmesi 12 ayda yaklaşık SR ≈ 3 ister. Bu kapı ya ulaşılamaz ya da eşik düşürmeye / p-hacking'e iteleyen bir baskı yaratır.
- **Ek:** Long-only hisse stratejisi, boğa piyasasında beta ile Sharpe > 1 üretebilir. Beta-ayarlı alfa t-testi yok (yalnızca baseline'ı geçme). Parametre sayısı yüzlerce (6 rejim × ~8 parametre + ağırlıklar). Parametre/OOS-trade oranı kuralı KISIM VI'da yok (35.2'de vardı). Backtest DD sınırı %20 iken canlı Kill Switch L3 −%15. Backtest'in kill switch'i simüle etmesi gerektiği yazılmamış.
- **Öneri (mevcut kuralı değiştirir):**
  - Kapıyı "net alfa'nın blok-bootstrap %95 alt sınırı > 0" ve "min 3 yıl OOS veya eş değer etkin örneklem" olarak yeniden yazın.
  - Beta/faktör regresyonu (piyasa + boyut/değer/momentum) ve bilgi oranı ekleyin.
  - Etkin parametre sayısını raporlayın ve DSR/PBO'yu zorunlu yapın.
  - Backtest'te Kill Switch'i simüle edin.
- **Doğrulama:** Kapının, rastgele (sıfır alfa) sinyallerde kabul oranını Monte Carlo ile ölçün (yanlış pozitif oranı).

## 4. Yetersiz kontrol mekanizmaları

| ID | Bölüm | Sınıf | Sorun ve risk | Öneri (etki) | Öncelik | Doğrulama |
|---|---|---|---|---|---|---|
| Y1 | 78.1, 77 Adım 13 | YETERSİZ | Skor bantları tamsayıya göre yazılmış (≤25, 26–44, 45–55, 56–74, ≥75); sürekli skorda 25.5, 55.5 gibi değerler tanımsız. `BUY_CANDIDATE` için "Score ≥ 55" eşiği NEUTRAL (45–55) içine düşüyor. Açık pozisyon + Score ≥ 75 etiket matrisinde yok ve "diğer haller → WAIT" oluyor (güçlü pozitif tutulan pozisyon WAIT görünür). | Bantları yarı açık aralıklarla yeniden yazın (`[a, b)`). Açık pozisyon + yüksek skor için etiket ekleyin (`HOLD`). (değiştirir) | Yüksek | Skor 0–100 taramasında her değerin tek etiket alması |
| Y2 | 76.3 vs 78.5 | YETERSİZ | Aynı tabloda "<60→0" ve sonra "55–59→0.50, WAIT yok" ifadesi çelişiyor. `direction_probability` P(getiri > +d_h) olarak tanımlı, yani "yükseliş olasılığı". Bearish yönde yüksek güvenli tahmin da `<60` ile WAIT oluyor. Üç sınıflı `class_probability` için "max < 65" ölü bölge nedeniyle çok katı. | Tek bir kanonik çarpan tablosu bırakın. `direction_probability`'yi "seçilen sınıfın olasılığı" olarak yeniden tanımlayın. (değiştirir) | Yüksek | Tüm olasılık kombinasyonları için karar tablosu testi |
| Y3 | 80, 80.1 | YETERSİZ | RESTRICTED'e giriş: günlük zarar veya DD ≤ −%8 veya VaR95 aşımı. Çıkış: yalnızca "zarar > −%1.5, 2 çevrim". DD veya VaR tetikliyse ertesi gün çıkış koşulu hemen sağlanır, yani flapping. LATCHED/RECOVERING için `DD > −%5` şartı var ama tüm Active Trade kapalı ve yeni alım yasakken DD (running peak referanslı) iyileşemez; kalıcı kilit riski. Peak yeniden tabanlama kuralı yok. | Her tetik için ayrı çıkış koşulu tanımlayın. LATCHED sonrası HWM yeniden tabanlama politikasını (sahip onaylı) yazın. (ekler) | Yüksek | Durum makinesi için sentetik DD senaryoları (kağıt üstü) |
| Y4 | 76.2 | YETERSİZ | Kalibrasyon havuzu 200 tahmin. Ufuklar örtüşüyor (5G/20G) ve aynı gündeki 40 hissenin sonuçları kesitsel olarak çok ilişkili. Etkin bağımsız örnek, sayılandan çok daha küçük. | Bağımsız gözlem sayısını (blok/tarih bazlı) raporlayın ve eşiği ona göre koyun. (değiştirir) | Yüksek | Etkin örneklem = kümelenmiş (tarih) sayı ile karşılaştırma |
| Y5 | 77 Adım 10, 79B | YETERSİZ | Edge eşiği `P50_net ≥ %0.2` (20G ufukta), tahmin hatası (MAE) genellikle yüzlerce baz puan olduğundan istatistiksel gürültünün altında. R/R, P50 hedefi / ATR stop oranı olarak hesaplanıyor; olasılık ağırlıklı beklenen değer (EV) yok (rotasyonda `p_win` var, AL'de yok). P10–P90 kapsama oranı bir kabul kapısı değil (yalnızca sıralama testi). | Edge'i `P10` veya kalibre alt sınır / hata ölçeği ile ilişkilendirin. EV kapısı ekleyin. Kapsama ve pinball loss'u kapıya bağlayın. (ekler) | Yüksek | Geçmiş tahminlerde kapıdan geçen/geçmeyen işlemlerin gerçekleşen net getirisi |
| Y6 | 76.8, 77 Adım 4 | YETERSİZ | Blackout yalnızca 5 gün; tahmin ufku 20G (içinde bilanço olabilir). Olay-özel beklenen hareket (implied/tarihsel) boyutlandırmaya girmiyor. Mevcut aktif pozisyonlar bilanço öncesi azaltılmıyor (eski 38.1 kaldırılmış). Bilanço tarihinin doğrulanmış mı tahmini mi olduğu tanımsız. | Ufuk içinde bilanço varsa olay-ayrımlı gap/forecast ve Q_gap kullanın. Tahmini tarihte muhafazakâr davranın. (ekler) | Yüksek | Bilanço haftası işlemlerinde gerçekleşen R-kayması |
| Y7 | 1.4, 61.12 | DOĞRULANAMADI | W-2026-11-B "ACTIVE"; 1.4 geçişin walk-forward ile onaylandığını söylüyor. 61.12 ise OOS onayına kadar CANDIDATE diyor. Hiçbir kanıt yok. SAT-W ağırlıkları da kalibrasyonsuz. | Statüyü "CANDIDATE" yapın veya kanıt bağlayın. (değiştirir) | Yüksek | Onay kaydı / walk-forward raporu varlığı |
| Y8 | 76.9, 76.12 | EKSİK | KISIM VI'da kaynak öncelik hiyerarşisi ve fiyat çelişki çözümü yok (36.3–36.4 tarihsel). AK-07 anomali eşikleri `null`. `CONFLICT` durumu var, çözüm kuralı yok. Ajanlar için "hangi fiyat doğru" kuralı belirsiz. | Veri-türü bazlı kaynak sırası ve çelişki toleransı ekleyin. Eşik onaylanana kadar iki bağımsız kaynakla teyit zorunluluğu koyun. (ekler) | Yüksek | Bilinen yanlış fiyatlı girdide çelişkinin yakalanması |
| Y9 | 74 İlke 2, 76.7.1 | DOĞRULANAMADI | SKHY (belgede SK Hynix ADS 1:10): yabancı özel ihraççı; 20-F/6-K döngüsü, KRW fonksiyonel para birimi, kapanışı ABD'den önce biten ana piyasa (gap dinamiği farklı), ADS oranı, stopaj. CIK ve oran belgede doğrulanmamış; ben de doğrulayamadım. USD-only/10-Q varsayımı bu enstrümana uymaz. | ADR/ADS için ayrı veri ve kur/seans kuralları ya da evrenden dışlama. Birincil kaynak doğrulaması yapılana dek "doğrulanmadı" kalmalı. (ekler) | Yüksek | SEC kaydı, ADS oranı, raporlama takvimi kontrolü |
| Y10 | 76.4 | YETERSİZ | `MAX_FACTOR_WEIGHT 0.30` için faktör/tema taksonomisi KISIM VI'da yok; kim etiketler belirsiz. Korelasyon kontrolü tek "maksimum ikili" ve 60G pencereli; ortak faktör maruziyeti (ör. yapay zekâ/yarı iletken) yakalanmıyor. | Sabit bir tema/faktör etiket listesi ve faktör bazlı (yüklenici/regresyon) maruziyet ekleyin. (ekler) | Orta-Yüksek | Örnek portföyde iki ajanın aynı faktör toplamını üretmesi |

## 5. Eksik finansal analiz ve risk yöntemleri

- **Sektöre özgü değerleme ve oranlar** (K4).
- **Kalite/muhasebe filtreleri:** tahakkuk oranı, alacak/stok-gelir ayrışması, SBC-sonrası FCF, restatement/denetçi görüşü.
- **Seyreltme:** EPS/FCF per-share büyümede geri alım ve seyreltme etkisinin ayrıştırılması.
- **Senaryo ve duyarlılık:** bear/base/bull + WACC/terminal duyarlılığı.
- **Refinansman riski:** borç vadesi, faiz karşılama, kur riski. 78.3'te yalnızca Net Debt/EBITDA var.
- **VaR:** 252G tarihsel %99 VaR yaklaşık 2.5 gözlemdir. ES için limit yok, yalnızca raporlama. Stres senaryolarında pozisyon→tarihsel şok eşlemesi (2008'de olmayan/yeni hisseler) tanımsız. Volatilite ölçekli/stres-VaR yok. 252G pencere kriz başında riski düşük gösterir.
- **Boyutlandırma:** Tek hisse %7 tavanı çoğu durumda bağlayıcıdır. Örneğin stop mesafesi %8 ise risk ≈ %0.56. %1 risk bütçesi bağlayıcı olmaktan çıkıyor. Bu gerçek risk bütçesi değil; fiilen ağırlık tavanı çalışıyor ve rapor bunu göstermeli.
- **Likidite:** Yalnızca ADV ve spread. Çıkış likiditesi (stres günü hacmi) kontrolü yok.

## 6. Veri ve kaynak doğrulama eksiklikleri

- Y8: kaynak hiyerarşisi ve çelişki kuralı KISIM VI'da yok.
- **Finansal veri PIT:** "as-reported" ile "standardize/restated" ayrımı, kabul zamanı (SEC acceptance datetime) ile dosyalama tarihi, XBRL etiket değişimleri tanımsız. Bu, fundamentals'ı PIT yapmanın pratik zorluğudur.
- **Bilanço takvimi:** Açıklanmış mı tahmini mi, BMO/AMC ayrımı yok.
- **Analist ve konsensüs verisi:** PIT anlık görüntü kaynağı belirsiz (K1 ile bağlı).
- **Kurumsal aksiyon:** AK-07 iyi tasarlanmış ama eşikleri `null`. Karara kadar ajanların kullanacağı geçici kural yok.
- **Haber/LLM sınıflandırması:** M.3 uyarınca PIT-uyumlu backtest edilemez; skora katkısı (Haber %8) bu yüzden doğrulanamaz. Onay yolu net değil.

## 7. Formül ve matematiksel doğruluk bulguları

| # | Bulgu | Sınıf |
|---|---|---|
| M1 | Gap stres: Entry bazlı gap (K5) | Yanlış sonuç üretebilir |
| M2 | Sharpe/t-stat/CI kapısı uyumsuz (K6) | Ulaşılamaz kriter |
| M3 | Skor bantları boşluklu, 55 sınırı çelişkili (Y1) | Tanımsız etiket |
| M4 | S_fund iç ağırlık 0.5/0.5, W-B ise 13/8 | Tutarsız |
| M5 | `R_unit = max(P_entry − Stop_init, M × ATR_entry)`: M, girişteki rejime mi yoksa o günkü rejime mi ait, ATR dondurulmuş mu belirsiz. Eldeki prototip güncel ATR ve güncel rejim M'sini kullanıyor; bu durumda `R_gain` her gün kayar. Şartname ile prototip burada ayrışıyor. | R-bazlı TRIM/Floor tutarsız |
| M6 | `TRIM_25` eşiği iki yerde: `exit_risk_score` 65, rejim `trim_score` (RISK_ON'da 70). Metin "sıkılaştırır" diyor ama RISK_ON'da gevşetiyor; hangisinin geçerli olduğu belli değil. | Belirsiz |
| M7 | Rejim etkisi üç kez sayılıyor: S_Regime (%10) + `trim_score` + M/α. Trend ve Momentum alt skorları ayrık basamaklı ve ilişkili (EMA/SMA kırılımı ile Z_price/D_ATR). | Çift/üçlü sayım |
| M8 | %80 kuralı ölü: opsiyonel faktörlerin toplamı en fazla %5. Zorunlu faktör eksikse zaten WAIT. Kural hiçbir zaman tetiklenemez. | Gereksiz kontrol |
| M9 | Crisis rejiminde geniş M (4.0) "kriz rejiminde stop genişletmek yasak" ilkesiyle kâğıt üstünde çelişiyor. Monotonluk (max) bunu telafi ediyor ama metin yanıltıcı; 80.4 "sıkılaştırılmış rejim" diyor, oysa M büyüyor. | Terminoloji |
| M10 | 77A JSON `drawdown_from_peak_pct`: −5.80 yerine −5.89. Şartname bunu zaten not etmiş. | Düşük |

## 8. Yapay zekâ ajanlarının görev ve denetim eksiklikleri

- **Rol tutarsızlığı:** 87.2 dört ajan (KIMI, GEMINI, DEEPSEEK, CLAUDE) tanımlıyor. Depoda yedi ajan belgesi ve sekiz prompt var. Hangi ajanın hangi analizin sahibi, hangisinin denetçisi olduğu tek yerde yok (AK-10 ertelenmiş).
- K3'teki bağımsız doğrulama protokolü, üretici/denetçi ayrımı ve kör çalışma kuralı eksik.
- **Doğrulama istemi:** Ajan "onaylıyorum" demek yerine kaynakla yeniden hesaplama ve çürütme denemesi yapmalı. Bunun şablonu yok.
- **Tek ajanlı sentez:** v7.0'ın tek sentez ajanı modeli, hata ortaklığı (aynı modelin aynı yanlışı hem üretip hem doğrulaması) riskini artırır. Bağımsız bir ikinci ajan kontrolü şart olmalı.
- **İşletim ritmi:** 30 dakikalık Kill Switch döngüsü, gün-içi felaket kesicisi ve trailing stop kontrolü ajan işletiminde yürütülemez. "Ajan modu" için günlük kapanış temelli bir profil tanımlı değil (bunu yalnızca gelecekteki yazılıma bırakmak yeterli değil; bugünkü karar süreci bu kurallara göre çalıştırılıyorsa tutarsız olur).

## 9. Önerilen yeni kontrol mekanizmaları

Aynı işi yapan çoğaltma üretmeden, en az sayıda ek:

1. **Ajan İşletim Protokolü** (K3).
2. **Kanıt Defteri:** İddia → kaynak → tarih → erişim zamanı → doğrulayan ajan.
3. **Hesap İzi + Çift Kör Hesap:** Sayısal sonuçların iki bağımsız ajanla yeniden üretimi.
4. **Hata Tohumlama Testi:** Periyodik olarak bilinçli yanlış girdi verip yakalama oranını ölçmek.
5. **Rejim Tablosu ve Teyit Kuralı** (K2).
6. **Finansal Kalite Kapısı:** Kırmızı bayrak varsa güven sınırı.
7. **Olay-Özel Risk Kapısı:** Bilanço ufuk içindeyse.
8. **Ajan Modu Çalışma Profili:** EOD tabanlı kontrol takvimi.
9. **Karar Geçersizlik Koşulları** (zaten 77A ve 87.3'te var; AL için de şablonlaştırın).

## 10. Düzeltilmesi veya yeniden tasarlanması gereken mevcut kurallar

| Kural | Değişiklik | Mevcut kuralı değiştirir mi? |
|---|---|---|
| 79.2 `Exit_stress` | Stop bazlı gap | Evet |
| 76.1/81.5 kabul kapıları | CI-bazlı alfa, süre/etkin örneklem, backtest'te Kill Switch | Evet |
| 78.1 bantlar, 77 Adım 13 etiketler | Yarı açık aralıklar, ≥75 açık pozisyon etiketi | Evet |
| 76.3/78.5 çarpan tablosu | Tek tablo, `direction_probability` yeniden tanımı | Evet |
| 80/80.1 çıkış koşulları | Tetik başına çıkış, HWM tabanlama | Ekler/değiştirir |
| 76.11.1 vs EK-F eşikleri | Tek `TRIM_25` eşiği | Evet |
| 79A.2 `R_unit` | Girişte dondur (M, ATR) | Netleştirir |
| 77 Adım 5 `%80` kuralı | Kaldır veya anlamlı hale getir | Evet |
| W-2026-11-B statüsü | CANDIDATE'e çek veya kanıtla | Evet |
| 74 İlke 4 | Geçiş dönemi istisnası + K3 protokolü | Ek |

## 11. Önceliklendirilmiş geliştirme yol haritası

**Aşama 0 (hemen, belge düzeyi):** K1, K2, K3'ün tanımları. Y1, Y2 etiket ve tablo onarımları. M5–M8 tutarlılık düzeltmeleri.
**Aşama 1:** K4 (finansal çekirdeğin KISIM VI'ya taşınması), K5 (gap formülü), K6 (kabul kapıları), Y7 (statü), Y8 (veri hiyerarşisi).
**Aşama 2:** Y3 (durum makinesi), Y4–Y6 (örnek, edge, bilanço), Y9–Y10 (ADR, faktör taksonomisi), VaR/ES iyileştirmeleri.
**Aşama 3:** Ajan hata-tohumlama programı ve periyodik yeniden denetim.

## 12. Nihai yeterlilik kararı

**Genel karar: KISMEN YETERLİ.** Araştırma ve "kâğıt üstü" karar desteği için kullanılabilir. Gerçek finansal karar desteği için henüz YETERSİZ.

- **Mevcut mimari korunmalı mı?** Evet. Risk kapıları, PIT ve statü disiplini, AL/SAT ayrımı ve olasılık-fiyat ayrımı korunmalı. Değişmesi gereken temel noktalar: KISIM VI'nın gerçekten öz-yeterli hale getirilmesi, ajan doğrulama protokolü ve kabul istatistiklerinin yeniden yazılması.
- **Profesyonel seviyeye yaklaşan alanlar:** Süreç yönetişimi, veri-zamanı disiplini, risk-kapısı felsefesi, dürüst statü raporlama.
- **Henüz yeterli olmayan alanlar:** Finansal analiz derinliği (K4), makro/sektör/sentiment tanımı (K1), rejim tanımı (K2), ajan denetimi (K3), istatistiksel kabul (K6), gap/stres modellemesi (K5).
- **Gerçek analizde kullanılmadan önce mutlaka giderilmesi gerekenler:** K1–K6, Y1–Y2, Y7–Y8.

**En önemli 10 öneri:**
1. K1 bileşenlerinin tanımlanması (tanımlanamayanların ağırlığının sıfırlanması).
2. Rejim tablosu + teyit/kalış kuralı.
3. Ajan İşletim Protokolü (çift kör hesap, hesap izi, üretici≠doğrulayıcı).
4. Finansal çekirdeğin KISIM VI'ya taşınması (EV köprüsü, sektör yöntemleri, kalite bayrakları, senaryolu DCF).
5. Gap stresinin stop bazlı yeniden yazılması.
6. Kabul kapısının CI-bazlı alfa ve yeterli süre ile yeniden tasarlanması.
7. Skor bandı/etiket/çarpan çelişkilerinin giderilmesi.
8. Veri kaynağı hiyerarşisi ve çelişki çözümü.
9. Kalibrasyon ve edge eşiklerinin etkin örneklem ve hata ölçeğine bağlanması.
10. W-2026-11-B ve SAT-W ağırlıklarının kanıt gelene kadar CANDIDATE etiketlenmesi.

**Önemli kısıt:** Yukarıdaki bulguların çoğu, belgenin kendi içindeki mantığa ve elle hesaplamaya dayanır. SKHY gibi dış kimlik/veri iddiaları ve gerçekleşen performans iddiaları doğrulanamamıştır (DOĞRULANAMADI). Önerdiğim sayısal eşikler yalnızca örnek niteliğindedir; kalibrasyon ve sahip onayı gerektirir.
