**ARFEZ AI v7.0 Bağımsız Teknik Denetim Raporu**  
*(Tek doğruluk kaynağı: `ARFEZ_AI_v7.0.md.md` / kanonik v7.0 + gömülü v6.2.1-REV-D gövdesi, 2026-12-08/11)*

Denetim, projenin **yazılım bileşenlerinin yokluğunu** (Python, DB, API, canlı broker, pytest vb.) teknik yetersizlik saymaz. Değerlendirme, yapay zekâ ajanları tarafından yürütülen teknik/analitik süreçlerin, formüllerin, veri kurallarının, risk mantığının, karar gerekçelendirmesinin ve hata önleme mekanizmalarının yeterliliğine odaklanır.

### 1. Genel Teknik Değerlendirme

ARFEZ AI v7.0, kapsamlı, katmanlı ve güvenlik kilitli bir **şartname + karar destek mimarisidir**. Özellikle risk yönetimi, pozisyon koruma, kill-switch, PIT tanımı, skor ağırlıklarının aritmetik tutarlılığı ve “belirsizlik / eksik veri → WAIT” kültürü profesyonel seviyeye yakındır.  

Ancak sistem şu anda **tek ajanlı sentez** (Google/Gemini) modeline geçmiş durumdadır; önceki çoklu-ajan çapraz denetim tarihsel referans haline getirilmiştir. Bu geçiş, belge bütünlüğünü artırmış olsa da, **bağımsız çapraz doğrulama, karşı-argüman üretme ve hata yakalama kapasitesini** zayıflatmıştır.  

Finansal analiz tarafında DCF sözleşmesi, FCF kalite uyarısı ve negatif EPS/FCF istisnaları mevcuttur; ancak **karşılaştırmalı değerleme derinliği, muhasebe kalitesi forensiği, senaryo tutarlılığı ve ajan çıktılarının matematiksel yeniden üretilebilirliği** henüz profesyonel seviyede değildir. Birçok kritik kontrol “belgede yazılı”dır, ancak ajanların bunları zorunlu, denetlenebilir ve başarısızlık durumunda karar durduran şekilde uygulamasına dair operasyonel talimatlar yetersiz veya dağınıktır.

**Özet sınıflandırma:**  
- Risk & güvenlik kilitleri → **YETERLİ / KISMEN YETERLİ**  
- Finansal değerleme & temel analiz → **KISMEN YETERLİ**  
- Veri / PIT / kaynak güvenilirliği → **KISMEN YETERLİ**  
- Ajan kontrol & çapraz denetim → **YETERSİZ / EKSİK** (tek ajan modeline geçiş sonrası)  
- Formül & matematiksel kenar durumları → **KISMEN YETERLİ**  
- Karar gerekçelendirme & geçersizlik koşulları → **KISMEN YETERLİ**

### 2. Projenin Güçlü Yönleri

- **Değişmez güvenlik ve faz kilitleri** net ve korumalıdır (`LIVE_EXECUTION_ALLOWED: false`, `AUTO_EXECUTE_DEFAULT: false`, `PHASE_1_CORE_ONLY: true`, `ENABLE_PYRAMIDING: false`, `ENABLE_ASYMMETRIC_TPSL: false`, `ENABLE_S_VALUATION: false` vb.).
- **14 adımlı karar akışı** (Bölüm 77) zorunlu kapılar içerir; veri kalitesi, rejim, earnings blackout, confidence eşikleri ve Effective RR Net kontrolleri vardır.
- **PIT tanımı** (asof_date + available_at) ve survivorship/endeks snapshot kuralları mevcuttur.
- **Skor ağırlıkları** (W-2026-11-B) toplamı 1.00’e kilitlenmiş, zorunlu/opsiyonel faktör ayrımı ve %80 kuralı tanımlanmıştır.
- **DCF sözleşmesi** FCFF/FCFE ayrımı, çift sayım kilidi (SBC, nakit), senaryo ve Margin of Safety içerir.
- **FCF kalite uyarısı** ve negatif EPS/FCF istisnası (EV/Sales + büyüme eşiği) vardır.
- **Risk yönetimi** detaylıdır: ATR + yapısal stop, gap stres, Effective_RR_Net, kâr koruma (Profit Floor + Chandelier), kill-switch durum makinesi, günlük zarar ve drawdown kademeleri.
- Durum etiketleri (`APPROVED`, `OWNER_DECISION_REQUIRED`, `SPECIFIED_NOT_IMPLEMENTED`, `RUNTIME_UNVERIFIED` vb.) şeffaflık sağlar.
- LLM ajanlarına sayısal hesaplama ve emir yetkisi verilmemesi prensibi tarihsel olarak güçlüdür.

