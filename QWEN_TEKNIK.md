# ARFEZ AI v7.0 — BAĞIMSIZ TEKNİK DENETİM RAPORU

**Denetçi Profili:** CFA / Yatırım Bankacılığı geçmişine sahip bağımsız yatırım analisti  
**Denetim Tarihi:** 12 Aralık 2026  
**Denetim Kapsamı:** ARFEZ AI v7.0 şartnamesi (KISIM VI, Bölüm 74–87 + EK-A..EK-O)  
**Denetim Yaklaşımı:** Şartname metninin doğrulanması değil; finansal analiz, risk yönetimi, matematiksel tutarlılık ve karar destek mekanizmalarının profesyonel standartlara göre bağımsız değerlendirilmesi

---

## 1. GENEL TEKNİK DEĞERLENDİRME

ARFEZ AI v7.0, dokümantasyon titizliği, Point-in-Time (PIT) veri disiplini, audit trail bütünlüğü ve güvenlik kilidi (8 feature flag) mimarisi açısından **profesyonel standartların üzerinde** bir şartname yapısına sahiptir. Özellikle `LIVE_EXECUTION_ALLOWED: false` statik kilidi, `ENABLE_PYRAMIDING: false` güvenlik varsayılanı ve `PaperTradingGate` + Risk Komitesi PKI onayı üçlü kapısı, canlı sistemlere geçişte endüstri standardının ötesinde bir olgunluk göstermektedir.

**Ancak**, şartname **finansal analiz derinliği, faktör modellemesi, stres testi metodolojisi ve kalibrasyon garantisi** açısından profesyonel bir karar destek sistemi için kritik boşluklar taşımaktadır. Şartname, "ne yapılacağını" detaylı tanımlamış ancak "nasıl doğrulanacağını" ve "hangi durumlarda başarısız olacağını" yeterli düzeyde ele almamıştır.

**Genel Yeterlilik Puanı:** 10 üzerinden **6.2/10**
- Mimari disiplin ve güvenlik: 8.5/10
- Finansal analiz derinliği: 5.0/10
- Risk yönetimi metodolojisi: 6.5/10
- Matematiksel tutarlılık: 7.0/10
- Kalibrasyon ve doğrulama: 5.5/10
- Ajan kontrol mekanizmaları: 5.0/10

---

## 2. PROJENİN GÜÇLÜ YÖNLERİ

Aşağıdaki alanlarda ARFEZ AI v7.0 **profesyonel seviyeye ulaşmıştır**:

| Alan | Güçlü Yön | Referans |
|------|-----------|----------|
| **PIT Veri Disiplini** | `available_at <= decision_time` filtresi, `asof_date`/`available_at` ayrımı, revize veri sızıntı yasağı | Bölüm 76.9, EK-G.1 |
| **Audit Trail Bütünlüğü** | Append-only SHA-256 hash-zincirli 34 alanlı SAT audit kaydı | Bölüm 77A Adım 10, EK-F |
| **Güvenlik Kilitleri** | 8 feature flag + 3 koşullu asimetrik TP/SL aktivasyonu | Bölüm 76.11.0 |
| **Stop Monotonluğu** | `Stop_t >= Stop_{t-1}` kuralı, krizde stop gevşetme yasağı | Bölüm 79A.1 |
| **Çift Cezalandırma Yasağı** | Kalabalık/likidite riski ya `Stop_buffer` açar ya `risk_pct` kırpar, ikisi aynı anda değil | Bölüm 79B.3 |
| **Kill Switch Mimarisi** | 5 durumlu histerezisli makine, takvim sıfırlama yasağı | Bölüm 80 |
| **Gap Stres Modeli** | `Exit_stress = min(Stop_active, Entry × (1 - |Gap_99|))` ile tek uygulamalı gap | Bölüm 79.2 |
| **SAT/AL Taraflar Ayrı** | Kill Switch portföy düzeyi, SAT hisse düzeyi, paralel çalışır | Bölüm 80.4 |

---

## 3. KRİTİK EKSİKLİKLER

### 3.1. Faktör Modellemesi ve Style Exposure Analizi — **EKSİK**

**İlgili Bölüm:** Bölüm 78 (ARFEZ Score), Bölüm 78A (Exit_Risk_Score)

**Mevcut Durum:** ARFEZ Score 11 faktör (Teknik Trend, Momentum, Makro, Temel Büyüme, Sağlık, Değerleme, Sektör, Cross-Asset, Haber, Analist, Options) üzerinden hesaplanıyor. SAT Exit_Risk_Score 5 alt motor (Trend, Momentum, Volume/Inst, Valuation, Regime) kullanıyor.

**Tespit Edilen Sorun:**
- **Barra/Axioma tarzı risk faktörü modeli yok.** Sistem, hissenin Value/Growth/Momentum/Quality/Size/Volatility style factor'lere maruziyetini ölçmüyor.
- **Macro factor sensitivity analizi yok.** Hisseyin faiz oranları (duration), kredi spreadleri, DXY, petrol ve bakır gibi emtia fiyatlarına beta'sı hesaplanmıyor.
- **Sector-relative strength sadece GICS sektörüne göre** yapılıyor; industry-level ve peer-group relative strength eksik.
- **Factor timing sinyali yok.** Sistem, value factor'ün outperform edeceği rejimi growth factor'ün outperform edeceği rejimden ayırt edemiyor.

**Oluşturabileceği Risk:**
- 2022 gibi factor rotation yıllarında (growth → value), sistem growth hisselerinde ısrar edip drawdown üretebilir.
- NVDA, AMD, AVGO, TSM gibi yüksek korelasyonlu hisseler "farklı hisse" gibi görünse de tek bir "AI/semiconductor factor" maruziyeti taşıyor. Sistem bunu `CORR_REDUCE_THRESHOLD > 0.75` ile yakalayabilir ama factor-level maruziyeti göremez.
- Portföyün implicit factor betası raporlanmadığı için, kullanıcı "çeşitlendirilmiş portföy" sanırken aslında tek bir factor'e yoğunlaşmış olabilir.

