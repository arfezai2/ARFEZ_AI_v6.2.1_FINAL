## 1. Genel Teknik Değerlendirme

ARFEZ AI v7.0, finansal piyasaları analiz etmek, olasılık kalibrasyonu yapmak, risk kontrollü pozisyon yönetimi ve çıkış (SAT) kararları üretmek üzere tasarlanmış kapsamlı bir yapay zekâ destekli araştırma ve karar destek şartnamesidir.

Mimari felsefe olarak sistem doğru bir temel üzerine oturtulmuştur: LLM/yapay zekâ ajanları deterministik finansal ve matematiksel hesaplamaların yerine geçirilmemekte; yalnızca araştırma, kanıt çıkarımı, nitel yorumlama ve çapraz denetim görevlerini üstlenmektedir. Sayısal skorlama, değerleme, risk limitleri ve stop hesaplamaları deterministik kurallara bağlanmıştır. Ayrıca tek noktadan sürüm yönetimi (KISIM VI: Bölüm 74–87 + EK-F `config/thresholds.yaml` + EK-J/M), 8 adet değiştirilemez güvenlik kilidi (`LIVE_EXECUTION_ALLOWED: false`, `PHASE_1_CORE_ONLY: true`, vb.) ve belirsizlik/onay bekleyen eşikler için `null == OWNER_APPROVAL_PENDING -> LOCKED` (fallback sayı uydurmama) disiplini dokümantasyon olgunluğu açısından güçlüdür.

Bununla birlikte, bağımsız teknik denetim sonucunda sistemin **henüz gerçek operasyonel kullanıma hazır olmadığı** tespit edilmiştir. Şartname içinde ciddi **yönetişim kilitlenmeleri (10 açık karar / ODR-01..10)**, **temel değerleme ve sektör körlükleri** (banka/GYO/sigorta istisnalarının olmaması, EV→Equity köprüsünde azınlık payları/imtiyazlı hisselerin atlanması), **çoklu ajan denetiminde "yankı odası" (consensus bias) ve prompt/rol senkronizasyon kopuklukları**, **sayısal tutarsızlık kalıntıları** ve **eksik veri/anomali koruma boşlukları** mevcuttur.

---

## 2. Projenin Güçlü Yönleri

* **Deterministik Hesaplama vs. LLM Ayrımı:** Ajanların sayısal hesaplama yapmasının ve risk kapılarını aşmasının kesin olarak yasaklanması (Bölüm 74 İlke 5, Bölüm 87.2), LLM kaynaklı aritmetik halüsinasyonları yapısal olarak sınırlar.


* **Kanonik Tekilleştirme ve Sürüm Hijyeni:** Önceki sürümlerdeki (v3.0–v6.2) çelişkili ağırlık tabloları (`W-2026-11-B` tek aktif), mükerrer karar akışları (Bölüm 77 14-adım AL ve Bölüm 77A 10-adım SAT) ve çift Kill Switch makineleri (Bölüm 80 5-durumlu histerezisli makine) tek kanonik kaynağa indirgenmiştir.


* **Point-in-Time (PIT) ve Hayatta Kalma Yanlılığı (Survivorship Bias) Disiplini:** `asof_date` ile `available_at` alanlarının ayrıştırılması ve tüm backtest/karar akışlarında `available_at <= decision_time` filtresinin zorunlu tutulması (Bölüm 76.9), ileriye bakma (look-ahead) yanlılığını engellemek için sağlam bir temel sunar.


* **Çift Sayım (Double Counting) Önlemleri:** DCF değerlemesinde Hisse Bazlı Ödemelerin (SBC) FCFF'ye geri eklenmemesi ve terminal yılda ekstra seyrelme uygulanmaması (Bölüm 78.4); ayrıca pozisyon boyutlandırmada (`Q_planned`, `Q_gap`) round-trip maliyetlerin tek sefer düşülmesi (Bölüm 79.2) finansal mühendislik açısından doğrudur.


* **Kademeli ve İstatistiksel Güven Kalibrasyonu:** Tek bir "güven" puanı yerine `direction_probability`, `return_event_probability` ve `class_probability` şeklinde üç ayrı olasılık tanımlanması (Bölüm 76.3) ve havuz bazlı Isotonic Regression kalibrasyonu (Bölüm 76.2) profesyonel nicel standartlarla uyumludur.


* **Taraflar Ayrı Prensibi ve Histerezisli Kill Switch:** Portföy düzeyindeki Kill Switch (Bölüm 80) ile hisse düzeyindeki SAT motorunun (Bölüm 77A) birbirini baskılamadan paralel çalışması ve takvim günü değişimiyle kilidin otomatik sıfırlanmasının yasaklanması sermaye koruma açısından güçlüdür.



---

## 3. Kapsam Bazlı Denetim Bulguları (A–G)

### A. Finansal Analiz Yeterliliği — **KISMEN YETERLİ**

* **Bulgu A1 (İlgili Bölüm: Bölüm 78.3 & 78.4):**
* **Mevcut Durum:** Tüm temel oranlar GICS sektör medyanına göre normalize edilmekte, negatif EPS/FCF durumunda `EV/Sales` yedeğine geçilmekte ve DCF için FCFF / WACC kullanılmaktadır.


* **Tespit Edilen Sorun:**
1. **Finansal Kuruluşlar ve GYO'lar İçin Metodoloji Körlüğü:** Bankalar, sigorta şirketleri ve GYO'lar (REIT) için `EV/EBITDA`, `EV/Sales` ve klasik `FCFF` değerlemesi finansal olarak anlamsızdır (borç bankalar için hammadde niteliğindedir, FCF tanımsızdır). Şartnamede GICS Finans (40) ve Gayrimenkul (60) sektörleri için `P/TBV` (Fiyat/Maddi Defter Değeri), `ROE - Cost of Equity` (Excess Return) veya `FFO/AFFO` istisnası yoktur.


2. **Eksik EV → Equity Köprüsü Kalemleri:** Bölüm 78.4'te `Equity Value = EV - Total Debt + Cash & Short-Term Investments` formülü tanımlanmıştır. İmtiyazlı hisseler (Preferred Stock), azınlık payları (Minority Interest) ve faaliyet dışı varlıklar (Non-operating assets) denklemden çıkarılmıştır (eski Bölüm 68.3'te yer almasına rağmen KISIM VI'ya eksik taşınmıştır).