### 3. Kritik Eksiklikler

| # | Tespit | İlgili Bölüm | Mevcut Durum | Risk | Öncelik |
|---|--------|--------------|--------------|------|---------|
| 1 | Tek ajanlı sentez modeli | Yönetici özeti, v7.0 çalışma modeli | Çoklu ajan çapraz denetim tarihsel; Gemini tek başına sentez yapıyor | Ajan hatası, kaynak uydurma veya varsayım yanlılığı tespit edilemez | **Kritik** |
| 2 | S_Valuation Phase-1’de kapalı | Feature flags, 78.4, 78A | Değerleme skoru devre dışı | Temel değerleme sinyali zayıf veya yok | **Kritik** |
| 3 | Ajan çıktılarının matematiksel yeniden hesaplanabilirlik zorunluluğu yok | 78, 68, ajan kuralları | Formüller yazılı; ajanların ara adımları ve kaynakları zorunlu doğrulama formatında sunması net değil | Sessiz aritmetik / birim hataları | **Kritik** |
| 4 | Kaynak çelişkisi çözümünün operasyonel ajan talimatı zayıf | 36.4, 9.5, EIF | Hiyerarşi ve log kuralı var; ajanın “hangi kaynağı neden seçtiğini” ve çelişkiyi nasıl raporlayacağını zorunlu kılan şablon zayıf | Yanlış veri ile karar | **Yüksek** |
| 5 | Karar geçersizlik koşullarının ajan çıktısında zorunlu listelenmemesi | 77, 2.x | WAIT kapıları var; “bu karar hangi koşullarda geçersiz olur” alanı tutarlı zorunlu değil | Aşırı güven | **Yüksek** |
| 6 | Muhasebe kalitesi / earnings quality forensiği yüzeysel | 68.6 | RED_FLAG / WATCH işaretleri var; sistematik Beneish, accruals, non-GAAP mutabakatı, SBC seyrelme etkisi derinliği yok | Kalite yanılsaması | **Yüksek** |
| 7 | Stress test ve olumsuz senaryo derinliği ajan seviyesinde yetersiz | 79, 68.4 | Bear/base/bull ve gap stres var; makro + şirket özel birleşik stres (kur, faiz, refinansman, müşteri kaybı) şablonu zayıf | Tail risk | **Yüksek** |

### 4. Yetersiz Kontrol Mekanizmaları

- **Ajan kendi hesabını bağımsız doğrulama**: Belgede “deterministik motorlar hesaplar, LLM hesaplamaz” prensibi var; ancak ajan sentezinde ara sonuçların (WACC, terminal growth, MoS, Effective_RR) yeniden hesaplanıp tutarlılık kontrolü yapılması zorunlu kontrol listesi olarak tanımlanmamış. → **YETERSİZ**
- **Çapraz ajan hata tespiti**: v7.0’da zorunlu çoklu ajan çalıştırma kaldırılmış. Tek ajanın kendi yanılgısını görmesi zayıf. → **EKSİK**
- **Kaynak uydurma / hallucination engeli**: Kaynak zorunluluğu ve “uydurma yok” beyanı mevcut; ancak her sayısal iddia için “kaynak + tarih + erişim zamanı + sayfa/paragraf” formatı ve “kanıt yoksa UNKNOWN” kuralının ajan çıktısında hard gate olması net değil. → **KISMEN YETERLİ**
- **Eksik vs hatalı veri ayrımı**: DATA_QUALITY WAIT var; “eksik” ile “çelişkili/revize edilmiş” ayrımı ve bunların skora farklı yansıması zayıf. → **KISMEN YETERLİ**
- **Önceki analizlerle tutarlılık**: Yeni analiz ile önceki arasındaki farkın açıklanması zorunlu değil. → **EKSİK**
- **Yanlış pozitif / yanlış negatif riskinin ölçümü**: Belgede performans metrikleri var; ajan kararlarının systematic bias kontrolü (aşırı iyimserlik skoru vb.) yok. → **EKSİK**