**Önerilen Çözüm:**
1. **Faktör Maruziyet Matrisi Ekle:** Her hisse için 6 style factor (Value, Growth, Momentum, Quality, Size, Low-Vol) + 5 macro factor (Rates, Credit, FX, Energy, Metals) betası hesapla.
2. **Portföy Factor Exposure Raporu:** Portföyün ağırlıklı factor betasını her gün raporla.
3. **Factor Budget Kısıtı:** Her factor'e maksimum %X maruziyet sınırı koy (mevcut `MAX_FACTOR_WEIGHT = 0.30` buna örnek ama factor tanımı belirsiz).
4. **Regime-Conditional Factor Weights:** RISK_OFF rejiminde Quality/Value factor ağırlığını, RISK_ON rejiminde Growth/Momentum ağırlığını artır.

**Öncelik:** **Kritik**  
**Mevcut Tasarıma Etkisi:** Bölüm 78.1'e 5 yeni factor exposure alanı eklenir; `EK-F`'e factor budget parametreleri eklenir.  
**Doğrulama Yöntemi:** 2018–2022 factor rotation dönemlerinde portföyün factor betası zaman serisi üretilir; factor-neutral benchmark (örn. S&P 500 Equal Weight) ile karşılaştırılır.

---

### 3.2. DCF Motorunda Terminal Value ve WACC Derinliği — **YETERSİZ**

**İlgili Bölüm:** Bölüm 78.4 (DCF Değerleme)

**Mevcut Durum:**
- FCFF yöntemi, WACC ile iskonto
- Terminal Value: Gordon Growth modeli, `DCF_TERMINAL_GROWTH_CAP = 0.025`
- `DCF_ERP = 0.05` (sabit equity risk premium)
- Terminal value'nin toplam değere oranı kontrolü var ama eşik belirtilmemiş

**Tespit Edilen Sorun:**
1. **Terminal Value / EV oranı için eşik yok.** Profesyonel standartta TV/EV > %60–70 uyarı, > %80 red sebebidir. Şartname "aşırı büyük kısmını oluşturuyorsa uyarı verilir" diyor ama sayısal eşik yok.
2. **WACC sabit varsayımlara dayanıyor.** `DCF_ERP = 0.05` sabit; oysa Damodaran verilerine göre ERP dönemsel olarak %3.5–%7 arasında değişiyor. Beta nasıl hesaplanıyor (raw, adjusted Blume, Vasicek)? Cost of debt gözlemlenen mi sentetik mi? Country risk premium ekleniyor mu?
3. **Implicit expectations analizi yok.** Market'in hisseyi hangi büyüme oranında fiyatladığını gösteren reverse DCF yok.
4. **Scenario probability weighting yok.** Bear/base/bull senaryoları var ama olasılıkları nasıl belirleniyor?
5. **Sum-of-parts valuation yok.** Konglomeratlar (örn. Berkshire, GE tarihçesi) için segment bazlı değerleme yok.
6. **Reverse DCF yok.** "Market şu an %X büyüme fiyatlıyor, bu gerçekçi mi?" sorusunu sormuyor.

**Oluşturabileceği Risk:**
- Yüksek büyüme hisselerinde (örn. ELF, PLTR) terminal value EV'nin %85'ini oluşturabilir; sistem bunu "geçerli DCF" olarak raporlayabilir.
- Sabit ERP = %5, 2020 gibi düşük faiz ortamında çok muhafazakar, 2022 gibi yüksek faiz ortamında çok agresif olabilir.
- Bear/base/bull senaryoları eşit ağırlıklı (33/33/33) alınıyorsa, bu olasılık dağılımı gerçekçi değil.

**Önerilen Çözüm:**
1. **TV/EV Eşiği Ekle:** `DCF_TV_EV_MAX = 0.70` (uyarı), `0.80` (red). `EK-F`'e ekle.
2. **Dinamik ERP:** ERP'yi Shiller CAPE yield'inden türet: `ERP = E/P (CAPE) - 10Y_TIPS_yield`. Sabit %5 yerine dönemsel.
3. **Beta Hesaplama:** Raw beta (2Y weekly), Blume adjusted (`0.67 × raw + 0.33 × 1.0`), Vasicek adjusted üçünü de hesapla, Vasicek'i kullan.
4. **Reverse DCF Modülü Ekle:** "Market şu anki fiyatta hangi CAGR'yi fiyatlıyor?" sorusunu sor. Bu CAGR, şirketin historical growth ve analyst consensus'un dışında ise `VALUATION_ANOMALY` uyarısı ver.
5. **Scenario Probability:** Bear/base/bull olasılıklarını analyst consensus dağılımından ve options-implied volatility skew'ten türet.

**Öncelik:** **Kritik**  
**Mevcut Tasarıma Etkisi:** Bölüm 78.4'e 5 yeni alt modül eklenir; `EK-F valuation_dcf:` bloğuna `DCF_TV_EV_MAX`, `DCF_ERP_METHOD`, `DCF_BETA_METHOD` parametreleri eklenir.  
**Doğrulama Yöntemi:** 50 hisse üzerinde reverse DCF ile market-implied growth hesaplanır; bu growth'in historical growth ile korelasyonu test edilir.

---

### 3.3. Beklenen Kıyı Riski (Expected Shortfall) Derinliği — **KISMEN YETERLİ**

**İlgili Bölüm:** Bölüm 76.4 (Risk Motoru), Bölüm 63.5

**Mevcut Durum:**
- `VAR_95_DAILY_LIMIT = 0.025`, `VAR_99_DAILY_LIMIT = 0.040`
- Tarihsel simülasyon VaR ve ES hesaplanıyor
- "Yalnız normal dağılım varsayımıyla rapor yasak"

**Tespit Edilen Sorun:**
1. **Component VaR / Marginal VaR / Incremental VaR hesaplamaları yok.** Portföy VaR'ı %2.5 aştığında "hangi hisse ne kadar katkı verdi?" sorusu cevaplanamıyor.
2. **Liquidity-adjusted VaR (L-VaR) yok.** Normal VaR, pozisyonun 1 günde likide edilebileceğini varsayar; oysa küçük cap hisselerde liquidation 3–5 gün sürebilir.
3. **Conditional ES (CES) yok.** ES zaten VaR'ın ötesindeki ortalama kayıp ama "VaR'ı aşan kayıpların dağılımı" raporlanmıyor.
4. **Stres testi senaryoları tanımlı ama reverse stress testing yok.** "Portföyü %20 drawdown'a uğratacak senaryo nedir?" sorusu sorulmuyor.
5. **Wrong-way risk analizi yok.** Hisse ile korelasyonun krizde 1'e yaklaştığı durumlar (örn. 2008'de tüm hisselerin korelasyonu 0.8+) için ayrı korelasyon matrisi var ama bu matrisin VaR'a etkisi raporlanmıyor.