3. **Terminal Değer Hakimiyeti Kontrolü Eksikliği:** KISIM VI'da DCF terminal değerinin toplam EV içindeki payının aşırı yükselmesi (ör. > %75–80) veya `WACC - g` farkının çok daralması durumunda otomatik güven cezası veya uyarı kuralı tanımlanmamıştır.




* **Sorunun Oluşturabileceği Risk:** Banka veya holding analizlerinde sistematik olarak hatalı değerleme skoru (`S_val`) üretilmesi; terminal büyüme varsayımına aşırı duyarlı hisselerde yapay yüksek güvenlik marjı hesaplanması.
* **Önerilen Çözüm:** Bölüm 78.3 ve 78.4'e GICS Sektör 40 (Finans) için `P/B` + `ROE` modeli, Sektör 60 (GYO) için `P/FFO` modeli eklenmeli; EV → Equity köprüsü `EV - Total Debt - Preferred Stock - Minority Interest + Cash & ST Investments` olarak güncellenmelidir.
* **Öncelik:** Yüksek | **Mevcut Tasarıma Etkisi:** Bölüm 78.3/78.4 güncellenir, ağırlık tablosu (`W-2026-11-B`) bozulmaz. | **Doğrulama:** JPM, PLD ve AAPL gibi farklı sektör hisselerinde deterministik `S_val` ve `S_fund` birim testleri.



---

### B. Veri ve Kaynak Güvenilirliği — **KISMEN YETERLİ**

* **Bulgu B1 (İlgili Bölüm: Bölüm 76.7.1, 76.9, 80A.4, EK-J.7, EK-M ODR-07 & ODR-08):**
* **Mevcut Durum:** PIT için `available_at <= decision_time` zorunludur. Veri anomali koruması (`Data Sanity Guard`) için `|r_1d| >= 0.35 OR |z_mad60| >= 6.0` ve split/özel temettü ön-filtresi tasarlanmıştır.


* **Tespit Edilen Sorun:**
1. **Kilitli Veri Anomali Eşikleri:** `Data Sanity Guard` kapsamındaki sayısal eşikler (`DAILY_JUMP_PCT_THRESHOLD`, `DAILY_JUMP_SIGMA_THRESHOLD`, `ROBUST_SIGMA_FLOOR`, `QUARANTINE_ESCALATION_DAYS`) EK-F taslağında `null` (OWNER_DECISION_REQUIRED / ODR-08) durumundadır. Onaylanmadığı sürece istatistiksel anomali tespiti pasiftir.


2. **Evren ve Portföy Mutabakat Açığı (ODR-07):** Aktif izleme listesindeki hisse sayısı belgelerde 41/42/45/46 olarak çelişmekte; $5 altı hisseler (`ACHR`, `TE`), ETF'ler (`GLD`, `EMXC`) ve NWR şirketleri çekirdek evrenden kesin olarak ayrıştırılmamıştır.


3. **Çoklu Kaynak Çelişki Çözüm Protokolünün Eksikliği:** KISIM VI'da iki birincil veri sağlayıcısı (ör. fiyat veya bilanço kalemi) arasında fark çıktığında hangi kaynağın seçileceğine dair deterministik öncelik hiyerarşisi tanımlı değildir (eski Bölüm 36.3 KISIM VI'ya taşınmamıştır).




* **Sorunun Oluşturabileceği Risk:** Düzeltilmemiş bölünme (split) veya sağlayıcı veri hatası nedeniyle yanlış Hard Stop tetiklenmesi ya da bozuk verinin `R_60` medyan/MAD penceresini kirletmesi.
* **Önerilen Çözüm:** ODR-07 ve ODR-08 eşikleri acilen onaylanmalı; KISIM VI Bölüm 76.9'a birincil/ikincil veri kaynağı uyuşmazlık çözümü (ör. %0.5 üzeri fiyat farkında `CONFLICT` etiketi ve `WAIT("DATA_QUALITY")`) eklenmelidir.
* **Öncelik:** Kritik | **Mevcut Tasarıma Etkisi:** Bölüm 76.9 ve EK-F `data_quality:` bloğuna kural eklenir. | **Doğrulama:** Sentetik split glitch, özel temettü ve iki kaynak arası %2 fiyat sapması senaryo testleri.



---

### C. Risk Yönetimi — **KISMEN YETERLİ**

* **Bulgu C1 (İlgili Bölüm: Bölüm 76.4, 76.8, 76.11.6, 78A.8, 80, EK-M ODR-03 & ODR-04):**
* **Mevcut Durum:** Tarihsel VaR (%95 < %2.5, %99 < %4.0), sektör (<%25), faktör (<%30) ve korelasyon (>0.75) kapıları tanımlıdır. Portföy düzeyinde 5 durumlu Kill Switch (Bölüm 80) ve hisse düzeyinde SAT motoru (Bölüm 77A) mevcuttur.


* **Tespit Edilen Sorun:**
1. **Faz-1'de SAT Motorunun %38'inin Kör Çalışması:** `PHASE_1_CORE_ONLY: true` iken `S_Volume/Inst` (%22) ve `S_Valuation` (%16) kapalıdır. Kalan 3 motor (`S_Trend`, `S_Momentum`, `S_Regime`) 0.62 paydasıyla yeniden ağırlıklandırılmaktadır. Bu durum, kurumsal dağıtım günlerini (Distribution Days) ve aşırı değerleme şişkinliğini Faz-1'de tamamen devre dışı bırakır.


2. **Korelasyon Rejim Kayması (Correlation Breakdown) Eksikliği:** Bölüm 76.4 korelasyon eşiğini `0.75` olarak sabit tutmaktadır. Kriz dönemlerinde (`CRISIS_STRESS` / `RISK_OFF`) hisse korelasyonları hızla 1.0'a yakınsar; sistemde stres dönemi korelasyon matrisi (Stressed Correlation / Conditional Tail Correlation) veya dinamik eşik daraltması yoktur.


3. **Kaldıraçlı / Türev ve Kur/Faiz Duyarlılık Stres Testi Eksikliği:** KISIM VI'da şirket bazlı borç/faiz şoku (+200 bps faiz artışının Interest Coverage ve WACC'a etkisi) veya BIST/uluslararası geçiş öncesi USD bazlı kur şoku stres testi aktif akışa bağlı değildir.
4. **Açık Risk Parametreleri (ODR-03 & ODR-04):** `crowding_score` çarpanı reddedilip `null` bırakılmıştır; `TRIM_25` 5 günlük kümülatif sessiz likidasyon koruması (`<= 2 olay VE <= %50`) henüz onaylanmamıştır.