### 5. Eksik Finansal Analiz ve Risk Yöntemleri

- **Karşılaştırmalı değerleme (comps)**: DCF ağırlıklı; sektör peer multiples (EV/EBITDA, P/FCF, EV/Sales) medyan + IQR + outlier temizliği ve rejim ayarı detaylı değil. → **KISMEN YETERLİ / EKSİK**
- **PEG ve büyüme ayarlı metrikler**: PEG geçiyor ama sistematik kullanım ve sınır durumları (negatif büyüme) zayıf.
- **Sermaye tahsisi ve ROIC-WACC spread’in sürdürülebilirliği**: ROIC-WACC var; sermaye tahsisi (buyback, M&A, organik) kalitesi ve tarihsel track-record derinliği yetersiz.
- **Borç vade yapısı + refinansman + faiz duyarlılığı**: Net debt/EBITDA ve covenant riski var; maturity wall + kur riski + floating rate oranı stres testi ajan seviyesinde şablonlaşmamış.
- **Likidite riski (şirket seviyesi)**: Execution liquidity (spread, volume) güçlü; bilanço likiditesi (current ratio, cash runway, undrawn facilities) daha zayıf.
- **Sektöre özgü değerleme**: Genel kurallar var; banka (P/TBV, NPL), sigorta, REIT, biotech pipeline vb. özel şablonlar eksik.
- **Makro duyarlılık matrisi**: Rejim sınıflandırması var; şirket bazlı beta + faktör exposure + stres senaryosu birleşimi zayıf.

### 6. Veri ve Kaynak Doğrulama Eksiklikleri

- PIT kuralı tanımlanmış ve iyi. Ancak **ajanın her veri noktasında available_at ≤ decision_time kontrolünü açıkça belgelemesi** zorunlu formatta değil.
- Çoklu kaynak çelişkisinde öncelik hiyerarşisi var; **çelişki büyüklüğü eşiği + hangi kaynağın neden seçildiği + güven skoru** ajan çıktısında zorunlu değil.
- Revision (düzeltme) verisinin geçmiş karar anına sızması engellenmiş prensipte; **ajanın “revize edilmiş mi, ilk açıklama mı” ayrımını raporlaması** zayıf.
- Finansal tablolar arası tutarsızlık (bilanço-gelir-nakit akış köprüsü) için sistematik kontrol listesi yok.
- Point-in-time endeks/evren snapshot’ı tanımlı; ajanın survivorship bias’ı açıkça test edip raporlaması zorunlu değil.

### 7. Formül ve Matematiksel Doğruluk Bulguları

- Ağırlık toplamı 1.00 ve %80 kuralı iyi.
- Negatif EPS/FCF ve EBITDA ≤ 0 istisnaları bilinçli eklenmiş.
- Effective_RR_Net maliyetleri dahil edecek şekilde düzeltilmiş.
- **Riskler**:
  - Terminal growth ≥ WACC durumunda reddetme kuralı var; ancak ajanın bu kontrolü her DCF’de zorunlu uygulaması ve “neden reddedildi” kaydı net değil.
  - Birim tutarlılığı (USD/pay vs %) REV-B ile güçlendirilmiş; ajan sentezinde birim karışıklığı riski hâlâ mevcut.
  - MAD / sektör medyan normalizasyonunda `max(sector_MAD, 0.05)` koruması iyi; ancak küçük örneklem (sektörde az şirket) durumunda güven aralığı yok.
  - Compound growth ve CAGR hesaplarında dönem hizalama (çeyrek vs yıl) ve annualization hatası riski belgede yeterince sertleştirilmemiş.
  - Aynı metriğin farklı yöntemlerle (ör. FCF vs CFO-CapEx vs owner earnings) karşılaştırılması zorunlu değil.

### 8. Yapay Zekâ Ajanlarının Görev ve Denetim Eksiklikleri