**Oluşturabileceği Risk:**
- Portföy VaR'ı %2.5 altındayken sistem "risk kontrol altında" diyebilir; oysa NVDA pozisyonu VaR'ın %60'ını tek başına oluşturuyor olabilir.
- 2020 Mart gibi likidite krizlerinde L-VaR, normal VaR'ın 3 katına çıkabilir; sistem bunu göremez.
- Reverse stress testing olmadan, "sistemi çökertecek senaryo" bilinmez ve hazırlıksız yakalanır.

**Önerilen Çözüm:**
1. **Component VaR Raporu:** Her pozisyonun portföy VaR'ına katkısını (%) raporla. `MAX_SINGLE_STOCK_VAR_CONTRIBUTION = 0.25` sınırı koy.
2. **Liquidity-Adjusted VaR:** `L-VaR = VaR + (position_size / ADV_20) × liquidation_penalty`. `liquidation_penalty` participation rate'e göre artan fonksiyon.
3. **Reverse Stress Testing:** "Portföyü %15 drawdown'a uğratacak en olası senaryo"yu tarihsel veri + Monte Carlo ile bul. Bu senaryonun olasılığını raporla.
4. **Kriz Korelasyon Matrisi Ayrımı:** Normal ve kriz korelasyon matrisi zaten var (Bölüm 63.6) ama kriz matrisinin VaR'a etkisini ayrı raporla.

**Öncelik:** **Yüksek**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.4'e `MAX_SINGLE_STOCK_VAR_CONTRIBUTION`, `LIQUIDITY_ADJUSTED_VAR_METHOD` parametreleri eklenir.  
**Doğrulama Yöntemi:** 2008, 2020, 2022 kriz dönemlerinde L-VaR ile normal VaR karşılaştırılır; farkın %50'yi aştığı dönemler incelenir.

---

### 3.4. Confidence Kalibrasyonunda Coverage Garantisi Yok — **YETERSİZ**

**İlgili Bölüm:** Bölüm 76.2, 76.3, 67

**Mevcut Durum:**
- Isotonic Regression ile kalibrasyon
- Brier Score ve Log Loss izleniyor
- Reliability diagram sapması < 0.10 şartı
- `DIR_CONF_WAIT < 60`, `RET_CONF_WAIT < 55`, `CLS_CONF_WAIT < 65`

**Tespit Edilen Sorun:**
1. **Conformal prediction kullanılmıyor.** Isotonic regression "ortalama" kalibrasyon yapıyor ama "bu tahminin %90 güven aralığı şudur" garantisini veremiyor.
2. **P10–P90 aralığının coverage oranı raporlanmıyor.** Sistem "P10–P90 aralığı" üretiyor ama bu aralığın gerçekten %80 coverage sağlayıp sağlamadığı test edilmiyor.
3. **Class imbalance ele alınmamış.** BULLISH/BEARISH/NEUTRAL sınıfları dengesiz olabilir; Isotonic regression minority class'ta kötü kalibre edebilir.
4. **Sharpness vs reliability ayrımı yok.** Kalibrasyon "güvenilir" (reliable) olabilir ama "keskin" (sharp) olmayabilir; yani geniş aralıklar üretip her şeyi kapsayabilir.
5. **Regime-dependent calibration zayıf.** `(horizon, market_regime)` havuz ayrımı var ama CRISIS_STRESS rejiminde örneklem az olabilir; `ALL_REGIMES` fallback kullanılırsa kalibrasyon bozulur.

**Oluşturabileceği Risk:**
- Sistem "Confidence = 80" dediğinde, bu tahminin gerçekten %80 isabet etmesi gerekirken, kalibrasyon drift'i nedeniyle %65 isabet edebilir.
- P10–P90 aralığı "dar" görünür ama gerçek coverage %60'tır; kullanıcı "kesinlik" yanılsamasına kapılır.
- CRISIS_STRESS rejiminde kalibrasyon yetersiz örneklemle yapılır ve yanlış Confidence üretilir.

**Önerilen Çözüm:**
1. **Conformal Prediction Ekle:** Split conformal veya CV+ conformal ile "bu tahminin %90 güven aralığı şudur" garantisini ver.
2. **Coverage Monitoring:** P10–P90 aralığının gerçek coverage'ını rolling 100 tahminde izle. Coverage < %75 ise `CALIBRATION_WARNING` ver.
3. **Sharpness-Reliability Decomposition:** Brier Score'u reliability, resolution ve uncertainty bileşenlerine ayır. Sadece reliability değil, resolution'ı da izle.
4. **Regime-Specific Minimum Sample:** CRISIS_STRESS rejimi için minimum 50 tahmin şartı koy; altında `INSUFFICIENT_REGIME_SAMPLE` uyarısı ver ve Confidence'ı %10 düşür.

**Öncelik:** **Yüksek**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.2'ye `CONFORMAL_PREDICTION_METHOD`, `P10_P90_COVERAGE_MIN`, `REGIME_MIN_SAMPLE` parametreleri eklenir.  
**Doğrulama Yöntemi:** 200 OOS tahmin üzerinde P10–P90 coverage oranı hesaplanır; %75–%85 bandında olmalı.

---

### 3.5. Nakit Akış Kalitesi ve Accruals Analizi — **EKSİK**

**İlgili Bölüm:** Bölüm 78.3 (Temel Analiz Motoru)

**Mevcut Durum:**
- Revenue Growth, EPS Growth, FCF Growth
- Gross/Operating/Net Margin, ROE, ROIC
- Debt, Debt/Equity, Interest Coverage
- "FCF kalite değerlendirmesi" var ama yüzeysel (Bölüm 68.2)