* **Sorunun Oluşturabileceği Risk:** Yavaş ve istikrarlı düşüşlerde (günlük zarar -%2'yi hiç aşmadan 15 günde -%11 düşüş) Kill Switch L1/L2 tetiklenmeden önce aşırı sermaye erimesi; birbirini takip eden `TRIM_25` sinyalleriyle pozisyonun sessizce eritilmesi.
* **Önerilen Çözüm:** ODR-04 (5 günlük kümülatif TRIM_25 tavanı) onaylanmalı; `RISK_OFF` ve `CRISIS_STRESS` rejimlerinde portföy korelasyon tavanı otomatik olarak `0.75`ten `0.60`a çekilmelidir.
* **Öncelik:** Yüksek | **Mevcut Tasarıma Etkisi:** Bölüm 76.4 ve Bölüm 80.4 rejim override tablosuna korelasyon sıkılaştırması eklenir. | **Doğrulama:** 2020 Mart ve 2022 ayı piyasası tarihsel simülasyon stres testleri.



---

### D. Analiz ve Karar Mekanizması — **KISMEN YETERLİ**

* **Bulgu D1 (İlgili Bölüm: Bölüm 12, 76.2, 76.3, 77 Adım 7–13, 77A Adım 9, EK-M ODR-02, ODR-05, ODR-06):**
* **Mevcut Durum:** Tek baskın senaryo (P50 + P10–P90 bandı) kuralı uygulanmakta; 3 ayrı kalibre edilmiş Confidence eşiği (`DIR < 60`, `RET < 55`, `CLS < 65`) altında zorunlu `WAIT` üretilmektedir.


* **Tespit Edilen Sorun:**
1. **Paper Trading Geçiş Kapısının Kilitli Olması (ODR-02):** `PaperTradingGate` için önerilen `Q_signal` (LCB95 >= 0.65) ve `Execution Fidelity` (`EF_MIN`) eşikleri `null` durumundadır. Ayrıca mevcut prototipteki (`EK-G.4b`) `can_unlock_live()` fonksiyonu yalnızca salt-okunur kontrol yapmakta, kalıcı veritabanı durumunu mühürlememektedir.


2. **±3 Puan Histerezis Kuralının Eksikliği (ODR-06):** Bölüm 77A Adım 9'da tanımlanan `Exit_Risk_Score` ±3 puan histerezis bandı, `PositionState` şemasında `last_exit_risk_score` ve `active_score_band` alanları bulunmadığı için aktif olarak çalışmamaktadır. Eşik sınırında (ör. 64 ↔ 66) gidip gelen skorlar gereksiz işlem (whipsaw) üretebilir.


3. **İptal Koşulu (Invalidation Trigger) ve Beklenen Değer (EV) Çelişkisi:** Bölüm 12 ve Bölüm 61.9'da kullanıcıya yalnızca P50 medyan hedef gösterilmektedir. Çarpık (skewed) dağılımlarda P50 pozitifken P10 kuyruk kaybı çok derin olabilir; nihai karar çıktısında `Expected Value (EV)` ile `P50` arasındaki sapma belirli bir eşiği aştığında uyarı veya `WAIT` üreten bir kontrol yoktur.




* **Sorunun Oluşturabileceği Risk:** Eşik sınırındaki osilasyonlarda aşırı işlem maliyeti; çarpık negatif kuyruk riski taşıyan hisselerde medyan hedefe bakılarak hatalı `BUY_CANDIDATE` üretilmesi.
* **Önerilen Çözüm:** ODR-06 (`PositionState` 36 alan + aşağı yönlü ±3 histerezis) onaylanmalı; Bölüm 77 Adım 7'ye `EV = 0.25*P10 + 0.50*P50 + 0.25*P90` (veya tam dağılım integrali) kontrolü eklenerek `P50 > Entry` olsa bile `EV_net <= c_round_trip` ise `WAIT("NEGATIVE_EXPECTED_VALUE")` üretilmelidir.
* **Öncelik:** Yüksek | **Mevcut Tasarıma Etkisi:** Bölüm 77 Adım 7 ve 10'a ek kontrol eklenir. | **Doğrulama:** Pozitif medyanlı ancak ağır sol kuyruklu (skewed) sentetik getiri dağılımı testi.



---

### E. Yapay Zekâ Ajanlarının Kontrol Yeterliliği — **YETERSİZ**

* **Bulgu E1 (İlgili Bölüm: Bölüm 50, 55, 76.6, 87.2, 87.3, EK-J.10, EK-K, EK-M ODR-10):**
* **Mevcut Durum:** Sistemde KIMI (%40 bütçe — araştırma), GEMINI (%30 — makro/sektör), DEEPSEEK (%20 — nicel doğrulama) ve CLAUDE (%10 — mimari/eleştirel denetim) rolleri tanımlanmıştır. Dış belgeler güvenilmeyen içerik kabul edilmekte ve şema/kanıt (`evidence[]`) zorunluluğu bulunmaktadır.


* **Tespit Edilen Sorun:**
1. **Çoklu Ajan vs. Tek Ajan Mimari Çelişkisi (ODR-10):** v7.0 ana metni ve EK-K, dokümantasyon konsolidasyonunun "tek yetkili sentez ajanı Google/Gemini" tarafından yapıldığını belirtirken, Bölüm 76.6 ve 87.2 hâlâ 4 ajanlı (`KIMI, GEMINI, DEEPSEEK, CLAUDE`) bütçe ve görev dağılımını aktif kural olarak tutmaktadır. Üstelik depodaki 8 ajan prompt dosyası (`*_PROMPT.md`) hâlâ eski v6.2.1 sürümünde kalmıştır.


2. **"Yankı Odası" (Consensus Bias / Sycophancy) ve Çapraz Denetim Zaafı:** Bölüm 50.1/50.2 bir ajanın diğerini onaylamasının doğrulama sayılmayacağını söylese de, ajanların birbirini nasıl denetleyeceğine dair **yapılandırılmış bir karşı-tez (Adversarial / Red-Team) protokolü** KISIM VI'da yoktur. Bir ajan (ör. KIMI) hatalı bir haber yorumu ürettiğinde, sonraki ajanlar aynı bağlamı devraldığı için anchoring (çıpalama) yanlılığına düşebilir.
3. **Bütçe Kesinti Sırasının Denetim Kalitesini Yok Etmesi:** Bölüm 76.6'ya göre günlük $50 LLM bütçesi dolmaya yaklaştığında ilk kapatılan ajan **CLAUDE (Mimari/Eleştirel Denetim — %10 bütçe)**, ikincisi **DEEPSEEK (Nicel Doğrulama — %20 bütçe)** olmaktadır. Yani sistem tam da yoğun haber/volatilite günlerinde bütçe tükendiğinde **önce denetçi ve doğrulayıcı ajanları kapatıp**, denetimsiz araştırma ajanını (KIMI) açık bırakmaktadır!


4. **Kaynak Uydurma (Citation Hallucination) Kontrolünün Yüzeyselliği:** Bölüm 87.3'te `evidence[]` dizisinin boş olmaması zorunludur, ancak ajanın verdiği `source` URL'sinin veya SEC belge referansının gerçekten o metni içerip içermediğini doğrulayan deterministik bir metin eşleşme (substring/hash grounding) kapısı tanımlanmamıştır.




* **Sorunun Oluşturabileceği Risk:** Yoğun piyasa günlerinde denetçi ajanların devre dışı kalmasıyla denetimsiz sinyallerin karar motoruna sızması; ajanların var olmayan veya yanlış yorumlanmış kaynaklarla `evidence[]` alanını doldurarak şema kapısını aşması.
* **Önerilen Çözüm:**
* Bütçe kesinti sırası tersine çevrilmelidir: Önce geniş keşif/araştırma çağrıları kısıtlanmalı, denetim ve doğrulama bütçesi korunmalıdır.
* Ajanlar arası bilgi izolasyonu (Blind Evaluation) uygulanmalıdır: İlk analiz ajanı ile eleştirel denetim ajanı birbirinin skor/yön tahminini görmeden bağımsız kanıt üretmeli, yalnızca Orchestrator farkları karşılaştırmalıdır.
* `evidence[]` doğrulaması için alıntılanan metin parçasının kaynak dokümanda birebir bulunması (exact/fuzzy span check) zorunlu tutulmalıdır.


* **Öncelik:** Kritik | **Mevcut Tasarıma Etkisi:** Bölüm 76.6 ve Bölüm 87.2/87.3 güncellenir. | **Doğrulama:** Kasıtlı olarak hatalı/uydurma kaynak enjekte edilen ajan çıktı testleri ve bütçe tükenme simülasyonu.



---

### F. Formüller ve Matematiksel Doğruluk — **KISMEN YETERLİ**

* **Bulgu F1 (İlgili Bölüm: Bölüm 77A JSON, 78.2, 78A.5, 79.1, 79.2, 86.1, EK-G.3, EK-O):**
* **Mevcut Durum:** EK-O.3 ile 17 formül (`F-01..F-17`) tekilleştirilmiş, split ve temettü birim ölçekleri ($T_0 \to T+k$) ve `Effective_RR_Net` çift düşüm hatası düzeltilmiştir.


* **Tespit Edilen Sorun:**
1. **Örnek Veri / Doküman İçi Matematik Tutarsızlığı:** Bölüm 77A JSON örneğinde `drawdown_from_peak_pct` alanı `-5.80` yazılmış, ancak doğrudan formül `(94.20 - 100.10) / 100.10 * 100 = -5.8941% (-5.89)` sonucunu vermektedir.


2. **Sermaye Rotasyonu Fayda Formülünde Boyut ve Ölçek Uyumsuzluğu (Bölüm 86.1):**

$$U_i = \frac{p_{cont,i} \cdot E[R_{rem,i}] - (1 - p_{cont,i}) \cdot L_{stop,i}}{\sigma_i} \cdot Q_i$$



Burada $E[R_{rem,i}]$ hedefe kalan getiri yüzdesi (ör. 20 günlük veya 1 yıllık ufuk), $L_{stop,i}$ stop mesafesi yüzdesi, $\sigma_i = ATR_{14}/C_t$ ise **günlük** volatilitedir. Beklenen getirinin zaman ufku (ör. 20 gün vs 252 gün) normalize edilmeden günlük ATR ile bölünmesi, uzun vadeli hedefi olan hisselerin $U_j$ skorunu yapay olarak şişirir. Ayrıca $p_{cont,i} = 1 - Exit\_Risk\_Score_i / 100$ doğrusal yaklaşımı kalibre edilmiş bir olasılık değildir.


3. **Sıfıra Bölme ve Uç Değer Sınır Durumları:** Bölüm 78.2'de `S_RSI = clip((RSI(14) - 50) / 30, -1, +1)` tanımlanırken güçlü yükseliş trendinde RSI > 70 için `+0.7` tavanı getirilmiştir; ancak RSI = 71 iken `(71-50)/30 = 0.70`, RSI = 85 iken `(85-50)/30 = 1.16 -> 0.70` olurken RSI = 68 iken `(68-50)/30 = 0.60`'tır — bu süreksiz değildir ancak momentumun aşırı alım bölgesinde (RSI 85) Nötr-Pozitif (RSI 68) ile neredeyse aynı puanlanması trend tükenmesini (exhaustion) gizler.


4. **Prototip Kodda Gömülü Magic Number'lar (AK-05):** `EK-G.3` ve `EK-G.4c` prototiplerinde `target_price` eksikse `close * 1.15`, `atr14` eksikse `0.015 * close`, `adv_20` eksikse `50_000_000` gibi sahte varsayılan sabitler gömülü kalmıştır.




* **Sorunun Oluşturabileceği Risk:** Eksik veri durumunda sahte sabitlerle pozisyon açılması; sermaye rotasyonunda zaman ufku uyumsuzluğu nedeniyle yanlış hisseye geçiş yapılması.
* **Önerilen Çözüm:** Bölüm 86.1'deki $E[R_{rem,i}]$ ve $E[R_{target,j}]$ terimleri ortak bir standart ufka (ör. 20 işlem günü beklenen getirisi veya $\sigma_i \cdot \sqrt{T}$) normalize edilmeli; prototipteki tüm sahte varsayılan sabitler kaldırılarak eksik veride kesin `WAIT("DATA_MISSING")` döndürülmelidir.
* **Öncelik:** Yüksek | **Mevcut Tasarıma Etkisi:** Bölüm 86.1 formülü ve EK-G prototipleri güncellenir. | **Doğrulama:** Farklı vade hedeflerine sahip iki hissenin `U_i / U_j` karşılaştırma testi ve `None` girdili sınır testleri.



---

### G. Kontrol, Denetim ve Hata Önleme — **YETERSİZ**

* **Bulgu G1 (İlgili Bölüm: Bölüm 76.11.0, 80A.1, 85.1, EK-E, EK-G, EK-J.1, EK-M ODR-01):**
* **Mevcut Durum:** 40 adet kabul testi senaryosu (`EK-O.2`) ve `audit_trail_sat` için 34 zorunlu alan (`EK-F`) tanımlanmıştır.


* **Tespit Edilen Sorun:**
1. **Şema Parçalanması (Schema Fragmentation):** Aynı domain nesnesi için şartnamede farklı alan sayıları mevcuttur: `PositionState` için Bölüm 80A.1'de 33 alan, EK-G.2'de 24 kolon, EK-J.5'te 36 alan; `SatDecision` için 77A JSON'da 29 alan, EK-G.3'te 23 alan, EK-J.5'te 31 alan; `SatAuditEvent` için EK-F'de 34 alan, EK-G.4c prototipinde yalnızca 5 alan bulunmaktadır.


2. **Zayıf Yetkilendirme ve Denetim İzi Prototipleri:** Referans koddaki yetkilendirme kontrolü yalnızca `len(signature) >= 16` kontrolü yapmaktadır (AK-01'de Ed25519 + RFC 8785 JCS + 2/3 quorum tasarlanmış ancak henüz sahip onayı beklemektedir). Audit trail prototipi ise hash-zincirli append-only yapıya sahip değildir.


3. **Eksik Veri ile Hatalı Verinin Ayrıştırılması:** `quality_status` alanında `VALID/DELAYED/STALE/MISSING/CONFLICT/INVALID` etiketleri tanımlıdır; ancak karar motorunda `MISSING` (veri henüz yayınlanmadı) ile `INVALID/CONFLICT` (veri bozuk veya çelişkili) durumlarının oluşturduğu risk eskalasyonu farklılaştırılmamıştır (ikisi de basitçe `WAIT("DATA_QUALITY")` üretir). Oysa açık pozisyon varken bir hissenin verisinin `CONFLICT` veya `INVALID` olması, pozisyon riskini artıran aktif bir uyarı (`SAT_DATA_WARNING`) ve manuel inceleme tetiklemelidir.




* **Sorunun Oluşturabileceği Risk:** Farklı modüllerin aynı pozisyon kaydını okurken alan eksikliği nedeniyle sessizce yanlış varsayılanlara düşmesi; denetim izinin geriye dönük değiştirilebilmesi.
* **Önerilen Çözüm:** ODR-01 (Ed25519 + JCS + Quorum) ve ODR-06 (36/31/34 kanonik şema) onaylanmalı; açık pozisyon varken `INVALID/CONFLICT` veri tespit edildiğinde yeni alımı durdurmanın ötesinde `SAT_DATA_WARNING` ile pozisyon izleme sıklığı artırılmalıdır.
* **Öncelik:** Kritik | **Mevcut Tasarıma Etkisi:** Bölüm 77 Adım 3, 77A Adım 2 ve EK-F şemaları tekilleştirilir. | **Doğrulama:** Şema sözleşme testleri (36/31/34 alan tamlığı) ve `INVALID` vs `MISSING` veri enjeksiyon testleri.



---

## 4. Özellikle Aranan Eksikliklere Doğrudan Yanıtlar

1. **Projede hiç düşünülmemiş kritik kontrol mekanizmaları:**
* **Ajan Bilgi İzolasyonu (Blind Cross-Check):** Ajanların birbirinin skor ve yön tahminini görmeden bağımsız kanıt üretmesi.


* **Kanıt Metin Eşleşme Kilidi (Citation Span Grounding):** Ajanın `evidence[]` içinde sunduğu alıntının kaynak belgede gerçekte var olduğunun deterministik doğrulaması.
* **Dağılım Çarpıklık / Beklenen Değer (EV) Kapısı:** P50 pozitifken P10 kuyruk kaybının P50 kazancını sıfırladığı durumlarda `WAIT` üreten kontrol.
* **Finansal ve GYO Sektörleri İçin Alternatif Değerleme Motoru:** Banka/sigorta (`P/TBV`, `ROE`) ve GYO (`P/FFO`) için ayrı değerleme akışı.
* **Kurumsal Aksiyon (Split/Temettü) Sonrası Açık Pozisyon Stop/Target Uyarlama Kapısı:** AL motoru girişinde kaydedilen `Stop_AL` ve `Target_raw` değerlerinin pozisyon açıkken gerçekleşen hisse bölünmesi (split) sonrası otomatik ölçeklenmesi (EK-J.2'de yalnızca PaperTradingGate için tanımlanmış, aktif `PositionState` stop/target güncellemesi için KISIM VI'da unutulmuştur!).


2. **Mevcut kontrollerden yetersiz olanlar:**
* Günlük LLM bütçe kesinti sırası (önce denetçi ajan CLAUDE'u kapatması).


* Sabit `0.75` portföy korelasyon tavanı (kriz rejiminde sıkılaşmaması).


* `MISSING` ile `INVALID/CONFLICT` veri hatalarının açık pozisyonlar için aynı şekilde ele alınması.
* Terminal değer ağırlığı kontrolsüz DCF skoru (`S_val`).


3. **Yanlış sonuç üretebilecek hesaplamalar:**
* Banka, sigorta ve GYO şirketlerinde `EV/EBITDA`, `EV/Sales` ve `FCFF` kullanımı.


* EV → Equity köprüsünde imtiyazlı hisse ve azınlık paylarının düşülmemesi.


* Bölüm 86.1 sermaye rotasyonunda zaman ufku normalize edilmemiş getirinin günlük ATR'ye bölünmesi.


* Aktif pozisyon açıkken gerçekleşen hisse bölünmesinde (split) `Stop_AL` ve `Target_raw` değerlerinin bölünme oranına göre güncellenmemesi (yanlış Hard Stop tetiklenmesine yol açar).
* Prototipteki `target_price = close * 1.15` ve `atr14 = 0.015 * close` sahte varsayımları.




4. **Gözden kaçırılmış riskler:**
* **Yavaş Kanama (Slow Bleed) Riski:** Günlük zarar hiçbir gün -%2'ye ulaşmadan, üst üste -%1'lik düşüşlerle portföyün %7–8 erimesi durumunda `DAILY_LOSS_L1` (-%2) ve `MAX_DRAWDOWN_L1` (-%8) eşiklerinin geç tetiklenmesi.


* **Split-Induced False Hard Stop Riski:** Pozisyon açıkken 4:1 split gerçekleştiğinde fiyatın 100$'dan 25$'a düşmesiyle eski 90$'lık `Stop_AL` seviyesinin anında Hard Stop tetiklemesi.
* **Bütçe Tükenmesi Kaynaklı Denetimsizlik Riski:** Volatil günlerde denetçi ajanların ilk devre dışı kalması.




5. **Eksik finansal analiz yöntemleri:**
* Banka/Finans sektörü için `P/TBV` ve `Excess Return (ROE - Ke)` değerlemesi.
* GYO sektörü için `FFO / AFFO` değerlemesi.
* Tahakkuk kalitesi (Accrual Ratio / Sloan Ratio) ve Nakit Dönüşüm Oranı (`OCF / Net Income`) kontrolü (kâr kalitesini doğrulamak için).
* WACC / Terminal Büyüme duyarlılık matrisi ve terminal değer ağırlık sınırı.


6. **Eklenmesi gereken veri doğrulama yöntemleri:**
* Çoklu kaynak fiyat/bilanço mutabakat eşiği (>%0.5 sapmada `CONFLICT`).
* Kurumsal aksiyon (split/temettü) olayının aktif `PositionState` stop ve hedef fiyatlarına atomik uygulanma doğrulaması.
* Ajan çıktılarında `evidence[]` alıntı-kaynak metin eşleşme doğrulaması.


7. **Yeniden düzenlenmesi gereken ajan görevleri:**
* KIMI/GEMINI/DEEPSEEK/CLAUDE 4-ajan mimarisi ile EK-K'deki tek ajanlı Google/Gemini sentez modeli arasındaki çelişki giderilmeli (ODR-10).


* CLAUDE (Eleştirel Denetim) ve DEEPSEEK (Nicel Doğrulama) ajanları bütçe kesintisinde en sona alınmalı ve birbirinden izole (blind) çalıştırılmalıdır.




8. **Nihai kararın güvenilirliğini artırmak için yapılması gerekenler:**
* Bekleyen 10 açık kararın (`ODR-01..ODR-10`) onaylanarak `null` eşiklerin kilitli taslak olmaktan çıkarılması.


* Nihai karar çıktısına `Expected Value (EV)` ve "Sinyal Geçersizlik Koşulu (Invalidation Level)" alanlarının zorunlu olarak eklenmesi.
* `PositionState` (36 alan), `SatDecision` (31 alan) ve `SatAuditEvent` (34 alan) şemalarının tekilleştirilmesi.




9. **Birbiriyle çakışan veya gereksiz tekrar oluşturan kontroller:**
* **Tekilleştirme Çakışmaları:** KISIM I–V (Bölüm 0–73) ve EK-A..D'nin 300.000+ tokenlık tek bir master dosyada KISIM VI ile birlikte tutulması, hem insan okuyucular hem de LLM ajanları için bağlam kirliliği ve eski kuralları yanlışlıkla okuma riski (context pollution) yaratmaktadır.


* **Effective_RR_Net Çift Kullanımı:** Hem yeni alım giriş kapısında (Bölüm 79.2) hem de açık pozisyon telemetrisinde (Bölüm 77A/86) aynı isimle kullanılması kavram karışıklığına yol açmaktadır (AK-05'te `Entry_RR_Net` ve `Forward_RR_Net` olarak ayrılması önerilmiş, ancak henüz onaylanmamıştır).




10. **ARFEZ AI'ın profesyonel bir finansal analiz ve karar destek sistemi olabilmesi için gerekenler:**
* Tarihsel izlerin (`KISIM I–V`) aktif şartnameden fiziksel olarak ayrıştırılması, 10 açık yönetişim kararının (`ODR-01..10`) imzalanması, finansal/GYO sektör değerleme körlüklerinin giderilmesi ve ajan çapraz denetim mekanizmasının bağımsız/izole hale getirilmesi.





---

## 5. Önerilen Yeni Kontrol Mekanizmaları

Aşağıdaki öneriler mevcut ARFEZ AI mimarisine (KISIM VI + EK-F) uyumludur ve mevcut kurallarla olan ilişkileri belirtilmiştir:

1. **KURAL-YENİ-01: Aktif Pozisyon Kurumsal Aksiyon (Split/Temettü) Stop & Target Ölçekleme Kilidi**
* **Hedef:** Bölüm 77A Adım 2 (Veri Tazelik Kapısı) ve Bölüm 80A.1 (`PositionState`).
* **Talimat:** Pozisyon açılış tarihinden (`entry_date`) sonra gerçekleşen her doğrulanmış hisse bölünmesi ($S_t \neq 1$) için `stop_active`, `stop_al`, `target_price` ve `high_water_mark` değerleri $1 / S_t$ oranıyla çarpılarak atomik güncellenir. Güncelleme tamamlanmadan Hard Stop değerlendirmesi yapılamaz.
* **Mevcut Kural Etkisi:** Mevcut kuralla çelişmez; EK-J.2'deki split ölçekleme mantığını aktif pozisyon yönetimine genişletir.


2. **KURAL-YENİ-02: Dağılım Çarpıklığı ve Beklenen Değer (EV) Kapısı**
* **Hedef:** Bölüm 77 Adım 7 & Adım 10.
* **Talimat:** Tahmin motoru `P10`, `P50`, `P90` ürettikten sonra maliyet sonrası beklenen değer hesaplanır: $EV_{\text{net}} = (0.25 \cdot P_{10} + 0.50 \cdot P_{50} + 0.25 \cdot P_{90}) - \text{Entry} - c_{\text{round\_trip}}$. $P_{50}$ maliyeti aşsa dahi $EV_{\text{net}} \le \text{MIN\_EDGE\_SAFETY\_MARGIN}$ ise karar `WAIT("NEGATIVE_SKEW_EV_INSUFFICIENT")` olarak engellenir.
* **Mevcut Kural Etkisi:** Bölüm 12 (Tek Baskın Senaryo) ile uyumludur; kullanıcı çıktısını değiştirmez, yalnızca iç risk filtresini güçlendirir.


3. **KURAL-YENİ-03: Kör Çapraz Denetim ve Kanıt Eşleşme (Span Grounding) Protokolü**
* **Hedef:** Bölüm 87.2 ve Bölüm 87.3.
* **Talimat:** Araştırma ajanı (KIMI/GEMINI) ile Eleştirel Denetim ajanı (CLAUDE) aynı olayı birbirinin nihai yön etiketini görmeden (blind) analiz eder. Ajanların `evidence[]` dizisindeki her `claim` için kaynak metinden birebir alıntı (`exact_quote`) zorunludur; alıntı kaynak metinde doğrulanamazsa ajan çıktısı `INVALID_EVIDENCE` ile reddedilir.
* **Mevcut Kural Etkisi:** Bölüm 50.2 ve 87.3'ü operasyonel hale getirir; çelişki yoktur.


4. **KURAL-YENİ-04: Çoklu Günlük Yavaş Erime (Multi-Day Slow Bleed) Kill Switch Kuralı**
* **Hedef:** Bölüm 76.5 ve Bölüm 80.
* **Talimat:** Günlük zarar eşiklerinin (`-2%`, `-4%`, `-6%`) yanına ardışık 3 NYSE iş günü kümülatif portföy kaybı eşiği eklenir: 3 günlük kümülatif zarar $\le -3.5\%$ ise `RESTRICTED`, $\le -6.0\%$ ise `TRIGGERED` durumuna geçilir.
* **Mevcut Kural Etkisi:** Mevcut günlük ve running-peak drawdown kurallarını tamamlar; çelişki yaratmaz.


5. **KURAL-YENİ-05: Rejim Bazlı Dinamik Korelasyon Tavanı**
* **Hedef:** Bölüm 76.4 ve Bölüm 80.4.
* **Talimat:** `NORMAL` ve `RISK_ON` rejimlerinde portföy maksimum korelasyon sınırı `0.75` olarak korunurken; `RISK_OFF`, `HIGH_VOLATILITY` ve `CRISIS_STRESS` rejimlerinde bu eşik otomatik olarak `0.60`a çekilir.
* **Mevcut Kural Etkisi:** Bölüm 76.4'teki sabit `0.75` kuralını rejime duyarlı hale getirir (mevcut statik kuralın güncellenmesi gerekir).



---

## 6. Düzeltilmesi veya Yeniden Tasarlanması Gereken Mevcut Kurallar

* **Bölüm 76.6 (Ajan Bütçe Kesinti Sırası):** Mevcut `CLAUDE → DEEPSEEK → GEMINI → KIMI` durdurma sırası **yeniden tasarlanmalıdır**. Denetim (`CLAUDE`) ve nicel doğrulama (`DEEPSEEK`) en son durdurulmalı; bütçe %80'e ulaştığında önce rutin haber tarama ve düşük öncelikli evren genişletme çağrıları kısıtlanmalıdır.


* **Bölüm 78.3 & 78.4 (Sektör Değerleme İstisnaları ve EV Köprüsü):** Tüm sektörlere aynı `EV/EBITDA` ve `FCFF` formülünün uygulanması düzeltilmeli; Finans (GICS 40) ve GYO (GICS 60) sektörleri ayrıştırılmalı ve EV → Equity köprüsüne imtiyazlı hisse ile azınlık payları geri eklenmelidir.


* **Bölüm 86.1 (Sermaye Rotasyonu Fayda Formülü):** $U_i$ ve $U_j$ formüllerindeki beklenen getiri ($E[R]$) ile günlük volatilite ($\sigma_i = ATR_{14}/C_t$) arasındaki zaman ufku uyumsuzluğu düzeltilmeli; tüm getiriler sabit bir karşılaştırma ufkuna (ör. 20 işlem günü) ölçeklenmelidir.


* **Doküman Yapısı (KISIM I–V vs. KISIM VI Ayrımı):** KISIM I–V (`Bölüm 0–73`) ve `EK-A..D` tarihsel izleri aktif şartname dosyasından çıkarılarak ayrı bir `ARCHIVE_HISTORY.md` dosyasına taşınmalıdır. LLM ajanlarının 300.000+ tokenlık tek bir dosyada `SUPERSEDED` kuralları yanlışlıkla bağlama alma riski ortadan kaldırılmalıdır.



---

## 7. Önceliklendirilmiş Geliştirme Yol Haritası

1. **Faz 0 — Doküman Hijyeni ve Açık Kararların Kapatılması (Kritik / Acil):**
* KISIM I–V tarihsel bölümlerinin ayrı arşiv dosyasına taşınması.
* `EK-M` altındaki **ODR-01..ODR-10** kararlarının Proje Sahibi / Risk Komitesi tarafından imzalanarak `EK-F` içindeki `null` eşiklerin aktif hale getirilmesi.


* `PositionState` (36 alan), `SatDecision` (31 alan) ve `SatAuditEvent` (34 alan) şemalarının tek kanonik veri sözleşmesinde birleştirilmesi.




2. **Faz 1 — Finansal ve Matematiksel Kapatma (Yüksek Öncelik):**
* Aktif pozisyonlar için split/temettü stop & target ölçekleme kilidinin (KURAL-YENİ-01) eklenmesi.
* Banka/GYO sektör değerleme istisnalarının ve tam EV → Equity köprüsünün (Bölüm 78.3/78.4) yazılması.
* Bölüm 86.1 rotasyon fayda formülünde zaman ufku normalizasyonunun yapılması ve prototipteki sahte sabitlerin (`1.15`, `0.015`, `50M`) tamamen temizlenmesi.




3. **Faz 2 — Ajan Denetim ve Güvenlik Mimarisi Güncellemesi (Yüksek Öncelik):**
* Ajan bütçe kesinti sırasının denetçi ajanları koruyacak şekilde tersine çevrilmesi (Bölüm 76.6).


* Kör çapraz denetim (Blind Cross-Check) ve `exact_quote` kanıt eşleşme doğrulamasının (KURAL-YENİ-03) zorunlu hale getirilmesi.
* 8 adet ajan prompt dosyasının (`*_PROMPT.md`) v7.0 kurallarıyla senkronize edilmesi.




4. **Faz 3 — Gelişmiş Risk ve Kalibrasyon Doğrulaması (Orta Öncelik):**
* Dağılım çarpıklığı / `EV_net` kapısının (KURAL-YENİ-02) ve çoklu günlük yavaş erime Kill Switch kuralının (KURAL-YENİ-04) entegrasyonu.
* Rejim bazlı dinamik korelasyon tavanının (KURAL-YENİ-05) eklenmesi ve 40 kabul testinin (`EK-O.2`) simülasyon ortamında doğrulanması.





---

## 8. Nihai Yeterlilik Kararı

* **ARFEZ AI mevcut dokümantasyon ve ajan tabanlı çalışma düzeniyle teknik açıdan yeterli mi?**
**Hayır, henüz yeterli değildir.** Mimari vizyon, risk katmanları ve deterministik/LLM ayrımı üst düzeyde tasarlanmış olsa da; 10 adet açık yönetişim kararı (`ODR-01..10`) nedeniyle kritik güvenlik ve veri koruma eşiklerinin `null` (kilitli) kalması, finansal/GYO değerleme körlükleri, aktif pozisyon split ölçekleme eksikliği ve ajan çapraz denetimindeki yapısal zaaf nedeniyle sistem şu haliyle operasyonel olarak **KISMEN YETERLİ / GELİŞTİRME AŞAMASINDA** statüsündedir.


* **Hangi alanlarda profesyonel seviyeye ulaşmış?**
* Deterministik hesaplama ile LLM yorumlama sınırlarının kesin çizilmesi (Bölüm 74 İlke 5, 87.2).


* Point-in-Time (`available_at <= decision_time`) ve hayatta kalma yanlılığı disiplini (Bölüm 76.9).


* 5 durumlu, histerezisli ve takvim sıfırlamasına kapalı Kill Switch durum makinesi (Bölüm 80).


* Havuz bazlı Isotonic Regression kalibrasyonu ve üç boyutlu olasılık ayrımı (`DIR`, `RET`, `CLS` — Bölüm 76.2/76.3).


* DCF'de SBC çift sayım kilidi ve round-trip maliyetlerin tek sefer uygulanması (Bölüm 78.4, 79.2).




* **Hangi alanlarda henüz yeterli değil?**
* Banka, sigorta ve GYO sektörleri için değerleme ve temel analiz metodolojisi.
* Çoklu ajan çapraz denetimi (ankraj/yankı odası riski, bütçe tükenmesinde denetçi ajanların ilk kapatılması ve prompt dosyalarının v6.2.1'de kalması).


* Şema bütünlüğü (`PositionState`, `SatDecision` ve `SatAuditEvent` alan sayılarının doküman genelinde farklılaşması).


* Aktif açık pozisyonlarda kurumsal aksiyon (split) sonrası stop/hedef fiyat güncellemesi ve `INVALID` vs `MISSING` veri risk ayrımı.


* **Gerçek finansal analizlerde kullanılmadan önce hangi eksiklikler mutlaka giderilmeli?**
1. `ODR-01..ODR-10` kapsamındaki tüm `null` eşiklerin (özellikle `Data Sanity Guard` ve `PaperTradingGate`) onaylanması.


2. Aktif pozisyonlar için split/temettü stop ve hedef fiyat ölçekleme kilidinin eklenmesi.
3. Banka/GYO değerleme istisnalarının ve tam EV → Equity köprüsünün tanımlanması.
4. Ajan bütçe kesinti sırasının düzeltilmesi ve kör çapraz denetim + kanıt alıntı doğrulamasının zorunlu kılınması.
5. Prototip kurallardaki sahte varsayılan sabitlerin (`1.15`, `0.015`, `50M`) temizlenip şema alan sayılarının (`36/31/34`) tekilleştirilmesi.




* **En önemli 10 geliştirme önerisi:**
1. `ODR-01..ODR-10` açık kararlarının imzalanarak `EK-F` taslak bloklarındaki `null` kilitlerin açılması.


2. Aktif pozisyonlarda hisse bölünmesi (split) sonrası `Stop_AL` ve `Target_raw` otomatik ölçekleme kilidi (KURAL-YENİ-01).
3. GICS Finans (40) ve Gayrimenkul (60) sektörleri için `P/TBV`, `ROE` ve `P/FFO` değerleme motorlarının eklenmesi.
4. EV → Equity köprüsüne imtiyazlı hisse ve azınlık paylarının geri eklenmesi (Bölüm 78.4).
5. Ajan bütçe kesinti sırasının denetçi ajanları (`CLAUDE`, `DEEPSEEK`) koruyacak şekilde tersine çevrilmesi (Bölüm 76.6).


6. Ajanlar arası kör çapraz denetim (Blind Cross-Check) ve kaynak metin alıntı eşleşme (`exact_quote`) zorunluluğu (KURAL-YENİ-03).
7. Dağılım çarpıklığı ve maliyet sonrası Beklenen Değer (`EV_net`) giriş kapısının eklenmesi (KURAL-YENİ-02).
8. Bölüm 86.1 sermaye rotasyonu fayda formülünde zaman ufku normalizasyonu yapılması.


9. Çoklu günlük yavaş erime (3-günlük kümülatif kayıp) Kill Switch kuralı (KURAL-YENİ-04) ve rejim bazlı dinamik korelasyon tavanı (KURAL-YENİ-05).
10. KISIM I–V tarihsel izlerinin ana şartnameden ayrılarak bağlam kirliliğinin önlenmesi ve 8 ajan promptunun v7.0'a güncellenmesi.




* **Mevcut mimari korunmalı mı, yoksa değiştirilmesi gereken temel noktalar var mı?**
**Mevcut çekirdek mimari kesinlikle korunmalıdır.** Deterministik hesaplama motorları ile LLM araştırma/denetim ajanlarını ayıran, `W-2026-11-B` ağırlık seti, Bölüm 77 (AL) / Bölüm 77A (SAT) paralel akışları ve Bölüm 80 (Kill Switch) üzerine kurulu yapı sağlamdır. Mimariyi yıkmak yerine; doküman katmanlarını sadeleştirmek (tarihsel izleri ayırmak), ajan denetim ve bütçe önceliklerini tersine çevirmek ve finansal/kurumsal aksiyon kör noktalarını kapatmak sistemi profesyonel seviyeye taşıyacaktır.