v7.0’un en kritik yapısal değişikliği budur: **çoklu ajan zorunluluğu kaldırılmış, tek sentez ajanı (Gemini) çalışır**.  

Sonuç:
- Bağımsız “eleştirel denetçi” ajanı (tarihsel CLAUDE rolü) artık zorunlu değil.
- Kaynak tarama, temel analiz, risk ve sentez aynı modelde birleşebilir → confirmation bias riski artar.
- Ajan görev sınırları tarihsel olarak tanımlıydı; güncel tek ajan modelinde “hangi hesaplamayı kendisi yapamaz, hangi sonucu mutlaka deterministik/kanıtlı kabul eder” kuralları yeterince sert ve kontrol listeli değildir.
- Nihai sentezin belirsizlik ve kanıt kalitesini yansıtma zorunluluğu zayıf.
- Bir ajanın (veya aynı ajanın önceki adımının) hatasını diğer adımların görmezden gelme riski artmıştır.

### 9. Önerilen Yeni Kontrol Mekanizmaları

1. **Zorunlu “Hesaplama Doğrulama Bloğu”** (her sayısal iddia için): Girdi → formül → ara sonuç → çıktı + birim + kaynak. Ajan bunu üretmezse karar WAIT.
2. **Karşı-Argüman / Red Team zorunluluğu**: Her AL / TUT / SAT önerisinde en az 3 somut karşı argüman + bunların neden geçersiz veya zayıf olduğu.
3. **Geçersizlik Koşulları alanı**: “Bu karar şu koşullarda otomatik olarak geçersiz olur” listesi zorunlu.
4. **Kaynak Çelişki Raporu**: Çelişki varsa büyüklük, seçilen kaynak, neden, güven skoru.
5. **Değerleme Üçgeni**: DCF + Comps (en az 3 peer) + Asset/Quality tabanlı yöntem; sapma > X% ise uyarı veya WAIT.
6. **Muhasebe Kalitesi Kontrol Listesi** (zorunlu): Accruals, non-GAAP mutabakat, SBC seyrelme, ilgili taraf, goodwill, gelir tanıma bayrakları.
7. **Stres Test Paketi**: Standart 5–7 senaryo (faiz +200 bp, kur şoku, gelir -20%, marj daralması, refinansman maliyeti artışı) + birleşik senaryo.
8. **Önceki Analiz Delta Raporu**: Aynı sembol için son analizle farklar ve nedenleri.
9. **Belirsizlik Skoru**: Veri eksikliği + model belirsizliği + rejim belirsizliği birleşik skoru; yüksekse pozisyon boyutu otomatik düşer veya WAIT.
10. **Tek ajan modelinde zorunlu “Self-Consistency + External Check”**: Aynı soruyu farklı prompt varyasyonlarıyla 2 kez sorma + tutarsızlık varsa raporlama (veya ikinci bir model ile hafif çapraz kontrol).

Bu kontroller mevcut mimariye (şartname + ajan talimatı) uyumludur; yazılım gerektirmez.

### 10. Düzeltilmesi veya Yeniden Tasarlanması Gereken Mevcut Kurallar

- **v7.0 tek ajan modeli**: Tarihsel çoklu ajan çapraz denetimin tamamen arka plana atılması zayıflatıcıdır. En azından kritik kararlarda “zorunlu ikinci görüş / red-team” kuralı geri getirilmeli veya güçlendirilmelidir. (Mevcut kuralı değiştirir.)
- **S_Valuation’ın Phase-1’de tamamen kapalı olması**: Değerleme bilgisinin tamamen devre dışı bırakılması yerine, soft sinyal veya “bilgi amaçlı” raporlama + hard gate olarak kullanılması daha dengeli olur. (Mevcut feature flag’i yumuşatır.)
- **%80 faktör kuralı + zorunlu faktör listesi**: İyi niyetli; ancak bazı zorunlu faktörlerin (ör. Options) pratikte sık NOT_AVAILABLE olması durumunda sistemin sürekli WAIT’e düşme riski var. Ağırlık ve zorunluluk listesi gözden geçirilmeli.
- Ajan çıktı formatında “kanıt kalitesi + belirsizlik + geçersizlik koşulları” alanlarının opsiyonel kalması: Zorunlu hale getirilmeli.