**Tespit Edilen Sorun:**
1. **Accruals ratio hesaplaması yok.** Net income ile operating cash flow arasındaki fark (accruals), earnings quality'nin en önemli göstergesi. Sloan (1996) accruals anomaly'si bu alanda temel.
2. **Earnings manipulation detection zayıf.** Beneish M-Score, Altman Z-Score gibi standart modeller yok.
3. **Working capital dynamics analizi yok.** DSO (Days Sales Outstanding), DIO (Days Inventory Outstanding), DPO (Days Payable Outstanding) trendleri izlenmiyor.
4. **Revenue quality ayrımı yok.** Recurring vs one-time revenue, organic vs acquisition growth ayrımı yok.
5. **Capital allocation track record yok.** Şirketin geçmişte ROIC > WACC projelere yatırım yapıp yapmadığı, share buyback'lerin timing'i, dividend sustainability analizi yok.
6. **Off-balance sheet risk analizi yok.** Operating lease (IFRS 16 öncesi), variable interest entities, contingent liabilities detaylı incelenmiyor.

**Oluşturabileceği Risk:**
- Yüksek net income ama negatif operating cash flow olan hisse (earnings manipulation) "sağlıklı" olarak skorlanabilir.
- DSO sürekli artan bir şirket (kanal doluyor, satışlar sahte) tespit edilemez.
- Share buyback ile EPS'yi şişiren ama organic growth'i zayıf şirket "yüksek büyüme" olarak skorlanabilir.

**Önerilen Çözüm:**
1. **Accruals Ratio Ekle:** `Accruals = (Net Income - Operating Cash Flow) / Total Assets`. `|Accruals| > 0.10` ise `EARNINGS_QUALITY_WARNING`.
2. **Beneish M-Score:** 8 değişkenli M-Score hesapla. `M-Score > -1.78` ise `MANIPULATION_SUSPECTED`.
3. **Working Capital Trend:** DSO, DIO, DPO'yu 8 çeyrek boyunca izle. Trend bozulması varsa `WORKING_CAPITAL_DETERIORATION`.
4. **Revenue Quality:** Recurring revenue %'si (şirket açıklamasından NLP ile çıkar), organic growth rate.
5. **Capital Allocation Score:** Geçmiş 5 yılda ROIC > WACC projelere yatırım, buyback timing (fiyat adil değer altındayken mi üstündeyken mi?), dividend payout ratio sustainability.

**Öncelik:** **Kritik**  
**Mevcut Tasarıma Etkisi:** Bölüm 78.3'e 5 yeni alt modül eklenir; `S_fund` skoruna `S_quality` bileşeni eklenir (ağırlık %15, diğerlerinden düşülür).  
**Doğrulama Yöntemi:** 2018–2022 arasında earnings restatement yapan 30 hisse üzerinde M-Score ve accruals ratio'nun tespit gücü test edilir.

---

## 4. YETERSİZ KONTROL MEKANİZMALARI

### 4.1. Paper Trading Gate — Kalite Metriği Keyfi

**İlgili Bölüm:** Bölüm 85.1, EK-J.2 (AK-02)

**Mevcut Durum:**
- `Q_signal = 0.375 × SAT_PCR + 0.3125 × WF + 0.1875 × DI + 0.125 × RA`
- Ağırlıklar (0.375, 0.3125, 0.1875, 0.125) toplamı 1.0000
- `PAPER_MIN_AVG_QUALITY = 0.70`
- `PAPER_QUALITY_LCB95_MIN = null` (OWNER_DECISION_REQUIRED)

**Tespit Edilen Sorun:**
1. **Ağırlıkların dayanağı yok.** 0.375, 0.3125, 0.1875, 0.125 ağırlıkları neden bu değerlerde? Empirik kanıt (örn. historical backtest'te hangi bileşenin predictive power'ı yüksek) sunulmamış.
2. **LCB95 eşiği `null`.** Canlıya geçiş için kritik bir eşik belirsiz. Bu, "canlıya geçiş kriteri"nin tamamlanmadığı anlamına geliyor.
3. **EF (Execution Fidelity) sadece SHADOW/BROKER modunda ölçülebiliyor.** PAPER modunda EF = null, yani execution quality doğrulanamadan canlıya geçiş yapılıyor.
4. **100 sinyal penceresi keyfi.** Neden 100? İstatistiksel olarak 100 sinyal, %95 güven aralığında ±%10 margin of error veriyor; bu yeterli mi?

**Önerilen Çözüm:**
1. **Ağırlıkları Backtest'ten Türet:** Historical backtest'te her bileşenin (SAT_PCR, WF, DI, RA) directional accuracy'yi ne kadar predict ettiğini regression ile ölç; standardize coef'leri normalize et.
2. **LCB95 Eşiğini Belirle:** `PAPER_QUALITY_LCB95_MIN = 0.65` önerilir (Bölüm 76.1'deki `SHARPE_CI_LOWER_MIN = 0.5` ile tutarlı).
3. **PAPER Modunda Execution Proxy:** PAPER modunda simulated slippage ile EF proxy'si üret; `EF_PAPER_PROXY = 1 - |simulated_slippage| / c_budget_eff`.
4. **Dinamik Pencere:** 100 sinyal yerine `min(100, max(75, 2 × n_factors))` formülüyle adaptif pencere.

**Öncelik:** **Yüksek**  
**Mevcut Tasarıma Etkisi:** EK-J.2'deki `Q_signal` formülü değişmez ama ağırlıkların türetilme yöntemi eklenir. `PAPER_QUALITY_LCB95_MIN = 0.65` olarak sabitlenir.  
**Doğrulama Yöntemi:** 500 historical sinyal üzerinde her bileşenin predictive power'ı logistic regression ile ölçülür.

---

### 4.2. Backtest'te Look-Ahead Bias Tespiti — **KISMEN YETERLİ**

**İlgili Bölüm:** Bölüm 76.9, 81, EK-G.1

**Mevcut Durum:**
- `available_at <= decision_time` PIT filtresi
- `pit_guard.py` ile veri sızıntı kontrolü
- Restatement detection yok

**Tespit Edilen Sorun:**
1. **Financial restatement detection yok.** Şirket geçmiş bilançosunu düzelttiğinde, bu düzeltme `available_at` ile işaretleniyor ama "restatement magnitude" ölçülmüyor. %1'lik restatement ile %30'luk restatement aynı şekilde ele alınıyor.
2. **Accounting standard change detection yok.** IFRS 16 (lease), ASC 606 (revenue recognition) gibi standart değişiklikleri şirketlerin finansallarını karşılaştırılamaz hale getiriyor.
3. **Pro-forma vs GAAP reconciliation yok.** Şirketler "adjusted EBITDA" gibi non-GAAP metrikler açıklıyor; bunların GAAP ile reconciliasi otomatik kontrol edilmiyor.
4. **Non-GAAP metric consistency yok.** Şirket "adjusted EPS" tanımını her çeyrek değiştirebilir; sistem bunu tespit edemiyor.

**Önerilen Çözüm:**
1. **Restatement Magnitude Scoring:** `Restatement_Magnitude = |Restated_Value - Original_Value| / |Original_Value|`. `> 0.05` ise `MINOR_RESTATEMENT`, `> 0.20` ise `MAJOR_RESTATEMENT` (bu hisse 6 ay evren dışı).
2. **Accounting Standard Change Flag:** SEC filing'lerinden standard change tespit et; bu dönemden önceki ve sonraki finansalları karşılaştırılamaz olarak işaretle.
3. **Non-GAAP Reconciliation Check:** Şirket açıklamasından non-GAAP metric'i GAAP'e reconcile et; fark > %20 ise `NON_GAAP_ANOMALY`.
4. **Definition Consistency Check:** Non-GAAP metric tanımının son 4 çeyrekte değişip değişmediğini NLP ile kontrol et.

**Öncelik:** **Yüksek**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.9'a `RESTATEMENT_MAGNITUDE_THRESHOLD`, `NON_GAAP_RECONCILIATION_MAX_DIFF` parametreleri eklenir.  
**Doğrulama Yöntemi:** 2015–2022 arasında restatement yapan 50 hisse üzerinde magnitude scoring'in predictive power'ı test edilir.

---

### 4.3. Ajan Hallucination Detection — **YETERSİZ**

**İlgili Bölüm:** Bölüm 76.12, EK-J.10 (AK-10)

**Mevcut Durum:**
- Ajan çıktıları JSON şemasına uymak zorunda
- `evidence[]` boşsa WAIT
- Deterministik motorlar sayısal hesaplama yapıyor, ajanlar sadece araştırma

**Tespit Edilen Sorun:**
1. **Tek ajanlı mimariye geçiş (Google/Gemini) tek nokta başarısızlığı riski yaratıyor.** 7 ajanlı çapraz denetim artık yok; tek ajanın hallucination'ı tespit edilemiyor.
2. **Ajan çıktısının fact-checking'i zayıf.** Ajan "NVDA Q3 revenue $35B" dediğinde, bu rakam SEC filing ile otomatik karşılaştırılmıyor.
3. **Source URL doğrulaması yok.** Ajan kaynak olarak URL veriyor ama bu URL'nin gerçekten o bilgiyi içerip içermediği kontrol edilmiyor.
4. **Temporal consistency check yok.** Ajan bugün "NVDA growth %50" dedi, 1 hafta önce "%30" dediyse bu tutarsızlık tespit edilmiyor.

**Önerilen Çözüm:**
1. **Deterministik Fact-Check:** Ajanın iddia ettiği her sayısal veri (revenue, EPS, margin) için SEC EDGAR / company IR sayfasından otomatik doğrulama yap.
2. **URL Content Verification:** Verilen URL'yi fetch et; sayfa içeriğinde iddia edilen bilginin geçtiğini NLP ile doğrula.
3. **Temporal Consistency Monitor:** Ajanın son 30 gündeki çıktılarını izle; aynı metrik için %20'den fazla değişim varsa `AGENT_INCONSISTENCY` uyarısı ver.
4. **Second Opinion Gate:** Kritik kararlar (BUY_CANDIDATE, EXIT) için ikinci bir bağımsız ajan çağrısı yap (bütçe kısıtı altında `RISK_ANALYSIS_BUDGET`'ten).

**Öncelik:** **Kritik**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.12'ye `FACT_CHECK_METHOD`, `URL_VERIFICATION_REQUIRED`, `TEMPORAL_CONSISTENCY_THRESHOLD` parametreleri eklenir.  
**Doğrulama Yöntemi:** 100 historical ajan çıktısı üzerinde fact-checking accuracy'si ölçülür; %95 üstü olmalı.

---

## 5. EKSİK FİNANSAL ANALİZ VE RİSK YÖNTEMLERİ

### 5.1. Options-Implied Bilgilerin Kullanımı — **KISMEN YETERLİ**

**İlgili Bölüm:** Bölüm 78.1 (Options/Positioning %2 ağırlık)

**Mevcut Durum:** Options verisi opsiyonel faktör (%2 ağırlık); Call/Put Ratio, Open Interest, IV Rank kullanılıyor.

**Eksik Olan:**
1. **Implied volatility surface analizi yok.** Skew (25-delta put vs call), term structure (1M vs 3M IV), ve surface curvature (convexity) analizleri yok.
2. **Options-implied move vs historical move karşılaştırması yok.** "Options market %X hareket fiyatlıyor, historical vol %Y" karşılaştırması yok.
3. **Gamma exposure (GEX) analizi yok.** Market maker'ların gamma hedge'lerinin fiyat üzerindeki etkisi (gamma squeeze, pin risk) incelenmiyor.
4. **Unusual options activity detection zayıf.** Block trade, sweep order, unusual volume gibi spesifik pattern'ler yok.

**Önerilen Çözüm:**
1. **IV Surface Metrics:** 25-delta skew, 1M-3M term structure, ATM IV vs OTM IV farkını hesapla.
2. **IV-HV Spread:** `IV_HV_Spread = IV_ATM - HV_20D`. `> 2 × std` ise `OVERPRICED_OPTIONS`.
3. **GEX Profile:** Strike bazında gamma exposure profili çıkar; `GEX_zero` (gamma nötr nokta) hesapla; bu nokta magnetic support/resistance olarak çalışır.
4. **Unusual Activity Score:** Volume/OI ratio > 2, block trade > $1M, sweep order pattern gibi kriterlerle skor üret.

**Öncelik:** **Orta**  
**Mevcut Tasarıma Etkisi:** Options faktörünün ağırlığı %2'den %5'e çıkarılır (diğer faktörlerden düşülür).  
**Doğrulama Yöntemi:** GEX zero noktasının support/resistance olarak isabet oranı 100 historical örnek üzerinde test edilir.

---

### 5.2. Makro Transmitting Kanalları — **YÜZEYSEL**

**İlgili Bölüm:** Bölüm 70.1

**Mevcut Durum:** Faiz, enflasyon, DXY, tahvil, kredi spread, likidite, büyüme transmit kanalları tanımlı.

**Eksik Olan:**
1. **Yield curve dynamics detaylı değil.** 2s10s spread, 3m10y spread, real yields (TIPS) analizi yok.
2. **Liquidity aggregates eksik.** M2, TGA (Treasury General Account), RRP (Reverse Repo), bank reserves gibi Fed balance sheet bileşenleri izlenmiyor.
3. **Fiscal policy impact yok.** Government spending, tax policy, deficit/surplus etkisi analiz edilmiyor.
4. **Global macro transmission zayıf.** ABD dışı makro (ECB, BOJ, PBOC) etkisi sınırlı.
5. **Credit cycle indicator yok.** HY OAS, IG OAS, leveraged loan spread, CDS index gibi kredi döngüsü göstergeleri detaylı değil.

**Önerilen Çözüm:**
1. **Yield Curve Factors:** PCA ile yield curve'den 3 factor çıkar (Level, Slope, Curvature); her factor'ün sektörel etkisini modelle.
2. **Liquidity Index:** `Liquidity_Index = M2 - TGA - RRP` (net likidite). Bu index'in S&P 500 ile korelasyonunu izle.
3. **Fiscal Impulse:** `Fiscal_Impulse = ΔGovernment_Spending / GDP + ΔTax_Revenue / GDP`. Positive impulse = growth positive.
4. **Global Macro Basket:** ABD, Avrupa, Japonya, Çin makro surprise index'lerini ağırlıklı sepette topla.
5. **Credit Cycle Phase:** HY OAS seviyesine göre "Early Cycle / Mid Cycle / Late Cycle / Recession" fazını belirle.

**Öncelik:** **Yüksek**  
**Mevcut Tasarıma Etkisi:** Bölüm 70.1'e 5 yeni alt modül eklenir; `S_macro` skoruna liquidity ve credit cycle bileşenleri eklenir.  
**Doğrulama Yöntemi:** 2008, 2020 krizlerinde liquidity index ve credit cycle phase'in öncü gösterge performansı test edilir.

---

### 5.3. Performance Attribution — **EKSİK**

**İlgili Bölüm:** Bölüm 81 (Backtest)

**Mevcut Durum:** Sharpe, Sortino, MaxDD, Calmar, Profit Factor, Alpha, Information Ratio raporlanıyor.

**Eksik Olan:**
1. **Brinson-Fachler attribution yok.** Portföy getirisinin allocation, selection ve interaction bileşenlerine ayrımı yok.
2. **Factor attribution yok.** Getiri hangi factor'lere (value, growth, momentum, quality) atfediliyor?
3. **Timing vs selection attribution yok.** Market timing mi, stock selection mı getiri üretiyor?
4. **Transaction cost attribution yok.** Brüt getiri ile net getiri arasındaki farkın analizi yok.

**Önerilen Çözüm:**
1. **Brinson Attribution:** Portföy vs benchmark getirisini allocation (sektör ağırlığı farkı), selection (sektör içi hisse seçimi), interaction (ikisinin etkileşimi) olarak ayır.
2. **Factor Attribution:** Carhart 4-factor (Market, Size, Value, Momentum) veya Fama-French 5-factor model ile alpha ve factor exposure'ları regression ile çıkar.
3. **Timing Attribution:** Portfolio beta'sının zaman içinde değişimini izle; timing skill'i ölç.
4. **Cost Attribution:** `Gross_Return - Net_Return = Transaction_Cost + Slippage + Market_Impact`. Her bileşeni raporla.

**Öncelik:** **Orta**  
**Mevcut Tasarıma Etkisi:** Bölüm 81'e attribution modülleri eklenir; raporlama formatı genişletilir.  
**Doğrulama Yöntemi:** Attribution toplamlarının toplam getiriyle tutarlılığı test edilir.

---

## 6. VERİ VE KAYNAK DOĞRULAMA EKSİKLİKLERİ

### 6.1. Corporate Action Detection — **KISMEN YETERLİ**

**İlgili Bölüm:** Bölüm 80A.4 (AK-07), EK-J.7

**Mevcut Durum:** Split ve dividend adjustment yeni eklenmiş; `close_split_adjusted` ve `close_unadjusted` ayrımı var.

**Eksik Olan:**
1. **Ticker change detection yok.** Şirket ticker'ını değiştirdiğinde (örn. FB → META, GOOG → GOOGL) eski ve yeni ticker'ların otomatik eşleştirilmesi yok.
2. **Merger/acquisition detection zayıf.** Şirket satın alındığında (cash veya stock deal) pozisyonun otomatik kapatılması ve proceeds'in işlenmesi detaylı değil.
3. **Spin-off detection yok.** Şirket bir bölümünü spin-off ettiğinde (örn. JNJ → KENVUE) maliyet basis'inin otomatik ayrıştırılması yok.
4. **Rights offering detection yok.** Bedelli sermaye artırımı gibi corporate action'lar tespit edilmiyor.
5. **Bankruptcy detection yok.** Chapter 7/11 filing tespit edilmiyor; pozisyon sıfır değere düşüyor ama sistem "pozisyon açık" diyebilir.

**Önerilen Çözüm:**
1. **Ticker Change Map:** `ticker_change_history` tablosu tut; eski ticker'dan yeni ticker'a otomatik geçiş.
2. **M&A Detection:** SEC 8-K filing'lerinden merger/acquisition tespit et; deal type (cash/stock/mixed) göre pozisyonu otomatik kapat.
3. **Spin-Off Cost Basis Allocation:** Spin-off ratio ve relative fair value'ye göre maliyet basis'i otomatik ayır.
4. **Rights Offering Adjustment:** Rights offering ratio ve subscription price'a göre pozisyon maliyetini ayarla.
5. **Bankruptcy Flag:** SEC 8-K item 1.03 (bankruptcy) filing'ini tespit et; pozisyonu `BANKRUPTCY_WRITEOFF` olarak işaretle.

**Öncelik:** **Yüksek**  
**Mevcut Tasarıma Etkisi:** Bölüm 80A.4'e corporate action detection modülleri eklenir.  
**Doğrulama Yöntemi:** 2015–2022 arasında ticker değişimi, merger, spin-off olan 100 hisse üzerinde detection accuracy'si ölçülür.

---

### 6.2. Veri Kaynağı Önceliklendirme — **KISMEN YETERLİ**

**İlgili Bölüm:** Bölüm 76.9

**Mevcut Durum:** `source_priority` alanı var; SEC filing > borsa verisi > veri sağlayıcı > haber.

**Eksik Olan:**
1. **Source disagreement resolution yok.** İki güvenilir kaynak çelişirse (örn. Bloomberg vs Refinitiv EPS tahmini) hangisinin seçileceği net değil.
2. **Source reliability scoring yok.** Her kaynağın historical accuracy'si izlenmiyor.
3. **Stale data detection zayıf.** "Veri 24 saatten eski" tespiti var ama "veri 1 saat eski ama piyasada önemli bir olay oldu" durumu ele alınmıyor.
4. **Data vendor outage detection yok.** Veri sağlayıcı kesintiye uğradığında sistem "veri yok" mu diyecek yoksa "eski veri" mi kullanacak?

**Önerilen Çözüm:**
1. **Source Disagreement Protocol:** İki kaynak arasında fark > %5 ise `SOURCE_CONFLICT` uyarısı ver; 24 saat içinde çözülmezse WAIT.
2. **Source Reliability Score:** Her kaynağın son 100 veri noktasında birincil kaynakla uyum oranını izle; `reliability_score < 0.90` olan kaynağı düşür.
3. **Event-Driven Freshness Check:** Piyasada önemli olay (earnings, Fed decision) olduğunda veri tazelik eşiğini 1 saatten 15 dakikaya düşür.
4. **Vendor Outage Detection:** Veri sağlayıcıdan 15 dakika boyunca veri gelmezse `VENDOR_OUTAGE` uyarısı ver; backup sağlayıcıya geç.

**Öncelik:** **Orta**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.9'a source reliability ve disagreement parametreleri eklenir.  
**Doğrulama Yöntemi:** 50 historical source disagreement örneği üzerinde resolution protocol'ün doğruluğu test edilir.

---

## 7. FORMÜL VE MATEMATİKSEL DOĞRULUK BULGULARI

### 7.1. Effective_RR_Net Formülünde TP_offset Çift Düşüm Riski — **ÇÖZÜLDÜ (Kısmi)**

**İlgili Bölüm:** Bölüm 79.2, EK-J.2 (F-10)

**Mevcut Durum:** `Effective_RR_Net = (Target_blended - Entry - c_round_trip) / ((Entry - Stop_active) + c_round_trip)`

**Tespit Edilen Sorun:**
- REV-C ile `Target_blended` tanımı düzeltildi; TP_offset artık paydan silinmiyor.
- Ancak `Target_blended = f_front × Target_effective + (1 - f_front) × Target_raw` formülünde `f_front` parametresi (0.25, 0.50, 1.0) keyfi.
- `f_front = 1.0` (muhafazakar) ile `f_front = 0.25` (agresif) arasında Effective_RR_Net %30 fark edebilir.

**Önerilen Çözüm:**
1. **f_front Parametresini Kalibre Et:** Historical backtest'te TP'ye ne sıklıkla ulaşıldığını ölç; `f_front = hit_rate` olarak ayarla.
2. **Sensitivity Analysis:** `f_front`'ün 0.1 adım artışlarıyla Effective_RR_Net üzerindeki etkisini raporla.

**Öncelik:** **Orta**  
**Mevcut Tasarıma Etkisi:** `EK-F`'e `FRONT_RUN_F_FRONT_CALIBRATION_METHOD` parametresi eklenir.  
**Doğrulama Yöntemi:** 200 historical trade üzerinde farklı `f_front` değerlerinin hit rate ile korelasyonu test edilir.

---

### 7.2. Profit Floor R_gain Hesabında Payda Sorunu — **ÇÖZÜLDÜ**

**İlgili Bölüm:** Bölüm 79A.2, EK-G.3

**Mevcut Durum:** `R_unit = max(P_entry - Stop_init, M × ATR_14_entry)`; `R_gain = (HWM - P_entry) / R_unit`

**Tespit Edilen Sorun:**
- `R_unit` çok küçükse (örn. çok sıkı stop), `R_gain` aşırı büyük olabilir.
- `R_unit <= 0` durumu ele alınmış (`max(r_unit, 1e-6)`) ama bu sadece sıfıra bölme hatasını önlüyor; ekonomik olarak anlamlı değil.

**Önerilen Çözüm:**
1. **Minimum R_unit Kısıtı:** `R_unit = max(R_unit, 0.02 × P_entry)` (en az %2 risk).
2. **R_gain Cap:** `R_gain = min(R_gain, 10.0)` (10R üstü kazançlar nadir; aşırı değerler outlier).

**Öncelik:** **Düşük**  
**Mevcut Tasarıma Etkisi:** `EK-F`'e `MIN_R_UNIT_PCT`, `MAX_R_GAIN` parametreleri eklenir.  
**Doğrulama Yöntemi:** 500 historical trade üzerinde R_unit ve R_gain dağılımı incelenir; outlier oranı ölçülür.

---

### 7.3. Rotation Engine'de Volatilite Ölçekleme Sorunu — **YETERSİZ**

**İlgili Bölüm:** Bölüm 86, EK-G.4a

**Mevcut Durum:** `tc_util = (sell_cost_pct / σ_i) + (buy_cost_pct / σ_j)`; volatilite ile normalize ediliyor.

**Tespit Edilen Sorun:**
- Düşük volatilite hisselerinde (örn. KO, σ = 0.01) `tc_util` aşırı büyük olabilir; bu, rotasyonu engeller.
- Yüksek volatilite hisselerinde (örn. TSLA, σ = 0.05) `tc_util` küçük olur; bu, gereksiz rotasyona yol açabilir.
- Volatilite rejim değişimlerinde (σ 0.02'den 0.04'e çıkarsa) `tc_util` yarıya iner; bu, rotasyon kararını etkiler.

**Önerilen Çözüm:**
1. **Volatility Floor:** `σ = max(σ, 0.015)` (minimum %1.5 volatilite varsayımı).
2. **Volatility Regime Adjustment:** Volatilite rejimi değiştiğinde `tc_util`'i yeniden normalize et.
3. **Alternative: Fixed Transaction Cost:** Volatilite ölçekleme yerine sabit transaction cost kullan; `tc_util = sell_cost_pct + buy_cost_pct`.

**Öncelik:** **Orta**  
**Mevcut Tasarıma Etkisi:** Bölüm 86.2'deki `tc_util` formülü değişmez ama `MIN_VOLATILITY_FLOOR = 0.015` eklenir.  
**Doğrulama Yöntemi:** 100 historical rotasyon kararında farklı volatilite seviyelerinin etkisi test edilir.

---

## 8. YAPAY ZEKA AJANLARININ GÖREV VE DENETİM EKSİKLİKLERİ

### 8.1. Tek Ajanlı Mimari — **KRİTİK RİSK**

**İlgili Bölüm:** Kapak, EK-K

**Mevcut Durum:** 7 ajanlı çapraz denetim mimarisinden tek ajanlı (Google/Gemini) mimariye geçiş.

**Tespit Edilen Sorun:**
1. **Tek nokta başarısızlığı riski.** Tek ajanın hallucination'ı, bias'ı veya hatası tespit edilemiyor.
2. **Çapraz denetim yok.** Eskiden 7 ajan birbirinin çıktısını doğruluyordu; artık bu mekanizma yok.
3. **Model diversity kaybı.** Farklı modellerin farklı güçlü yönleri var (örn. Gemini uzun bağlam, Claude kod, GPT genel); tek model bu çeşitliliği kaybediyor.

**Önerilen Çözüm:**
1. **Second Opinion Gate:** Kritik kararlar (BUY_CANDIDATE, EXIT) için ikinci bir bağımsız ajan çağrısı yap. Bu, "tek ajan + doğrulama" mimarisi.
2. **Deterministic Cross-Check:** Ajan çıktısındaki her sayısal veri için deterministik motorla otomatik doğrulama yap (bu zaten var ama güçlendirilmeli).
3. **Historical Accuracy Tracking:** Tek ajanın historical accuracy'sini izle; drift tespit edilirse model değiştir.

**Öncelik:** **Kritik**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.12'ye `SECOND_OPINION_GATE_REQUIRED` parametresi eklenir.  
**Doğrulama Yöntemi:** 100 historical kararda tek ajan vs çift ajan accuracy'si karşılaştırılır.

---

### 8.2. Ajan Bütçe Kısıtı — **KISMEN YETERLİ**

**İlgili Bölüm:** Bölüm 76.6

**Mevcut Durum:** `DAILY_LLM_BUDGET = $50`; risk analizi bu bütçeden bağımsız.

**Tespit Edilen Sorun:**
1. **$50/gün kısıtı yeterli mi?** 40–60 hisse evreninde her hisse için günlük analiz yapılıyorsa, bu bütçe hızlı tükenir.
2. **Bütçe aşımı önceliği:** `CLAUDE → DEEPSEEK → GEMINI → KIMI` sırası var ama bu öncelik neden bu şekilde?
3. **Kritik risk analizleri manuel onayla muaf** deniyor ama "kritik" tanımı belirsiz.

**Önerilen Çözüm:**
1. **Dinamik Bütçe:** Bütçe $50 yerine volatilite bazlı ayarla; VIX > 25 ise bütçe $100'e çıksın.
2. **Öncelik Rasyoneli:** Öncelik sırasını "hangi ajanın çıktısı daha kritik"e göre belirle; risk analizi her zaman öncelikli.
3. **Kritik Tanımı:** "Kritik" = Kill Switch tetikleyici, VaR aşımı, earnings gap; bunlar otomatik muaf.

**Öncelik:** **Orta**  
**Mevcut Tasarıma Etkisi:** Bölüm 76.6'ya `DYNAMIC_LLM_BUDGET_METHOD`, `CRITICAL_ANALYSIS_AUTO_EXEMPT` parametreleri eklenir.  
**Doğrulama Yöntemi:** 30 günlük bütçe kullanımı izlenir; bütçe aşımı sıklığı ölçülür.

---

## 9. ÖNERİLEN YENİ KONTROL MEKANİZMALARI

### 9.1. Factor-Neutral Benchmark

**Sorun:** Portföy performansı S&P 500 ile karşılaştırılıyor ama S&P 500'ün factor exposure'ları farklı olabilir.

**Çözüm:** Factor-neutral benchmark kullan; portföyün factor exposure'ları ile aynı factor exposure'larına sahip sentetik benchmark oluştur. Alpha, bu benchmark'a göre ölçülsün.

**Öncelik:** **Yüksek**

---

### 9.2. Regime-Aware Position Sizing

**Sorun:** Pozisyon boyutlandırma volatilite bazlı ama rejim bazlı değil.

**Çözüm:** CRISIS_STRESS rejiminde pozisyon boyutunu %50 azalt; RISK_ON rejiminde %25 artır. Bu, rejim bazlı risk yönetimi.

**Öncelik:** **Orta**

---

### 9.3. Short-Term Alpha Decay Monitor

**Sorun:** Sinyal üretildikten sonra alpha'nın ne kadar sürede decay ettiği izlenmiyor.

**Çözüm:** Sinyal üretildikten 1, 3, 5, 10 gün sonraki performansı izle; alpha decay eğrisini çıkar. Bu, sinyal kalitesinin ölçümü.

**Öncelik:** **Orta**

---

### 9.4. Contagion Risk Analysis

**Sorun:** Portföydeki hisselerin birbirine bulaşma riski (contagion) analiz edilmiyor.

**Çözüm:** Network analysis ile hisseler arası bulaşma ağacı çıkar; bir hisse çökerse hangi hisseler etkilenecek? Bu, stres testinin ötesinde bir analiz.

**Öncelik:** **Düşük**

---

## 10. DÜZELTİLMESİ VEYA YENİDEN TASARLANMASI GEREKEN MEVCUT KURALLAR

### 10.1. ARFEZ Score Ağırlıkları — **YENİDEN TASARIM**

**Mevcut:** 11 faktör, sabit ağırlıklar (Bölüm 78.1)

**Sorun:** Ağırlıkların dayanağı yok; rejim bazlı değişmiyor.

**Öneri:**
1. **Rej