### 11. Önceliklendirilmiş Geliştirme Yol Haritası

**Kritik (hemen):**
1. Tek ajan modeline zorunlu self-consistency + red-team / karşı-argüman katmanı ekle.
2. Her sayısal sonuç için zorunlu hesaplama doğrulama bloğu.
3. Karar çıktısında zorunlu “Geçersizlik Koşulları” + “Belirsizlik Özeti”.
4. Kaynak çelişkisi ve PIT kontrolünün ajan çıktısında hard format zorunluluğu.

**Yüksek:**
5. Değerleme üçgeni (DCF + Comps + Quality).
6. Muhasebe kalitesi / earnings quality kontrol listesi.
7. Standart stres test paketi + birleşik senaryo.
8. Önceki analiz delta raporlama.

**Orta:**
9. Sektöre özgü değerleme şablonları.
10. Belirsizlik skoru → pozisyon boyutu otomatik ayarı.
11. Formül kenar durumlarının (negatif büyüme, sıfır payda, terminal growth) ajan talimatında sertleştirilmesi.

**Düşük / Faz-2:**
12. Daha zengin makro duyarlılık matrisi.
13. Sistematik yanlış pozitif/negatif izleme.

### 12. Nihai Yeterlilik Kararı

**ARFEZ AI mevcut dokümantasyon ve ajan tabanlı çalışma düzeniyle teknik açıdan henüz yeterli değildir.**

**Profesyonel seviyeye ulaştığı alanlar:**
- Risk yönetimi mimarisi, stop/kill-switch/profit protection mantığı
- Güvenlik ve faz kilitleri
- PIT prensibi ve bazı veri hijyeni kuralları
- Skor ağırlık aritmetiği ve bazı formül korumaları
- Belirsizlik durumunda WAIT kültürü (prensip olarak)

**Henüz yeterli olmadığı alanlar:**
- Ajan çapraz denetimi ve hata yakalama (tek ajan geçişi sonrası)
- Finansal değerleme derinliği ve karşılaştırmalı yöntemler
- Muhasebe kalitesi ve earnings quality forensiği
- Kaynak çelişkisi ve kanıt kalitesinin operasyonel zorunluluğu
- Kararların gerekçelendirilebilirliği + geçersizlik koşullarının tutarlılığı
- Stres testi ve tail risk’in ajan seviyesinde sistematikliği

**Gerçek finansal analizlerde kullanılmadan önce mutlaka giderilmesi gerekenler:**
1. Tek ajan modelinin yarattığı doğrulama boşluğunun kapatılması (red-team / self-consistency / ikinci görüş).
2. Her kritik sayısal iddia için yeniden üretilebilir hesaplama + kaynak + birim zorunluluğu.
3. Değerleme ve muhasebe kalitesi kontrollerinin güçlendirilmesi.
4. Karar çıktısında belirsizlik + geçersizlik koşullarının zorunlu hale getirilmesi.
5. Kaynak çelişkisi ve PIT ihlalinin sessizce geçmesinin engellenmesi.

**En önemli 10 geliştirme önerisi** (yukarıdaki 1–10 ile aynı).

**Mimari önerisi:** Mevcut güvenlik kilitleri, 14 adımlı akış, risk motoru ve PIT temeli **korunmalıdır**. Temel değişiklik gereken nokta, **ajan denetim ve çapraz doğrulama katmanının** tek ajan modeline geçişle birlikte zayıflamış olmasıdır. Bu katman güçlendirilmeden sistem, iyi niyetli ve kapsamlı bir şartname olarak kalır; hataya dayanıklı, denetlenebilir profesyonel bir analiz motoru haline gelmez.

Denetim, belgede yazılı olanları “yeterli” kabul etmez; ajanların bu kuralları zorunlu, başarısız olduğunda kararı durduran ve denetlenebilir şekilde uygulayıp uygulamadığını sorgular. Mevcut durumda birçok kritik kontrol “belgede var”, operasyonel olarak “ajan seviyesinde yeterince sert ve doğrulanabilir” değildir.
