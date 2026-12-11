# ARFEZ AI v7.0 — BAĞIMSIZ TEKNİK ANALİZ, KONTROL VE YETERLİLİK DENETİM RAPORU

**Denetim Tarihi:** 2026-12-11  
**İncelenen Kaynak:** `ARFEZ_AI_v7.0` (`commit 1dbcc94`, `777.814` byte, `9.771` satır — yerel doğrulanmış kopya: `/tmp/arfez_repo/ARFEZ_AI_v7.0`; GitHub depo görünürlüğü erişim sonrası gizliye çevrildiği için denetim bu son anlık görüntü üzerinden yürütülmüştür)  
**Denetim Türü:** Bağımsız Teknik Yeterlilik, Tutarlılık, Risk ve Ajan Süreci Denetimi *(Kod/altyapı inşası puan dışı)*  
**Genel Denetim Kararı:** **`YETERSİZ` (Mevcut Hâliyle Canlı/Yarı-Otonom Kullanım İçin) / `KISMEN YETERLİ` (Araştırma Taslağı Olarak)**

---

## 1. YÖNETİCİ ÖZETİ VE GENEL YETERLİLİK KARARI

`ARFEZ AI v7.0`, finansal araştırma, çoklu risk kapısı, Point-in-Time (PIT) veri disiplini, 5 durumlu Kill Switch, kademeli SAT/kâr koruma mekanizmaları ve kriptografik güvenlik hedefleri bakımından ortalamanın üzerinde kavramsal farkındalık sergileyen kapsamlı bir şartname paketidir. Özellikle **8 güvenlik kilidinin kapalı tutulması (`LIVE_EXECUTION_ALLOWED: false`, `PHASE_1_CORE_ONLY: true`, `ENABLE_ASYMMETRIC_TPSL: false`)**, `EK-L` içinde çalıştırılmış statik doğrulamalar ile çalıştırılmamış kalemlerin (`RUNTIME_UNVERIFIED`) dürüstçe ayrıştırılması ve `EK-O.3` ile `17` formülün kayda bağlanması önemli artılardır.

Bununla birlikte, **bağımsız teknik denetim sonucunda şartnamenin mevcut hâliyle kendi içinde tutarlı, eksiksiz ve ajan-temelli karar süreçlerinde hatasız çalışmaya yeterli OLMADIĞI tespit edilmiştir.** Denetim, yazılım/veritabanı/CI yokluğuna tek bir eksiklik puanı dahi vermeden doğrudan şartnamenin analitik, finansal, matematiksel, veri doğrulama, risk ve ajan yönetişimi katmanlarında **26 somut bulgu (10 Kritik, 9 Yüksek, 7 Orta)** ortaya koymuştur:

1. **Tek Doğruluk Kaynağı (SSOT) Parçalanması:** Ana şartname (`KISIM VI` + `EK-F` ana blokları) `REV-D` kurallarıyla çalışırken, `EK-J`, `EK-M`, `EK-O` ve `EK-F.v7_draft_proposals_pending_owner_approval` (`REV_E_RECOMMENDATIONS_ACTIVE: false`, `null == LOCKED`) ikinci bir paralel norm katmanı oluşturmaktadır. İki katman arasında `Data Sanity Guard`, `PaperTradingGate`, histerezis, `trim_sizing` ve `PYRAMID_CANDIDATE` konularında açık çelişkiler vardır.
2. **Ağır Matematik ve Mantık Hataları:**
   - `ARFEZ_Score` (`W-2026-11-B`) ağırlığının **`%43`'ünün** (`S_macro`, `S_sector`, `S_sent`) hiçbir deterministik matematiksel formülü yoktur (`Bölüm 78.1`), buna karşın `74 İlke 4` ve `87.2` ajanlara sayısal hesaplama yasağı koymaktadır.
   - `Bölüm 79.2` içinde `c_norm` slippage maliyeti kod bloğunda `0.0005 * Entry` (5 bp) iken 85 satır altta düz metinde `0.0005 USD/pay` sabit tutar olarak yazılmıştır (`$200` hissede **`200×` maliyet eksik hesaplama hatası**).
   - `class_probability` WAIT kapısı (`76.3`, `78.5`) yalnızca `max(P_BULLISH, P_BEARISH, P_NEUTRAL) < 65` kontrolü yapmakta, seçilen sınıfın `BULLISH` olmasını şart koşmamaktadır (`%70 BEARISH` sinyali AL kapısından geçebilir).
   - Gömülü referans motoru `EK-G.3`'te aksiyon önceliği ters kuruludur (`EXIT` ve `TRIM_75` kararları `DIST_DAYS_HIGH` veya `Z_price > 2.5` nedeniyle `TRIM_50`/`TRIM_25`'e düşürülebilmektedir), eksik veriler iyimser varsayılanlara (`beta_rs=+0.01`, `vix=18`, `1.15` hedef, `50M ADV`) bağlanmıştır ve `confidence_score = 100 - 0.5 * Exit_Risk_Score` formülü güçlü çıkış sinyallerini düşük güvenle cezalandırmaktadır.
3. **Finansal Analiz ve Risk Kör Noktaları:** `S_fund` (`78.3`) içinde `ROIC < WACC` ve `Net Debt/EBITDA >= 2.0` için negatif puanlama tanımlı değildir; yüksek brüt marjlı (`>=%40`) + hızlı büyüyen (`>=%20`) ancak zarar eden şirketlerde finansal sağlık/kaldıraç riski sıfırlanmaktadır; banka/sigorta/GYO (REIT) gibi sektörlerde `FCFF`, `Net Debt/EBITDA` ve `Gross Margin` geçersizdir; borç vade yapısı/refinansman duvarı, faiz karşılama (`ICR`), nakit pisti (`Cash Runway`) ve kur/enflasyon/vergi kuralları `KISIM VI`'ya taşınmamıştır.
4. **Ajan Yönetişimi ve Doğrulama Çıkmazı:** Belge başında tek sentez/karar ajanı **`Google/Gemini`** ilan edilirken (`L5`, `EK-K`), `Bölüm 87.2` ve `EK-F` hâlâ 4 ajanlı (`KIMI`, `GEMINI`, `DEEPSEEK`, `CLAUDE`) bütçe paylaşımı tanımlamakta ve denetim rolündeki `CLAUDE`'a en düşük payı (`%10`) verip bütçe dolduğunda ilk kesilecek ajan yapmaktadır. Güncel tek ajanlı modelde ise bağımsız akran denetimi (peer review), çapraz hesap doğrulaması ve doğrulama yanlılığını kıran mekanizma yoktur; ayrıca 8 adet `*_PROMPT.md` dosyası ve `A0–A7` belgeleri hâlâ eski `v6.2.1` rol/statüleriyle çelişmektedir (`AK-10`).

---

## 2. DENETİM KAPSAMI, YÖNTEMİ VE MEVCUT SİSTEM STATÜSÜ

### 2.1. Çok Önemli Değerlendirme İlkesi (Yazılım Bileşenlerinin Puan Dışı Tutulması)
`ARFEZ AI v7.0` şu aşamada çalışan bir yazılım ürünü değildir; analiz, hesaplama, doğrulama ve karar süreçleri yapay zekâ ajanları ve şartname kuralları üzerinden yürütülmektedir. Bu denetimde:
- Python modüllerinin (`arfez/`), veritabanının (PostgreSQL/MSSQL), canlı broker veya harici API bağlantılarının, web arayüzünün ya da otomatik `pytest` CI altyapısının henüz bulunmaması **eksiklik puanı olarak değerlendirilmemiştir**.
- Buna karşılık, şartname içindeki gömülü referans algoritmalar (`EK-G`), ajan kuralları, matematiksel denklemler, finansal analiz yöntemleri, veri/PIT kapıları, risk yönetimi mantığı ve ajanların kendi kendini/birbirini denetleme süreçleri **tam denetim kapsamına** alınmıştır.
- İleride kodlama aşamasına geçildiğinde gerekecek altyapı konuları yalnızca **Kavramsal Uygulama Fazı Gereksinimi (Puan Dışı)** olarak not edilmiştir.

### 2.2. İncelenen Belge Katmanları ve Yetki Hiyerarşisi
1. **Üst Başlık ve Yönetici Notları (`L1–160`):** Tek ajanlı `Google/Gemini` çalışma modeli ve 8 statik güvenlik kilidi.
2. **`KISIM I–V` (`Bölüm 0–73`):** Tarihsel iz / `SUPERSEDED` olarak işaretlenmiş eski katman (ancak `Bölüm 68–69` ve `38.3 / 61.16` üzerinde `KISIM VI` ile kritik kopukluklar ve hayalet atıflar tespit edilmiştir).
3. **`KISIM VI` (`Bölüm 74–87`, `L3496–6338`):** Aktif kanonik şartname iddiasındaki ana metin.
4. **`EK-E` (`L6340+`):** Sürüm kimlikleri ve tarihsel değişiklik özeti.
5. **`EK-F` (`L6556–7065`):** `config/thresholds.yaml` + `v7_draft_proposals_pending_owner_approval` (`L6998–7064`).
6. **`EK-G` (`L7069–9080`):** Gömülü referans Python prototipleri (`pit_guard`, `portfolio_state_store`, `sell_engine`, `rotation_engine`, `gates`, `pipeline`, `test_sat_v621`).
7. **`EK-I`–`EK-O` (`L9081–9771`):** `REV-C`/`V8` izlenebilirlik matrisleri, `AK-01–AK-10` kararları, tek ajanlı değerlendirme (`EK-K`), kanıt kayıt defteri (`EK-L`), açık sahip kararları (`EK-M`) ve DDL/test/formül eşleme kayıtları (`EK-O`).

---

## 3. ALAN BAZLI YETERLİLİK SINIFLANDIRMA MATRİSİ (A–G)

*(Sınıflandırma ölçeği: `YETERLİ` | `KISMEN YETERLİ` | `YETERSİZ` | `EKSİK` | `DOĞRULANAMADI`)*

| Alan | Kapsam Özeti | Sınıflandırma | Gerekçe Özeti |
|---|---|---|---|
| **A. Finansal Analiz Yeterliliği** | Bilanço, FCF, ROIC/WACC, DCF, sektör duyarlılığı, değerleme çarpanları, makro/sektör/sentiment | **`YETERSİZ`** | `ARFEZ_Score`'un `%43`'ü formülsüzdür (`78.1`); `78.3` negatif puanlama ve borç/likidite disiplininde ciddi açıklar taşır; banka/sigorta/GYO için geçersiz oranlar evrensel uygulanır; `KISIM VI`'da WACC formülü ve kıdemli haklar (`NCI/Preferred/Lease`) eksiktir. |
| **B. Veri ve Kaynak Güvenilirliği** | PIT (`available_at`), kurumsal aksiyonlar, `Data Sanity Guard`, SEC/ADR, eksik vs bozuk veri | **`KISMEN YETERLİ`** | PIT disiplini, `L2/L3` yokluğunda `INFERRED/UNKNOWN` dürüstlüğü ve `EK-J.7` merkezlenmiş `MAD_60` tasarımı güçlüdür; ancak `REV-D` ile `REV-E` (`null == LOCKED`) normları çakışır, proxy spread iki yerde farklı tanımlıdır, ADR/kur normalizasyonu formülize edilmemiş ve canlı veri (`GOOGL/DDOG/META/SKHY`) `EXTERNAL_DATA_REQUIRED` durumundadır. |
| **C. Risk Yönetimi** | Piyasa/sektör/likidite/korelasyon, borç/refinansman/kur, stres testleri, Kill Switch, stop/TRIM | **`KISMEN YETERLİ`** | 5 durumlu Kill Switch, Stop monotonluğu, Profit Floor, Chandelier, Tarihsel VaR ve çift cezalandırma yasağı güçlü bir iskelettir; ancak `EK-G.3` aksiyon önceliği ve cooldown bypass mantığı hatalıdır, borç vade/refinansman/ICR/runway ve FX/enflasyon/vergi riskleri `KISIM VI`'da eksiktir, `79A.4` vs `EK-F` vs `EK-J.4` çelişir. |
| **D. Analiz ve Karar Mekanizması** | Kanıt şartı, MoS, belirsizlik, iyimserlik/kötümserlik yanlılığı, yetersiz veride durma | **`YETERSİZ`** | `class_probability` `argmax == BULLISH` şartı olmadan çalışır; `EK-G.3` eksik veriye iyimser varsayılan atar; `ARFEZ_Score` ile `Forecast Engine` çapraz tutarlılık kapısı yoktur; `confidence_score = 100 - 0.5*exit_risk` ters korelasyonludur; `43%` formülsüz alanda ajan yanlılığına açık alan bırakılmıştır. |
| **E. AI Ajanlarının Kontrol Yeterliliği** | Öz-doğrulama, çapraz hata yakalama, halüsinasyon engeli, uzlaşı vs hata bastırma, rol sınırları | **`YETERSİZ`** | `Google/Gemini` tek ajan modeli ile `87.2` 4-ajanlı bütçe modeli doğrudan çelişir; tek ajanlı düzende akran doğrulaması yoktur; 4-ajanlı düzende ise denetçi `CLAUDE` ilk kesilen ajandır; `8 *_PROMPT.md` senkron değildir; sayısal hesaplama yasağı varken formülsüz faktörler ajana bırakılmıştır. |
| **F. Formüller ve Matematiksel Doğruluk** | Birimler, para birimi, yıllık/çeyreklik, uç durumlar, aritmetik tutarlılık | **`YETERSİZ`** | `c_norm` prose vs kod `200×` birim hatası, `class_probability` mantık hatası, `78.3` `EBITDA<=0` uçurum etkisi, `Val_Z` dip/turnaround çarpan şişmesi, `79A.4` `ceil` vs `EXIT` çelişkisi ve `77A` JSON `-5.80` vs `-5.89` sapması mevcuttur. (`EK-O.3` ve `EK-L` statik kontrolleri `AK-02/03/04/07`'yi doğrulasa da ana `KISIM VI` içine işlenmemiştir.) |
| **G. Kontrol, Denetim ve Hata Önleme** | Stop-on-fail, eksik vs bozuk ayrımı, tekrar üretilebilirlik, diff takibi, FP/FN dengesi | **`KISMEN YETERLİ`** | `UNTRUSTED_DATA` izolasyonu, `audit_trail` 34 alan sözleşmesi, 8 güvenlik kilidi ve `EK-L` `RUNTIME_UNVERIFIED` dürüstlüğü çok iyidir; ancak `REV-D` vs `REV-E` ikili norm çakışması, `EK-G.4c` eksik audit/erken durum mutasyonu ve doğrulanmamış canlı veri (`DOĞRULANAMADI`) tam güveni engeller. |

*(Not: Canlı piyasa/SEC veri doğrulaması, 4 hisseli portföy mutabakatı ve `81A` 4'lü walk-forward ablation sonuçları dış veri ve çalıştırma koşulu eksikliği nedeniyle **`DOĞRULANAMADI`** statüsündedir; `EK-L` ile uyumludur.)*

---

## 4. ALAN A — FİNANSAL ANALİZ VE DEĞERLEME YETERLİLİĞİ BULGULARI

### `BULGU-A01` — `ARFEZ_Score` (`W-2026-11-B`) Ağırlığının `%43`'ünün Deterministik Formülden Yoksun Olması
1. **İlgili bölüm veya kural:** `Bölüm 78.1` (`L4322–4345`), `Bölüm 77 Adım 5` (`L4136–4156`), `Bölüm 74 İlke 4` (`L3507`), `Bölüm 83 İlke 3` (`L5898`).
2. **Mevcut durum:** `W-2026-11-B` tablosundaki 11 faktörden `S_tech` (`%25`), `S_fund` (`%21`) ve `S_val` (`%11`) — toplam `%57` — için `Bölüm 78.2`, `78.3` ve `78.4`'te formüller yazılmıştır. Geriye kalan **`S_macro` (`%13` Makro Rejim + `%8` Cross-Asset = `%21`), `S_sector` (`%9` Sektör ve Rekabet Konumu) ve `S_sent` (`%8` Haber + `%3` Analist + `%2` Options = `%13`)** için `Bölüm 78`'de hiçbir skorlama formülü yoktur.
3. **Tespit edilen sorun:** Toplam yön skorunun **`%43`'ü** (`0.43`) deterministik girdi→çıktı fonksiyonu (`[-1, +1]`) olmadan bırakılmıştır. Aynı anda `74 İlke 4` ve `87.2` ajanların sayısal hesaplama yapamayacağını söylerken, `83 İlke 3` her matematiksel işlemin formülle tanımlanmasını zorunlu kılar.
4. **Sorunun oluşturabileceği risk:** Ajan aynı şirket/haber/makro veri setine farklı çalıştırmalarda farklı sübjektif `[-1, +1]` puanları üretebilir (sıfır tekrar üretilebilirlik); iyimser veya kötümser anlatı toplam `ARFEZ_Score`'u tek başına `WEAK_BULLISH (56)` ile `NEUTRAL (45)` arasında kaydırabilir.
5. **Önerilen çözüm:** `Bölüm 78.6–78.8` eklenerek: (a) `S_macro` için rejim/VIX/US10Y/kredi spreadi/piyasa genişliği tabanlı deterministik puan tablosu; (b) `S_sector` için sektör ETF göreceli gücü (`RS`) + sektör marj/büyüme rankı; (c) `S_sent` için ajan tarafından çıkarılan sınırlı kategorik/rubrik etiketlerinin (`{-1, -0.5, 0, +0.5, +1}`, analist revizyon yüzdeliği, put/call/IV skew z-skoru) deterministik eşleme formülü yazılmalıdır.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** Mevcut `W-2026-11-B` ağırlıklarını korur; ancak `Bölüm 78`'deki eksik alt bölümleri tamamlayarak `Bölüm 83 İlke 1 & 3`'ü fiilen uygulanabilir kılar. Mevcut hiçbir kuralı bozmaz.
8. **Nasıl doğrulanabileceği:** Aynı makro/sektör/haber fixture girdi seti iki bağımsız oturumda ajana verilip deterministik eşleme tablosuyla birebir aynı `SignedScore` ve `ARFEZ_Score` üretildiği kontrol edilir.

### `BULGU-A02` — `S_fund` (`Bölüm 78.3`) İçinde Negatif Skorlama Boşluğu, Uçurum Etkisi ve Tehlikeli Negatif-EPS Muafiyeti
1. **İlgili bölüm veya kural:** `Bölüm 78.3` (`L4378–4395`).
2. **Mevcut durum:** Normal şirketler için kârlılık/sağlık (`w = 0.50`) kuralı yalnızca `ROIC - WACC > 0 → +0.5` ve `Net Debt/EBITDA < 2.0 → +0.5` pozitif dallarını tanımlar; `EBITDA <= 0` ise `Net Debt < 0 → +0.25`, aksi `-0.5` atanır. Negatif EPS/FCF istisnasında ise `Brüt Marj >= %40 AND Gelir Büyümesi >= %20` sağlanırsa "Yüksek Büyüme Fazı" denilerek büyüme ağırlığı `%75`'e çıkarılır; aksi hâlde sağlık puanı `-1.0` atanır.
3. **Tespit edilen sorun:**
   - **Eksik negatif dal:** `EBITDA > 0` olup `Net Debt/EBITDA = 7.5x` olan aşırı kaldıraçlı veya `ROIC - WACC = -%12` değer yakan bir şirket için negatif skor tanımlı değildir (`0.0` ile geçer), oysa `EBITDA = -$1` olunca puan aniden `-0.5`'e düşer (süreksiz uçurum).
   - **Tehlikeli büyüme muafiyeti:** Negatif EPS/FCF'li bir şirkette `Gross Margin >= %40` ve `Rev Growth >= %20` tuttuğunda büyüme ağırlığı `%75`'e çıkarken kalan `%25` için kârlılık/borç/nakit yakımı (`Cash Runway`) cezası belirsizdir veya fiilen ortadan kalkar; yüksek borçlu, agresif nakit yakan, vadesi yaklaşan şirket yüksek puan alabilir.
   - **Sektör/CapEx cezalandırması:** `< %40` brüt marjlı ama sağlıklı geçici dip yaşayan sanayi/perakende/yarı iletken üreticisi negatif EPS dönemindeyse sağlık puanı doğrudan `-1.0` ile damgalanır.
4. **Sorunun oluşturabileceği risk:** Aşırı borçlu "hikâye büyüme" hisselerinde sahte pozitif temel skor (`BUY_CANDIDATE`), buna karşın dönemsel düşük marjlı ama düşük borçlu değer/sanayi hisselerinde aşırı cezalandırma.
5. **Önerilen çözüm:** Kârlılık/sağlık bileşeni sürekli/parçalı doğrusal hâle getirilmeli (`ROIC - WACC` ve `Net Debt/EBITDA` için pozitif ve negatif aralıklar tanımlanmalı; `> 3.5x` veya `ICR < 2.0x` net negatif ceza almalı); yüksek-büyüme istisnasına mutlaka **`Cash Runway >= 12–18 ay` VE `Net Debt / EV` veya `ICR` eşiği** zorunlu koşul olarak eklenmelidir.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 78.3`'teki ikili `>0 -> +0.5` ve koşulsuz yüksek-büyüme istisnası kurallarını **değiştirir ve sertleştirir**.
8. **Nasıl doğrulanabileceği:** (1) `ROIC-WACC = -%10, NetDebt/EBITDA = 6.0x`, (2) `EPS < 0, GM = %50, RevG = %25, CashRunway = 4 ay`, (3) `EPS < 0, GM = %28, NetCash > 0` sentetik finansal tabloları ile skor yönü ve büyüklüğü test edilir.

### `BULGU-A03` — Sektörel Körlük: Banka, Sigorta, Finansal Kurum ve GYO/REIT'lerde Geçersiz Oranların Uygulanması
1. **İlgili bölüm veya kural:** `Bölüm 78.3` (`L4378–4395`), `Bölüm 78.4` (`L4396–4410`), `Bölüm 78A.5.1` (`L4580–4589`), `Bölüm 79A.3` (`L5089–5108`).
2. **Mevcut durum:** S&P 500 ve NASDAQ evreninde (`76.7`, GICS sektörleri zorunlu) bankalar, sigorta şirketleri, ödeme/finans kurumları ve GYO'lar (REIT) doğal olarak yer alır. Ancak `78.3`, `78.4`, `78A.5.1` ve `79A.3` tüm şirketlere tek tip olarak `FCFF`, `Net Debt / EBITDA`, `EV / EBITDA`, `Gross Margin` ve `ROIC` uygular.
3. **Tespit edilen sorun:** Banka ve sigorta şirketlerinde borç/mevduat işletme hammaddesidir (`Net Debt / EBITDA`, `EV / EBITDA`, `FCFF` anlamsız veya tanımsızdır). GYO'larda ise yüksek amortisman nedeniyle `EPS` ve `P/E` bozulur, doğru metrik `FFO`/`AFFO` ve `P/FFO` iken şartnamede yer almaz.
4. **Sorunun oluşturabileceği risk:** Finans ve GYO sektörlerindeki hisselerin sürekli `VAL_NO_VALID_MULTIPLES_REWEIGHTED` ile temel denetimden düşmesi veya yanlış tanımlı `EV/EBITDA`/`FCFF` nedeniyle sistematik hatalı değerleme skoru üretmesi.
5. **Önerilen çözüm:** GICS sektör bazlı değerleme/sağlık adaptörü tanımlanmalıdır:
   - **Bankalar / Finansallar:** `FCFE` / `Residual Income` + `P/TBV`, `ROTCE / ROE - Ke`, `CET1` / kredi karşılık kalitesi.
   - **Sigorta:** `Combined Ratio`, `P/BV`, `ROE`.
   - **GYO (REIT):** `P/FFO` / `P/AFFO`, `FFO Payout`, `Net Debt / EBITDAre`.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 78.3`, `78.4`, `78A.5.1` ve `79A.3`'e GICS sektör dallanması ekler; standart teknoloji/sanayi formüllerini değiştirmez.
8. **Nasıl doğrulanabileceği:** Bir banka (ör. `JPM`), bir GYO (ör. `PLD`) ve bir yazılım şirketi (`DDOG`) için bilanço kalemleri üzerinden sektör uyumlu oran seçiminin hata veya `NaN` üretmeden çalıştığı gösterilir.

### `BULGU-A04` — `KISIM VI` (`78.4`) DCF Motorunda `WACC` Formülünün, Kıdemli Hakların ve Senaryo Belirsizliğinin Eksikliği
1. **İlgili bölüm veya kural:** `Bölüm 78.4` (`L4396–4410`), `EK-F` (`L6623–6627`) vs tarihsel `Bölüm 68.3–68.5` (`L2984–3012`).
2. **Mevcut durum:** `KISIM I–V` (`Bölüm 68`) `SUPERSEDED` bırakılmış, `Bölüm 87` ise yalnızca seçili kuralları `KISIM VI`'ya taşımıştır. `Bölüm 78.4`'te sadece "FCFF, şirket bazlı WACC ile iskonto", SBC geri eklenmez, `Equity Value = EV - Total Debt + Cash` ve `MoS / 0.30` yazar; `EK-F`'te `DCF_FORECAST_YEARS: 5`, `DCF_TERMINAL_GROWTH_CAP: 0.025`, `DCF_ERP: 0.05` vardır.
3. **Tespit edilen sorun:**
   - `KISIM VI`'da **`WACC` nasıl hesaplanır?** sorusunun yanıtı yoktur (`R_f` hangi vade, `Beta` penceresi/düzeltmesi nedir, `Cost of Debt` vergi sonrası mı, piyasa değeri ağırlığı mı defter değeri mi?).
   - `68.3`'te bulunan `other_senior_claims` (**Preferred Stock, Minority Interest / NCI, Operating & Finance Leases, Unfunded Pension**) ve `diluted_share_count` `78.4` EV→Equity köprüsünden (`L4403`) düşürülmüştür.
   - `68.3`'te yer alan **`g < WACC` terminal değer güvenlik kilidi** ve `FCFF_terminal <= 0` durumunda davranış `78.4`'te eksiktir.
   - `68.4–68.5`'teki **bear/base/bull senaryo duyarlılığı** ve belirsizlik raporu `KISIM VI`'da zorunlu karar çıktısı değildir; tek nokta `FairValue` doğrudan `S_val`'a girer.
4. **Sorunun oluşturabileceği risk:** Her ajan/çalıştırma farklı `R_f` veya `Beta` seçerek aynı şirkete farklı WACC uygulayabilir; azınlık payı veya leasing borcu yüksek şirketlerde özsermaye değeri yapay şişer; tek nokta DCF yanılgısı MoS'u aşırı iyimser gösterir.
5. **Önerilen çözüm:** `68.3–68.5`'teki eksik güvenceler ve açık `WACC` formülü (`R_f = US10Y_PIT`, `Beta = 2Y/5Y Blume-adjusted`, `Kd_after_tax`, piyasa değeri ağırlıkları, `Equity = EV - Debt - Leases - Pref - NCI + Cash`, `g <= min(DCF_TERMINAL_GROWTH_CAP, WACC - 0.015)`, `TV_share > %80` uyarısı ve `Bear/Base/Bull` aralığı) doğrudan `Bölüm 78.4`'e taşınmalıdır.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 78.4` EV→Equity formülünü genişletir ve `Bölüm 68`'deki ilkeleri kanonik `KISIM VI` kapsamına alır.
8. **Nasıl doğrulanabileceği:** Leasing/azınlık payı yüksek ve terminal büyümesi WACC'a yakın iki test vakasında `Equity Value` köprüsünün ve `VALUATION_INCOMPLETE` / `g < WACC` reddinin çalıştığı doğrulanır.

### `BULGU-A05` — Değerleme/Sağlık Faktörlerinde Çift Sayım Riski ve `Val_Z` Dip (Turnaround) Çarpan Şişmesi
1. **İlgili bölüm veya kural:** `Bölüm 78.1` (`L4331–4344`), `Bölüm 78A.5.1` (`L4580–4589`), `Bölüm 78A.5.3` (`L4600–4609`).
2. **Mevcut durum:** `78A.5.1`'de `Val_Z = mean(Z_PE, Z_EV/EBITDA)` son 5 yıllık tarihsel medyan/MAD üzerinden hesaplanır ve `Val_Z > 2.0 AND GrowthLoss` ise stop `%20` daraltılır (`M_eff = 0.80*M`) ve `Exit_Risk_Score`'a `+5.0` eklenir. Ayrıca `W-2026-11-B` içinde hem `Makro (%13)` hem `Cross-Asset (%8)` hem `Sektör (%9)` hem `Temel/Sağlık (%21)` ayrık ortogonalite kontrolü olmadan toplanır.
3. **Tespit edilen sorun:** Döngüsel bir şirketin kârı (`E` veya `EBITDA`) geçici olarak sıfıra yakın pozitife düştüğünde (örn. `EPS = $0.05`) `P/E` veya `EV/EBITDA` matematiksel olarak astronomik değerlere (örn. `300x`) fırlar; bu durum **aşırı pahalı büyüme balonu değil, kazanç çukuru (earnings trough)** olduğu hâlde `Val_Z > 2.0` üretir ve `GrowthLoss` ile birleşince stopu %20 sıkılaştırıp erken dip satışı tetikler.
4. **Sorunun oluşturabileceği risk:** Döngüsel şirketlerin kâr dibinde en kötü fiyattan (`stop tightening`) erken tasfiye edilmesi (whipsaw).
5. **Önerilen çözüm:** `Val_Z` hesabında kazanç bazlı çarpanlar yerine **Earnings Yield (`E/P`) ve `EBITDA/EV` (ters oranlar)** ile Z-skoru hesaplanmalı veya `EPS`/`EBITDA` marjı 5Y medyanının `< %30`'una düşmüşse `PE`/`EV/EBITDA` otomatik devre dışı bırakılıp `EV/Sales` veya `P/B` kullanılmalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 78A.5.1` çarpan Z-skoru formülünü günceller.
8. **Nasıl doğrulanabileceği:** 5Y medyan `P/E = 18` olan bir sanayi hissesinde `EPS`'nin geçici olarak `%90` düştüğü (`P/E = 180`) ancak `EV/Sales`'ın tarihsel iskontoda olduğu senaryoda yanlış `VAL_OVERVALUED_DECEL_STOP_TIGHTENED` üretilmediği test edilir.

---

## 5. ALAN B — VERİ, PIT VE KAYNAK GÜVENİLİRLİĞİ BULGULARI

### `BULGU-B01` — `Data Sanity Guard`: `KISIM VI` Ana Akışı ile `EK-J.7` / `EK-F.v7_draft` Arasında İkili Norm Çakışması
1. **İlgili bölüm veya kural:** `Bölüm 80A.4` (`L5505–5516`), `EK-F` (`L6890–6893` vs `L7055–7063`), `EK-J.7` (`L9401–9435`).
2. **Mevcut durum:** `EK-J.7` içinde `close_unadjusted` vs `close_split_adjusted` ayrımı, `±%5` split-glitch ön kontrolü, `>=%5` özel temettü prefiltresi, merkezlenmiş `MAD_60` `OR` kapısı (`|r_1d| >= 0.35 OR |z_mad60| >= 6.0`), `2` gün `RECONCILIATION_REQUIRED` eskalasyonu ve `Kill Switch LATCHED` altında `PENDING_EXIT / MANUAL_EXEC_REVIEW` koruması çok detaylı biçimde yazılmıştır.
3. **Tespit edilen sorun:** Ancak `EK-F` (`L7002`) **`REV_E_RECOMMENDATIONS_ACTIVE: false`** ve tüm sayısal eşikleri **`null` (`LOCKED`)** tutmakta; ana `80A.4` (`L5507`) ve `EK-G.3` (`L7890–7932`) ise yalnızca `quality_status`, `available_at <= now` ve `NaN/Inf/<=0` kontrolü yapmaktadır. Yani şartnamede bugün aktif olan kuralla (`80A.4`/`EK-G.3`) tavsiye edilen kanonik kural (`EK-J.7`) birbiriyle senkron değildir; günlük %40'lık sahte veri sıçraması bugün aktif `EK-G.3`'ten süzülmeden geçer.
4. **Sorunun oluşturabileceği risk:** Ajanlardan veya yürütücülerden biri `80A.4` ana metnini esas alıp sıçrama filtresini atlayabilir; bir diğeri `EK-F`'teki `null == LOCKED` kuralı yüzünden tüm sistemi kilitleyebilir; üçüncüsü `EK-J.7` sayılarını kullanabilir.
5. **Önerilen çözüm:** `ODR-08` onayıyla birlikte `EK-J.7` kuralları ve `close_unadjusted / close_split_adjusted` alan sözleşmesi doğrudan `Bölüm 80A.4`, `Bölüm 77A Adım 3` ve `EK-F` ana `data_sanity_guard:` bloğuna tek aktif norm olarak işlenmelidir (`v7_draft` ayrımı sonlandırılmalıdır).
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `EK-F` içindeki `null` taslak bloğunu ana `data_sanity_guard:` bloğuyla birleştirir; `REV-D`'nin "sayısal eşik yok" boşluğunu kapatır.
8. **Nasıl doğrulanabileceği:** `EK-L.3` #7 ve `EK-O.2` #1–#8'de tanımlanan `7` kategori (`4:1` düzeltilmiş split, düzeltilmemiş `4:1` glitch, bilanço şoku, `>=%5` özel temettü, `MAD_60 = 6.0704`, 2g eskalasyon, `KS LATCHED`) tek bir birleşik kural seti üzerinden izlenebilirlikle test edilir.

### `BULGU-B02` — Yabancı İhraççı / ADR (`SKHY 1:10 ADS`) Kur ve Oran Normalizasyonu Formülünün Ana Şartnamede Eksikliği
1. **İlgili bölüm veya kural:** `Bölüm 76.7.1`, `Bölüm 77`, `Bölüm 78.3–78.4`, `EK-J.6` (`L9394`), tarihsel `Bölüm 69.4` (`L3055–3059`).
2. **Mevcut durum:** `EK-J.6` içinde kullanıcı portföyündeki `SKHY` (`SK Hynix`) için `Citibank 1:10 ADS` oranı ve `KRW ↔ USD` dönüşümü prosedürel gereklilik olarak not edilmiştir.
3. **Tespit edilen sorun:** `Bölüm 77` (Adım 2–5), `Bölüm 78.3–78.4` ve `Bölüm 76.9` (PIT deposu) içinde **yerel bilanço para birimi ≠ işlem para birimi** veya **ADR oranı ≠ 1:1** olduğunda `Market Cap`, `EV`, `EPS`, `FairValue_per_share`, `ADV_USD` ve `Stop` fiyatlarının nasıl dönüştürüleceğine dair hiçbir deterministik formül ve PIT kur (`FX_rate_{asof}` vs `FX_rate_{decision_time}`) kuralı yoktur.
4. **Sorunun oluşturabileceği risk:** Bilanço kalemlerinin KRW olarak alınıp USD hisse fiyatıyla oranlanması sonucu `1.300×` veya ADR oranı yüzünden `10×` yanlış `P/E`, `EV/EBITDA` ve `FairValue` hesabı.
5. **Önerilen çözüm:** `Bölüm 76.9` ve `78.4`'e zorunlu `FX & ADR Normalization Guard` kuralı eklenmelidir: Tüm akım (gelir/FCF) ve stok (borç/nakit) kalemleri ilgili PIT FX kuru ile işlem para birimine (USD) çevrilmeden ve `share_count_adjusted = ordinary_shares / adr_ratio` doğrulanmadan skorlama yapılmaz (`FX_OR_ADR_RATIO_MISSING → WAIT("DATA_QUALITY")`).
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 77 Adım 3` ve `78.4` veri ön-koşullarına zorunlu normalizasyon kapısı ekler.
8. **Nasıl doğrulanabileceği:** `SKHY` (`KRW` bilanço + `1:10 ADS` + `USD` fiyat) sentetik verisiyle `Market Cap / EV / FairValue` tutarlılığı birim/oran kontrolünden geçirilir.

### `BULGU-B03` — L2/L3 Yokluğunda Proxy Spread Formülü Tutarsızlığı ve İkincil Kaynak Mutabakat Eksikliği
1. **İlgili bölüm veya kural:** `Bölüm 76.11.7.3` (`L4090`), `Bölüm 79.2` (`L4748–4749`, `L4797`), `EK-F` (`L6956–6959`), `EK-J.7` (`L9433`).
2. **Mevcut durum:**
   - `Bölüm 76.11.7.3` (`L4090`) ve `79.2` (`L4797`) içinde `Spread_avg = mean((High - Low)) / Close` (günlük aralığın %100'ü!) olarak tanımlanmıştır.
   - Buna karşın `79.2` (`L4748–4749`) ve `EK-F` (`L6958`) içinde `Spread_pct = L1_NBBO_Spread_pct` veya L1 yoksa `0.10 * Range_avg_20d_pct` (`Range_avg_20d_pct = mean((High - Low) / Close)`) denilmiştir.
   - Ayrıca `EK-J.7` karantina için "ikincil kaynak mutabakatı"ndan söz eder ancak hangi iki kaynağın (örn. Polygon vs Nasdaq/SEC/Yahoo) çakışma durumunda hangisinin yetkili olacağı tanımlı değildir.
3. **Tespit edilen sorun:** Günlük `(High - Low) / Close` ortalaması (~%2–%4) bid-ask spread değil volatilite aralığıdır. `L4090`/`L4797`'deki tanımsız ifade kullanılırsa `TP_offset`, `Stop_buffer` ve `c_norm` gerçek spreadin **`10×–50×`** üzerine çıkar ve neredeyse tüm işlemleri `EFFECTIVE_RR_INSUFFICIENT` diyerek kilitler!
4. **Sorunun oluşturabileceği risk:** İki farklı okurun/ajanın spread yerine tüm günlük aralığı kullanması sonucu sistematik işlem felci veya `c_norm` çarpılması.
5. **Önerilen çözüm:** `L4090` ve `L4797`'deki hatalı `Spread_avg = mean((High - Low)) / Close` tanımı derhal silinip tüm belgede `L1_NBBO_Spread_pct` (varsa) veya `spread_proxy_factor (0.10) * Range_avg_20d_pct` olarak tekilleştirilmeli; kaynak çakışmasında (`CONFLICT`) birincil borsa/SEC > piyasa veri sağlayıcısı öncelik hiyerarşisi yazılmalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 76.11.7.3` (`L4090`) ve `Bölüm 79.2` (`L4797`) metinlerini `L4748` ve `EK-F L6958` ile uyumlu hâle getirerek iç çelişkiyi giderir.
8. **Nasıl doğrulanabileceği:** `Range_avg_20d = %2.0` olan bir hissede `c_norm` ve `TP_offset` çıktılarının tüm bölümlerde `0.10 * 0.02 = %0.20` proxy spread üzerinden aynı sonucu verdiği doğrulanır.

### `BULGU-B04` — Evren Mutabakatı (`41/42/45/46`) ve 4 Hisseli Portföy Verilerinin Hâlâ `DOĞRULANAMADI` Statüsünde Kalması
1. **İlgili bölüm veya kural:** `Bölüm 76.7`, `76.7.1`, `EK-J.6` (`L9383–9397`), `EK-L.2` (`L9541`), `EK-M` (`ODR-07`).
2. **Mevcut durum:** Watchlist sayım uyuşmazlığı (`41/42/45/46`), `TE`/`NATL` kimlik sorunu ve `GOOGL/DDOG/SKHY/META` gerçek pozisyon/korelasyon/SEC CIK doğrulaması hâlâ canlı veri beklediği (`EXTERNAL_DATA_REQUIRED`) için kapatılmamıştır.
3. **Tespit edilen sorun:** Şartname içinde doğru biçimde uydurma sayı yazılmamış olması dürüst bir yaklaşımdır; ancak bu durum evren tutarlılığının ve 4 hisseli mevcut portföy konsantrasyonunun (`>%10` tekil, `>%25` sektör) denetim anında doğrulanmasını imkânsız kılmaktadır.
4. **Sorunun oluşturabileceği risk:** Doğrulanmamış ticker veya yanlış evren listesiyle çalışan ajanların kapsam dışı veya `$5` altı menkul kıymetleri yanlışlıkla analiz havuzuna alması.
5. **Önerilen çözüm:** `Core Universe (40–60)` için tek imzalı `universe_snapshot.json` sözleşmesi zorunlu tutulmalı; `TE/NATL/ACHR` tasfiye edilmeden ve 4 hisseli portföy ekstresi PIT tarihli korelasyon matrisine bağlanmadan Faz-2/canlı öneri üretimi açılmamalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** Mevcut `WAIT("DATA_QUALITY")` ve `UNIVERSE_OUT_OF_SCOPE` kurallarını pekiştirir.
8. **Nasıl doğrulanabileceği:** Birincil SEC CIK + Borsa fiyat/ADV verisi sağlandığında `watchlist_snapshot_diff` çıktısının sıfır fark vermesiyle doğrulanır.

---

## 6. ALAN C — RİSK YÖNETİMİ VE SERMAYE KORUMA BULGULARI

### `BULGU-C01` — Gömülü Referans Motorunda (`EK-G.3`) Ters Aksiyon Önceliği ve Hatalı Cooldown Bypass Kuralı
1. **İlgili bölüm veya kural:** `Bölüm 76.11.2`, `Bölüm 77A Adım 8–9`, `Bölüm 80A.3` (`L5494–5501`), `EK-J.4` (`12 seviyeli öncelik tablosu`), `EK-G.3` (`L8171–8206`).
2. **Mevcut durum:** `EK-G.3` içinde `Hard Stop`, `Collar`, `DIST_DAYS_CRITICAL (N_dist>=5)` ve `Earnings Gap <= -5%` kontrolünden sonra `else:` bloğunda şu sıra vardır:
   - `L8171`: `Front-Run TP` (`not in_cooldown`)
   - `L8176`: `elif in_cooldown and exit_risk < 92.0: HOLD`
   - `L8180`: `if DIST_DAYS_HIGH (N_dist==4)` → `TRIM_50`
   - `L8182`: `elif CLIMAX_TOP_DETECTED or z_price > 2.5` → `TRIM_25`
   - `L8186`: `elif exit_risk >= 92.0 or r_gain >= reg_cfg["exit"]` → `EXIT`
   - `L8189`: `elif exit_risk >= 85.0 or ...` → `TRIM_75`
3. **Tespit edilen sorun:** Bu akışta iki ağır risk yönetimi hatası vardır:
   - **Ölümcül Aksiyon Düşürme (Downgrade):** Bir pozisyonda hem `Exit_Risk_Score = 96` (veya `88 → TRIM_75`) hem de `z_price > 2.5` ya da `N_dist == 4` varsa, `L8180`/`L8182` daha önce çalıştığı için **`EXIT` (`%100` çıkış) veya `TRIM_75` kararını sessizce `TRIM_25` (`%25`) veya `TRIM_50`'ye düşürür!**
   - **Risk Eskalasyonu & `R_gain` Cooldown Kilidi:** `L8176`, `in_cooldown == True` ve `exit_risk < 92.0` olduğunda `TRIM_75` (`85–91`), `N_dist == 4` (`TRIM_50`) ve `r_gain >= exit` (`6.0R`) kararlarının tamamını `HOLD`'a hapseder. Bu durum `EK-J.4`'teki 12 seviyeli öncelik ve "üst risk eskalasyonu cooldown/5g tavanını aşar" kuralıyla doğrudan çelişir.
4. **Sorunun oluşturabileceği risk:** Parabolik uzamış veya dağıtım günü birikmiş pozisyonlarda tam çıkış (`EXIT`) veya `%75` azaltım gerekirken yalnızca `%25` satış yapılması; cooldown içinde hızla bozulan pozisyonda (`Score=88`) riskin azaltılamaması.
5. **Önerilen çözüm:** Tüm karar ağacı `EK-J.4`'teki tek **monoton şiddet öncelik sırasına (`EXIT > TRIM_75 > TRIM_50 > TRIM_25 > WATCH > HOLD`)** göre yeniden yazılmalı; her tetikleyici için `(min_action, bypasses_cooldown)` çifti tanımlanıp maksimum şiddet (`max_severity`) seçilmelidir.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `EK-G.3` (`sell_engine.py`) karar bloğunu değiştirir; `80A.3` ve `EK-J.4` öncelik tasarımını gerçek mantıkla uyumlu kılar.
8. **Nasıl doğrulanabileceği:** `(exit_risk=95, z_price=3.1)`, `(exit_risk=88, in_cooldown=True)`, `(N_dist=4, r_gain=6.5)` senaryolarında beklenen çıktının sırasıyla `EXIT`, `TRIM_75` ve `EXIT` olduğu masaüstü yürütme (walkthrough) testiyle doğrulanır.

### `BULGU-C02` — Borç Vade Yapısı, Refinansman Duvarı, Faiz Karşılama (`ICR`) ve Nakit Pisti Risklerinin `KISIM VI` Dışında Kalması
1. **İlgili bölüm veya kural:** `Bölüm 76.4`, `Bölüm 78.3` (`L4385–4395`), `Bölüm 79A.3` (`L5089–5108`), tarihsel `Bölüm 68.1` (`L2965–2967`).
2. **Mevcut durum:** `Bölüm 68.1` bilançoda vade yapısı, faiz yükü ve covenant riskinden söz eder; ancak `KISIM I–V` geçersiz ilan edilip `KISIM VI`'ya taşınmadığı için aktif karar kapılarında (`77`, `77A`, `78.3`, `79A.3`) **ne faiz karşılama oranı (`EBIT / Interest Expense`), ne 12–24 ay içindeki borç vade yoğunlaşması (refinancing wall), ne de zarar eden şirketlerde nakit pisti (`Cash / Quarterly Burn`)** yer almaktadır.
3. **Tespit edilen sorun:** Yüksek faiz / sıkı likidite rejimlerinde (`HIGH_VOLATILITY`, `RISK_OFF`) şirketlerin batış veya ağır seyreltme riskini belirleyen temel etken toplam `Net Debt/EBITDA`'dan ziyade **kısa vadeli refinansman duvarı ve faiz karşılama çöküşüdür**. `79A.3` Temel Tez Çöküşü de yalnızca `ROIC`, marj ve 50-SMA'ya bakar; likidite/borç stresini hiç ölçmez.
4. **Sorunun oluşturabileceği risk:** Düşük faiz döneminde borçlanıp yaklaşan vadesini ödeyemeyecek ("zombie") şirketlerin yalnızca brüt marj/büyüme veya gecikmeli ROIC verisi yüzünden portföyde tutulması veya alınması.
5. **Önerilen çözüm:** `78.3` ve `79A.3`'e üç zorunlu finansal stres ölçütü eklenmelidir: (1) `ICR < 1.5x` uyarısı / `AL` reddi (`DEBT_STRESS`), (2) `12A Vadesi Gelen Borç > Nakit + Tahmini FCF` durumunda refinansman cezası, (3) `FCF < 0` şirketlerde `Cash Runway < 4 çeyrek` ise `BUY_CANDIDATE` engeli ve `SAT` risk artışı.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 78.3` ve `79A.3` kurallarını genişleterek `Bölüm 68.1`'deki finansal risk ilkelerini `KISIM VI`'da bağlayıcı hâle getirir.
8. **Nasıl doğrulanabileceği:** `Net Debt/EBITDA = 2.5x` görünüp 12 ay içinde borcunun %70'i vadesi dolan ve `ICR = 1.1x` olan şirket fixture'ında AL reddi / SAT uyarısı üretildiği doğrulanır.

### `BULGU-C03` — `79A.4` (`ceil` vs `EXIT`), `EK-F` (`ROUND_UP_REMAINING: true`) ve `EK-J.4` (`floor` + 5g Tavan) Arasındaki Çelişkiler
1. **İlgili bölüm veya kural:** `Bölüm 79A.4` (`L5129`), `EK-F` (`L6881` vs `L7037–7041`), `EK-J.4` (`L9325–9345`), `EK-G.3` (`L8214–8220`).
2. **Mevcut durum:**
   - `EK-F` (`L6881`) aktif `sat.trim_sizing` bloğunda hâlâ `ROUND_UP_REMAINING: true` taşır.
   - `79A.4` (`L5129`) aynı paragrafta önce `Q_remaining = ceil(Q_remaining)` (1 lot bırakır) yazıp hemen arkasından `Kesirli kalan pozisyon EXIT'e yükseltilir` (0 lot bırakır) der!
   - `EK-J.4` (`AK-04`) ve `EK-G.3` (`L8215`) ise `sell_qty = floor(q_curr * fraction)` ve `(q_curr - sell_qty) < 1 -> EXIT` uygular.
   - Ayrıca `AK-04` 5 iş günü `<=2` olay ve `<=%50` kümülatif `TRIM_25` tavanı `EK-F`'te `null` (`LOCKED`) beklediği için `KISIM VI`'da henüz aktif değildir.
3. **Tespit edilen sorun:** Küçük pozisyonlarda (`1–3` lot) `ROUND_UP_REMAINING: true` ve `ceil` ifadesi açıkça `EK-J.4` / `EK-G.3` clearing kuralıyla ters düşer; 5 günlük kümülatif tavan aktif olmadığı sürece `1` günlük cooldown üzerinden art arda `TRIM_25` ile sessiz tasfiye (`repeat-TRIM`) açığı devam eder.
4. **Sorunun oluşturabileceği risk:** Küçük pozisyonların sonsuz `1` lotluk kırıntıda takılması veya tersine sık `TRIM_25` sinyalleriyle istemsiz tasfiye.
5. **Önerilen çözüm:** `EK-F L6881` (`ROUND_UP_REMAINING: false` / `CLEARING_RULE_LT_1_EXIT: true`) ve `79A.4 L5129` metni (`ceil` ifadesi kaldırılarak) `EK-J.4` ve `EK-G.3` ile birebir hizalanmalı; `ODR-04` (`EK-M`) onaylanarak 5g kümülatif `fill_ledger` sınırı aktif edilmelidir.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `EK-F L6881` ve `Bölüm 79A.4 L5129` ifadelerini değiştirir/düzeltir.
8. **Nasıl doğrulanabileceği:** `Q_current = 3` ve `Q_current = 1` için `TRIM_25`, `TRIM_50`, `TRIM_75` sonuçlarının `sell_qty = 0 -> HOLD` ve `(q_curr - sell_qty) < 1 -> EXIT` ürettiği doğrulanır.

### `BULGU-C04` — Kur, Ülke, Enflasyon ve Vergi Kurallarının `KISIM VI`'da Eksikliği ve `Bölüm 61.16` Hayalet Atfı
1. **İlgili bölüm veya kural:** `Bölüm 69.4` (`L3055–3059`), `Bölüm 77 Adım 4` (`L4134`), `Bölüm 87` (`L6289`), `Bölüm 76.4` (`L3666–3702`).
2. **Mevcut durum:** `Bölüm 87` (`L6289`) `KISIM VI`'nın tamamen öz-yeterli olduğunu ve `KISIM I–V`'e aktif referans vermediğini beyan eder. Buna rağmen `Bölüm 77 Adım 4` (`L4134`) rejim sınıflandırması için doğrudan `KISIM I–V` içindeki **`Bölüm 61.16` ve `Bölüm 38.3`**'e atıf yapar! Ayrıca `Bölüm 69.4`'teki ülke/jeopolitik gelir maruziyeti, enflasyon-reel getiri ve temettü vergi stopajı kuralları `KISIM VI`'ya hiç taşınmamıştır.
3. **Tespit edilen sorun:** Hem `KISIM VI` kendi öz-yeterlilik ilkesini (`Bölüm 87`) çiğnemekte hem de yabancı gelir ağırlıklı çok-uluslu ABD şirketlerinde (ör. gelirinin %60'ı USD dışı olan S&P 500 şirketleri) kur/ülke riski ile temettü stopaj kesintisi aktif risk motorunun dışında kalmaktadır.
4. **Sorunun oluşturabileceği risk:** Rejim sınıflandırma kurallarının `SUPERSEDED` sayılan bölümde aranması nedeniyle kural belirsizliği; net temettü/reel getiri ve çok-uluslu FX maruziyetinin risk raporlarında görünmemesi.
5. **Önerilen çözüm:** `Bölüm 61.16` ve `Bölüm 38.3` rejim sınıflandırma eşikleri `Bölüm 87.5` olarak `KISIM VI` içine taşınmalı; `Bölüm 69.4` kur/ülke gelir yoğunlaşması ve stopaj kuralları `76.4` risk raporuna bağlanmalıdır.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 87`'deki öz-yeterlilik beyanını fiilen doğru kılar ve `Bölüm 77 Adım 4` referansını temizler.
8. **Nasıl doğrulanabileceği:** `KISIM VI` içinde `Bölüm 0–73`'e (`Bölüm 38.3`, `61.16`, `9.7` dahil) sıfır aktif normatif atıf kaldığı metin taramasıyla doğrulanır.

### `BULGU-C05` — Gömülü Akışta (`EK-G.4c`) Dolum Teyidi Olmaksızın Durum/Miktar Mutasyonu ve Brüt PnL Hatası
1. **İlgili bölüm veya kural:** `Bölüm 74 İlke 3` (`L3505`), `Bölüm 79A.5` (`L5145`), `Bölüm 80.3` (`L5360–5363`), `EK-G.2` (`L5590`), `EK-G.4c` (`L8475–8490`).
2. **Mevcut durum:** `EK-G.4c:run_sat_step` fonksiyonu, `SellEngine.evaluate()` `TRIM/EXIT` önerisi döndürdüğü anda broker veya kullanıcı onayı beklemeksizin `store.apply_execution(..., exec_price=md["close"])` çağırıp pozisyon miktarını düşürür, `EXIT` durumunda `CLOSED` yapar ve `realized_pnl`'i işlem maliyetsiz (`c_norm` düşülmeden) günceller.
3. **Tespit edilen sorun:** Bu tasarım `74 İlke 3` ("öneri üretir, pozisyon kapatıldı iddiasında bulunamaz"), `79A.5` ("kullanıcı onaylayınca günceller"), `80.3` ("dahili pozisyon kaydını sıfırlamak broker pozisyonunu kapatmak değildir") ve `EK-J.1`/`EK-J.4` (`fill_ledger` gerçekleşmiş dolum) kurallarıyla doğrudan çelişmektedir.
4. **Sorunun oluşturabileceği risk:** `MANUAL_PORTFOLIO` veya `SHADOW` modunda kullanıcı henüz satış yapmadan sistemin pozisyonu kapanmış sayıp sonraki günlerde Stop/Risk takibini kesmesi (körlük).
5. **Önerilen çözüm:** Öneri (`Intent`) ile gerçekleşmiş dolum (`Execution / Fill`) ayrıştırılmalıdır: `run_sat_step` yalnızca `PENDING_TRIM` / `PENDING_EXIT` niyeti üretip kaydetmeli; `apply_execution` ise sadece `PAPER` simülasyonunda veya `MANUAL_PORTFOLIO`/`BROKER_CONNECTED` dolum teyidi geldiğinde (`c_norm` net maliyet düşülerek) çağrılmalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** `EK-G.4c` ve `EK-G.2` davranışını `74 İlke 3` ve `80.3` ile uyumlu hâle getirir.
8. **Nasıl doğrulanabileceği:** `MANUAL_PORTFOLIO` modunda `EXIT` önerisi üretilip kullanıcı teyidi girilmediğinde pozisyonun `PENDING_EXIT` olarak aktif kaldığı ve sonraki gün izlenmeye devam ettiği senaryo ile doğrulanır.

---

## 7. ALAN D — ANALİZ VE KARAR MEKANİZMASI BULGULARI

### `BULGU-D01` — `class_probability` WAIT Kapısında Yön (`argmax == BULLISH`) Kontrolünün Eksikliği
1. **İlgili bölüm veya kural:** `Bölüm 76.3` (`L3649`, `L3658–3662`), `Bölüm 78.5` (`L4445`), `Bölüm 77 Adım 8` (`L4162`).
2. **Mevcut durum:** Hem `76.3` hem `78.5` şu kuralı yazar: *"WAIT eşikleri en yüksek sınıf olasılığına uygulanır: `max(P_BULLISH, P_BEARISH, P_NEUTRAL) < 65 → WAIT`."*
3. **Tespit edilen sorun:** Formülde seçilen sınıfın **`BULLISH` olması gerektiği** şartı yoktur! Eğer `Forecast Engine` bir hisse için `P_BEARISH = 0.72, P_NEUTRAL = 0.18, P_BULLISH = 0.10` üretirse `max = 72 >= 65` olduğu için `CLS` kapısından **`PASS` olarak geçer**; hatta `P_NEUTRAL = 0.68` bile `CLS` kapısını geçer! `DIR >= 60` ve `RET >= 55` eşzamanlı sağlanması zorlaşsa bile ufuk farklılıklarında veya model uyumsuzluğunda `CLS` kapısı yanlış yönü durduramaz.
4. **Sorunun oluşturabileceği risk:** Modelin yüksek güvenle `BEARISH` veya `NEUTRAL` beklediği bir senaryoda `CLS_CONF_WAIT` kapısının hiçbir koruma sağlamaması.
5. **Önerilen çözüm:** Kural açıkça:
   `if argmax(P_BULLISH, P_BEARISH, P_NEUTRAL) != "BULLISH" OR P_BULLISH < CLS_CONF_WAIT (65) → WAIT("LOW_CONFIDENCE_CLASS")` şeklinde değiştirilmelidir (Faz-2 short açıldığında simetrik `BEARISH` kontrolü eklenir).
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 76.3` (`L3660`) ve `Bölüm 78.5` (`L4445`) kuralını **doğrudan düzeltir/değiştirir**.
8. **Nasıl doğrulanabileceği:** `(P_BULLISH=0.10, P_BEARISH=0.75, P_NEUTRAL=0.15)` ve `(P_BULLISH=0.20, P_NEUTRAL=0.70, P_BEARISH=0.10)` girdilerinde karar kapısının kesin `WAIT` döndürdüğü doğrulanır.

### `BULGU-D02` — `EK-G.3` İçinde İyimser Varsayılan Değer Atamaları ve `normalize_weights` ile Risk Körleşmesi
1. **İlgili bölüm veya kural:** `Bölüm 78A.5.4` (`L4611–4616`), `Bölüm 77 Adım 5` (`L4151–4156`), `EK-G.3` (`L7647–7681`, `L7702–7704`, `L7729–7730`, `L8154–8165`).
2. **Mevcut durum:**
   - `EK-G.3:compute_trend_score` içinde `ema20`, `sma50`, `sma200` eksikse `close`'a eşitlenir (`s_ma = 0`), `adx14` yoksa `25.0`, `plus_di` yoksa `25.0`, `minus_di` yoksa `20.0` (`+DI > -DI` -> `s_adx = 0`), **`beta_rs` yoksa `+0.01` (sağlıklı yükselen RS -> `s_rs = 0`)** atanır!
   - `compute_regime_score` içinde `vix` eksikse **`18.0`** (sakin piyasa), `regime` bilinmiyorsa `30.0` (`NEUTRAL`) atanır.
   - `evaluate` içinde `target_price` eksikse `entry * 1.15`, `median_spread_20d` eksikse `0.015`, `adv_20` eksikse `50_000_000.0` atanır (`EK-J.5` bunların yasaklanmasını önermiş olsa da `EK-G.3` içinde aktiftir).
   - Ayrıca `S_Volume/Inst` veya `S_Valuation` veri eksikliğinden `None` döndüğünde `normalize_weights` ağırlığı diğer motorlara dağıtır; bu durum bozulan ama verisi gecikmiş bir hissede fundamental riski sıfırlayıp yetersiz veriyi görünmez kılar.
3. **Tespit edilen sorun:** Eksik teknik/makro veride sistem `DATA_MISSING` ile durmak yerine **sistematik olarak iyimser ("her şey yolunda, risk=0") varsayılan değerler uydurmaktadır**. Bu durum hem anti-halüsinasyon ilkesini hem de `83 İlke 1` & `EK-J.5`'i ihlal eder.
4. **Sorunun oluşturabileceği risk:** Veri akışı kısmen kopmuş bir pozisyonda `S_Trend = 0` ve `S_Regime = 10` çıkarak risk skorunu yapay düşürmesi ve gerekli `WATCH`/`TRIM` aksiyonunu bastırması (aşırı iyimserlik yanlılığı).
5. **Önerilen çözüm:** `compute_trend_score`, `compute_momentum_score` ve `compute_regime_score` içindeki tüm iyimser varsayılanlar (`0.01`, `18.0`, `25.0`, `1.15`, `0.015`, `50M`) kaldırılmalı; zorunlu teknik/rejim girdisi eksikse doğrudan `HOLD + SAT_DATA_WARNING` (`DATA_MISSING`) dönülmelidir. `normalize_weights` kullanıldığında audit kaydına `EFFECTIVE_COVERAGE_RATIO` yazılmalı ve aktif ağırlık `< %50` ise `SAT_PARTIAL_DATA_WARNING` üretilmelidir.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `EK-G.3` prototip davranışını değiştirir; `EK-J.5` önerisini zorunlu teknik/rejim girdilerine de genişletir.
8. **Nasıl doğrulanabileceği:** `beta_rs`, `ema20` veya `vix` alanı `None` bırakılan test girdisinde `S_Trend = 0` yerine `SAT_DATA_WARNING` döndüğü kontrol edilir.

### `BULGU-D03` — `ARFEZ_Score` ile `Forecast Engine` (`P10/P50/P90`) Arasında Çapraz Tutarlılık Kapısı Yokluğu
1. **İlgili bölüm veya kural:** `Bölüm 77 Adım 6–8, 13` (`L4158–4179`), `Bölüm 76.3` (`L3645`), `Bölüm 78.1`, `Bölüm 78.5`.
2. **Mevcut durum:** Adım 6 kural bazlı `ARFEZ_Score >= 55` ister; Adım 7–8 `Quantile GBDT` ile `P10/P50/P90` ve 3 olasılık üretir; Adım 10 `P50_net >= %0.2` kontrolü yapar. Ayrıca `76.3` ve `EK-F` içinde hem `DIR_CONF_WAIT: 60`, `RET_CONF_WAIT: 55`, `CLS_CONF_WAIT: 65` hem de tarihsel `CONFIDENCE_WAIT_THRESHOLD: 60` birlikte tutulur.
3. **Tespit edilen sorun:**
   - Kural bazlı motor `STRONG_BULLISH (82)` derken `Forecast Engine` çok zayıf/çarpık dağılım (ör. `P50_net = +0.25%` ama `P10 = -18%`, yani aşırı kuyruk riski) verdiğinde iki motor arasındaki yapısal çelişkiyi yakalayan ve reddeden bir **model-uyumsuzluk (disagreement) kapısı** yoktur.
   - `CONFIDENCE_WAIT_THRESHOLD: 60` anahtarının `RET_CONF_WAIT: 55` varken hâlâ `76.3` ve `EK-F`'te `60` olarak kalması hangi eşikte `WAIT` üretileceği konusunda kafa karışıklığı yaratmaktadır (`55–59` aralığında `0.50` çarpan uygulanmasıyla ismi `WAIT_THRESHOLD` olan bir parametrenin `WAIT` üretmemesi terminolojik tutarsızlıktır).
4. **Sorunun oluşturabileceği risk:** İçsel olarak çelişen iki tahmin motorunun (`ARFEZ_Score` vs `GBDT`) yüksek asimetrik aşağı yönlü riskli (`P10` çok negatif) işlemleri onaylaması.
5. **Önerilen çözüm:** (1) `Adım 8`'e dağılım/uyum kapısı (`|P10| / P50` veya `ARFEZ_Score` vs `Forecast` yön uyuşmazlığında `WAIT("MODEL_CONFLICT")` veya `conflicting_factors` cezası) eklenmeli; (2) `CONFIDENCE_WAIT_THRESHOLD` kaldırılıp yerine `RET_FULL_CONF_THRESHOLD: 60` adı verilmelidir (`RET_CONF_WAIT: 55` ile ayrışır).
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 76.3` ve `EK-F` parametre adını netleştirir, `Bölüm 77 Adım 8`'e yeni tutarlılık kapısı ekler.
8. **Nasıl doğrulanabileceği:** `ARFEZ_Score = 80` iken `P10 = -0.20, P50_net = +0.003` olan dağılımda tutarsızlık/kuyruk uyarısı veya `WAIT` üretildiği test edilir.

### `BULGU-D04` — Ters Korelasyonlu `confidence_score` Formülü ve `PaperTradingGate` Çifte Norm Çatışması
1. **İlgili bölüm veya kural:** `EK-G.3` (`L8237`), `EK-G.4c` (`L8488`), `EK-F` (`L6732–6735` vs `L7021–7031`), `EK-J.2` (`L9265–9295`).
2. **Mevcut durum:** `EK-G.3 L8237` SAT kararının güven skorunu **`100.0 - (exit_risk * 0.5)`** olarak hesaplar; `EK-G.4c L8488` ise `1 - exit_risk / 200` kullanır. Öte yandan `EK-J.2` (`AK-02`) `Q_signal (0.375/0.3125/0.1875/0.125)` + `EXECUTION_FIDELITY_GATE` ve `COHORT_CLOSED_100` taslağını getirmiştir, ancak `EK-F L6732–6735` hâlâ eski `PAPER_MIN_SAT_SIGNALS: 50, MAX: 100` ve `PAPER_MIN_AVG_QUALITY: 0.70` değerlerini taşırken `v7_draft` (`L7027–7028`) `PAPER_QUALITY_LCB95_MIN: null` ve `EXECUTION_FIDELITY_MIN: null` olarak kilitlidir.
3. **Tespit edilen sorun:** `100 - 0.5 * exit_risk` formülü mantıken terstir: `Exit_Risk_Score = 95` olan en kesin ve acil `EXIT` sinyaline `52.5` (düşük güven), `Exit_Risk_Score = 10` olan `HOLD` kararına ise `95.0` (yüksek güven) verir! Üstelik `EK-G.3 L8237` ile `EK-J.2` birbirinden tamamen kopuktur.
4. **Sorunun oluşturabileceği risk:** Çıkış kararı ne kadar güçlüyse karar güveninin o kadar düşük raporlanması; `PaperTradingGate`'te güçlü `EXIT` sinyallerinin kalite ortalamasını düşürmesi.
5. **Önerilen çözüm:** `100 - 0.5 * exit_risk` formülü derhal yürürlükten kaldırılmalı; karar anı güveni `veri tamlığı + aktif alt motor oranı + tetikleyici uyumuna` dayalı `decision_confidence` olarak tanımlanmalı, gerçekleşme sonrası sinyal kalitesi ise yalnızca `ODR-02` onayıyla `EK-J.2` (`Q_signal` & `EF`) üzerinden ölçülmelidir.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `EK-G.3 L8237` ve `EK-G.4c L8488` formüllerini iptal eder; `EK-F` rollout kapılarını tekilleştirir.
8. **Nasıl doğrulanabileceği:** `Exit_Risk_Score = 95` olan bir `EXIT` kararının `decision_confidence` değerinin `Exit_Risk_Score = 66` sınırındaki karardan düşük çıkmadığı kontrol edilir.

### `BULGU-D05` — `PYRAMID_CANDIDATE` Etiketi ile `Bölüm 77 Adım 13` ve `ENABLE_PYRAMIDING: false` Çelişkisi
1. **İlgili bölüm veya kural:** `Bölüm 77 Adım 13` (`L4175`, `L4181–4183`), `EK-F` (`L6726`), `EK-G.4c` (`L8448`), `EK-J.5` (`L9374`).
2. **Mevcut durum:** `EK-F` ve `77 Adım 13` piramit alımı kapalı tutar (`ENABLE_PYRAMIDING: false`, `BUY_CANDIDATE` yalnızca "açık pozisyon yok" iken üretilir). Ancak `EK-G.4c:PortfolioCoordinator.resolve_action` (`L8448`) açık pozisyonda `sat_decision.action == "HOLD"` ve `al_action == "BUY_CANDIDATE"` geldiğinde hâlâ `"PYRAMID_CANDIDATE"` döndürmektedir (`run_sat_step` `L8508` ayrıca `current_weight` parametresini bile geçirmez, `0.0 < 0.07` ile her zaman tetikler!).
3. **Tespit edilen sorun:** Kanonik karar sözlüğünde bulunmayan bir aksiyon etiketi referans koordinatörde üretilmektedir; bu durum `Bölüm 83 İlke 1 & 2`'ye aykırıdır.
4. **Sorunun oluşturabileceği risk:** Ajanın veya raporlayıcının piramit alım yasaklı Faz-1'de ek alım önerisi (`PYRAMID_CANDIDATE`) üretmesi.
5. **Önerilen çözüm:** `ODR-05` (`EK-M`) doğrultusunda `EK-G.4c L8448` güncellenerek `ENABLE_PYRAMIDING == false` iken açık pozisyonda `HOLD` (`PYRAMIDING_DISABLED_PHASE_1`) döndürülmeli ve `77 Adım 13` notundaki geçici "`BUY_CANDIDATE` kapsamında değerlendirilmeli" ibaresi kaldırılmalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** `77 Adım 13 REV-D Notu` (`L4181`) ile `EK-G.4c L8448` davranışını değiştirir ve `EK-J.5` ile hizalar.
8. **Nasıl doğrulanabileceği:** Açık pozisyon + `HOLD` + `al_action="BUY_CANDIDATE"` girdisinde koordinatörün `HOLD` döndürdüğü doğrulanır.

---

## 8. ALAN E — YAPAY ZEKÂ AJANLARI YÖNETİŞİMİ, ROL SINIRLARI VE ÇAPRAZ DENETİM BULGULARI

### `BULGU-E01` — Tek Ajanlı (`Google/Gemini`) vs 4 Ajanlı (`87.2` / `EK-F`) Mimari Çelişkisi ve Denetçi Ajanın En Zayıf Halka Yapılması
1. **İlgili bölüm veya kural:** `Başlık L5`, `EK-K` (`L9471`), `Bölüm 76.6`, `Bölüm 87.2` (`L6299–6305`), `EK-F llm_budget:` (`L6645–6659`).
2. **Mevcut durum:**
   - Belge başlığı (`L5`) ve `EK-K` (`L9471`) güncel sentez, karar ve doğrulama sorumlusunun **tek başına `Google/Gemini`** olduğunu, 7 ajanlı çapraz denetimin artık yapılmadığını ilan eder.
   - Buna karşın `KISIM VI` içindeki aktif `Bölüm 87.2` (`L6301–6305`) ve `EK-F` (`L6654–6658`) hâlâ **4 aktif ajan (`KIMI: 0.40`, `GEMINI: 0.30`, `DEEPSEEK: 0.20`, `CLAUDE: 0.10`)** tanımlar ve bütçe tükenmesinde kesme sırasını **`AGENT_BUDGET_CUTOFF_ORDER: ["CLAUDE", "DEEPSEEK", "GEMINI", "KIMI"]`** olarak verir.
3. **Tespit edilen sorun:**
   - **Çelişkili mimari beyan:** Aktif sistem tek ajanlı mı, dört ajanlı mı? Şartnamenin başı ile sonu (`EK-K` vs `87.2/EK-F`) birbiriyle çelişmektedir.
   - **Akran denetimi (Peer Review) yokluğu:** Güncel tek ajanlı `Google/Gemini` modelinde, aynı ajanın hem kanıt çıkarıp hem kendi çıkarımını ve tutarlılığını "doğrulaması" yapısal olarak **tek-model doğrulama yanlılığına (confirmation bias) ve ortak kör noktalara** yol açar; bağımsız hata yakalama katmanı yoktur.
   - **Ters bütçe/kesme önceliği (4-ajanlı modda):** Araştırma üreticisi `KIMI` (%40) son kesilirken, mimari/mantık denetçisi rolündeki `CLAUDE` yalnızca %10 bütçe alır ve **bütçe sıkışmasında ilk devre dışı bırakılan ajandır**! Yani sistem araştırma üretmeye devam edip denetimi kapatır.
4. **Sorunun oluşturabileceği risk:** Halüsinasyon, kaçırılan bilanço dipnotu veya hatalı sentezin ikinci bir bağımsız kontrol olmadan doğrudan karar akışına girmesi; bütçe sınırında doğrulama katmanının devre dışı kalması.
5. **Önerilen çözüm:**
   - Eğer güncel model tek sağlayıcı (`Google/Gemini`) üzerinden yürütülecekse, `87.2` ve `EK-F` buna göre tekilleştirilmeli **ancak mutlaka izole iki ayrı ajan rolü** zorunlu kılınmalıdır: **Üretici/Araştırmacı Rol (`Analyst`)** vs **Bağlamdan Yalıtılmış Şeytanın Avukatı / Denetçi Rol (`Red-Team Verifier`)** — sadece ham kaynak ve karşıt tez üzerinden bağımsız doğrulama yapmalı, ilk üretici gerekçesini görmeden reddetme/şüphe üretmelidir.
   - Çoklu ajan (`87.2`) korunacaksa `AGENT_BUDGET_CUTOFF_ORDER` tersine çevrilerek doğrulama bütçesi korunmalıdır (araştırma kesilir, denetim kesilmez).
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 87.2`, `EK-F` `llm_budget:` ve `EK-K` arasındaki doğrudan çelişkiyi çözer; `AGENT_BUDGET_CUTOFF_ORDER` kuralını değiştirir.
8. **Nasıl doğrulanabileceği:** Aynı kasıtlı hata enjekte edilmiş (ör. eksik dipnot / çelişkili marj) bir vaka hem üretici hem bağımsız denetçi rolünden geçirilerek denetçinin hatayı yakalayıp `DATA_CONFLICT` / `WAIT` ürettiği gösterilir.

### `BULGU-E02` — "Ajanlar Sayısal Hesap Yapamaz" İlkesi ile Formülsüz Faktörlerin Yarattığı Paradoks
1. **İlgili bölüm veya kural:** `Bölüm 74 İlke 4` (`L3507`), `Bölüm 87.2` (`L6301`), `Bölüm 78.1` (`L4331–4344`), `Bölüm 76.12` (`L4118`).
2. **Mevcut durum:** `74 İlke 4` ve `87.2` yapay zekâ ajanlarının *"yalnızca araştırma/kanıt çıkarımı yapacağını; asla sayısal hesaplama yapamayacağını"* söyler. Öte yandan `76.12` ajandan JSON çıktısında `impact_direction` ve `confidence` ister; `Bölüm 78.1`'de ise `%43` ağırlıklı `S_macro`, `S_sector`, `S_sent` faktörleri için hiçbir deterministik formül yoktur (`BULGU-A01`).
3. **Tespit edilen sorun:** Mevcut aşamada (yazılım motorları henüz kurulmamışken) analiz ve puanlamayı ajanlar yürütmektedir; ancak ajanlara hem "sayısal hesap yapma" denip hem de `%43`'lük skorun formülü verilmediği için ajan **kendi kafasından sayısal puan veya yorum üretmek** zorunda kalır. Bu, rol sınırının kağıt üstünde kalmasına neden olur.
4. **Sorunun oluşturabileceği risk:** Ajanın kanıt çıkarımı yerine serbest metin içi sayısal tahmin/puan uydurması (halüsinasyon riski) ve farklı çalıştırmalarda kayan skorlar.
5. **Önerilen çözüm:** Ajan çıktısı katı biçimde **yapılandırılmış kanıt & rubrik etiketleriyle** (`evidence_quote`, `source_date`, `direction ∈ {-1, 0, +1}`, `severity ∈ {LOW, MED, HIGH}`, `unverified_claim: bool`) sınırlandırılmalı; ajan hiçbir aşamada nihai ağırlıklı skor veya fiyat hedefi hesaplamamalı, açık formül/hesap tablosu aracılığıyla mekanik olarak puanlanmalıdır.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 76.12` JSON şemasını ve `Bölüm 78.1` girdi sözleşmesini netleştirir; `74 İlke 4` ile uyumlu hâle getirir.
8. **Nasıl doğrulanabileceği:** Ajan JSON çıktısında serbest sayısal skor/hedef fiyat alanlarının yasaklanıp sadece kanıt-alıntılı kategorik etiketlerin kabul edildiği şema denetimiyle doğrulanır.

### `BULGU-E03` — `8 *_PROMPT.md` Dosyası ve `A0–A7` Görev Belgelerinin `v7.0` ile Senkron Olmaması
1. **İlgili bölüm veya kural:** `AK-10` (`L9462–9465`), `EK-I.3` (`V8-30`, `V8-31` — `L9216–9217`), `EK-M` (`ODR-10` — `L9576`).
2. **Mevcut durum:** Şartnamenin kendisi (`AK-10`), depodaki `8` prompt dosyasının (`CLOUDE_PROMPT.md`, `ChatGPT_PROMPT.md`, `DEEPSEEK_PROMPT.md`, `GEMINI_PROMPT.md`, `GROK_PROMPT.md`, `KIMI_PROMPT.md`, `QWEN_PROMPT.md`, `ZAI_PROMPT.md`) ve `A0–A7` görev belgelerinin hâlâ **`ARFEZ AI v6.2.1`** başlıkları, eski `IMPLEMENTED` iddiaları, `CLOUDE` (`A4` vs `A7` Red Team) rol belirsizliği ve "ajan vs modül" terminoloji karmaşası taşıdığını açıkça belirtmektedir.
3. **Tespit edilen sorun:** Ajanları fiilen yönlendiren işletim talimatları (`*_PROMPT.md` ve `A0–A7`) güncel `v7.0` şartnamesiyle uyumsuzdur. Ajan hangi belgeye göre çalıştırılırsa ona göre eski eşikleri, eski rolü veya yanlış tamamlanma statülerini devralacaktır.
4. **Sorunun oluşturabileceği risk:** Ajanların eski `v6.2.1` eşikleriyle çalışması, var olmayan modülleri "tamamlandı" varsayması veya yanlış rol sınırında (`A4` vs `A7`) karar üretmesi.
5. **Önerilen çözüm:** `v7.0` ana şartname temizliği tamamlanır tamamlanmaz tüm `*_PROMPT.md` ve `A0–A7` belgeleri `ARFEZ_AI_v7.0` tek doğruluk kaynağına göre güncellenmeli; kullanılmayan çoklu-ajan promptları açıkça `ARCHIVED_HISTORICAL` olarak işaretlenmelidir.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** Şartnamedeki formülleri değiştirmez; ajan yürütme talimatlarını `v7.0` ile hizalar (`EK-M` `Faz-0/AK-10`).
8. **Nasıl doğrulanabileceği:** Aktif ajan promptunun yalnızca `ARFEZ_AI_v7.0` referans verdiği, eski `v6.2.1` ve sahte `IMPLEMENTED` ibarelerinin sıfırlandığı kontrol edilir.

### `BULGU-E04` — Çelişen Kanıt Çözümleme (`conflicting_factors`) ve Yapay Uzlaşı Önleme Mekanizmasının Bağlayıcı Olmaması
1. **İlgili bölüm veya kural:** `Bölüm 87.3` (`L6307–6315`), `Bölüm 76.12` (`L4118`), `EK-K` (`L9475–9484`).
2. **Mevcut durum:** `87.3` her audit kaydında `reasons_top3`, `bear_case`, `conflicting_factors` ve `invalidation_conditions` ister. `76.12` `evidence[]` boşsa `WAIT("DATA_QUALITY")` üretir.
3. **Tespit edilen sorun:** `conflicting_factors` ve `bear_case` alanlarının **karar kapısı üzerinde hiçbir bağlayıcı kuralı yoktur**; yalnızca metinsel kayıt alanlarıdır. Ayrıca iki kaynak/ajan veya teknik vs temel sinyaller doğrudan zıt düştüğünde ("uzlaşma mı zorlanıyor yoksa belirsizlik nedeniyle pozisyon küçültme/WAIT mi tetikleniyor?") deterministik bir `CONFLICT_PENALTY` veya `WAIT("EVIDENCE_CONFLICT")` kuralı tanımlı değildir.
4. **Sorunun oluşturabileceği risk:** Ajanın `bear_case` kutusunu zayıf/formalite cümlelerle doldurup (`compliance theater`) yüksek puanlı boğa tezini onaylaması (hata bastırma ve yapay uzlaşı).
5. **Önerilen çözüm:** Ajan `bear_case` içinde tanımladığı her bir geçersizleşme koşulunun (`invalidation_condition`) güncel veriyle tetiklenip tetiklenmediğini açık `boolean` kontrol listesine bağlamalı; yüksek güvene sahip zıt birincil kanıt varsa (`CONFLICT` durumu) en azından boyut çarpanı `0.50` veya `WAIT("EVIDENCE_CONFLICT")` uygulanmalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 87.3` alanlarını salt log alanı olmaktan çıkarıp karar akışıyla (`Bölüm 77`) ilişkilendirir.
8. **Nasıl doğrulanabileceği:** Aynı şirkete ait olumlu fiyat momentumu ile olumsuz SEC 8-K/10-Q uyarısı verildiğinde `CONFLICT` işaretlenip boyut kısıtlaması veya `WAIT` üretildiği doğrulanır.

---

## 9. ALAN F & G — MATEMATİKSEL DOĞRULUK, ŞARTNAME BÜTÜNLÜĞÜ, DENETİM İZİ VE HATA ÖNLEME BULGULARI

### `BULGU-FG01` — `Bölüm 79.2` İçinde `c_norm` Slippage Birim Çelişkisi (`200×` Maliyet Hatası)
1. **İlgili bölüm veya kural:** `Bölüm 79.2` (`L4736`, `L4751` vs `L4823–4825`), `EK-F` (`L6619`).
2. **Mevcut durum:**
   - `Bölüm 79.2` üst blokta (`L4736`, `L4751`) ve `EK-F` (`L6619`) içinde doğru biçimde:  
     `c_norm_usd = (Spread_avg_usd / 2.0) + (0.0005 * Entry) + commission_usd_per_share` (`5 bp * Entry`, ölçek değişmez) yazar.
   - Ancak **aynı bölümün 85 satır altında (`L4823–4825`)** tam tersi yazar:  
     `0.0005: sabit slippage varsayımı (USD/pay) — Bölüm 9.7'deki "5 bp" karşılığıdır.`  
     `c_norm = Spread/2 + 0.0005 + komisyon # USD/pay`
3. **Tespit edilen sorun:** `0.0005` oran (`5 bp`) iken `L4823–4825`'te fiyatla (`Entry`) çarpılmadan doğrudan `USD/pay` (`0.05 cent`!) olarak toplanmıştır. Örneğin `Entry = $200` hissesinde `5 bp` slippage `$0.10/pay` iken düz metin formülü `$0.0005/pay` verir — tam **`200 kat` eksik slippage**!
4. **Sorunun oluşturabileceği risk:** `Q_planned`, `Q_gap`, `Effective_RR_Net` ve `P50_net` hesaplarında işlem maliyetlerinin ciddi biçimde düşük hesaplanması ve aslında negatif net beklentili işlemlerin onaylanması.
5. **Önerilen çözüm:** `L4823–4825` satırları derhal `0.0005 * Entry` (`SLIPPAGE_BP * Entry` USD/pay) olarak düzeltilmeli ve `L4752` ölçek değişmezliği testine (`Entry` 10× artınca `c_norm_usd` slippage bileşeni 10× artar) bağlanmalıdır.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 79.2` içindeki kendi kendiyle çelişen eski `v6.1` kalıntısını düzeltip `L4736` ve `EK-F L6619` ile tekilleştirir.
8. **Nasıl doğrulanabileceği:** `Entry = $200, Spread = $0.04, Komisyon = $0.005` için `c_norm_usd = 0.02 + 0.10 + 0.005 = $0.125/pay` (`c_round_trip = $0.250/pay`) çıktığı doğrulanır.

### `BULGU-FG02` — Tek Doğruluk Kaynağı (SSOT) Parçalanması: `REV-D` Çekirdeği vs `REV-E` (`null == LOCKED`) Taslak Katmanı
1. **İlgili bölüm veya kural:** `Bölüm 76` girişi (`L3584`), `Bölüm 83 İlke 1, 2, 4` (`L5896–5899`), `EK-F` (`L6881`, `L6998–7064`), `EK-J`, `EK-M`, `EK-O`.
2. **Mevcut durum:** `Bölüm 76` *"Bu bölüm sistemin tek doğruluk kaynağıdır"* der; `Bölüm 83 İlke 2 & 4` *"Aynı işlev için iki aktif kural bulunmayacak; her parametrenin tek bir aktif değeri olacak"* hükmünü koyar. Ancak `v7.0` içinde `KISIM VI` + `EK-F` ana blokları `REV-D` değerlerini korurken, `EK-J` + `EK-O` (`REV-E` kapatmaları) + `EK-F.v7_draft_proposals_pending_owner_approval` (`REV_E_RECOMMENDATIONS_ACTIVE: false`, `17` eşik `null`) ikinci bir normatif katman oluşturmaktadır.
3. **Tespit edilen sorun:** En az **6 kritik konuda** (`LIVE_EXECUTION` PKI vs RBAC, `PaperTradingGate` 50/75/100 vs Cohort-100/LCB95/EF, `TRIM` `fill_ledger` vs 1g cooldown, `ROUND_UP_REMAINING: true` vs `clearing`, `±3` histerezis 1 vs 2 EOD, `Data Sanity Guard` `MAD_60` vs yokluğu) doküman iki farklı norm taşır. Ayrıca `Bölüm 76` üst başlığında *"Bu dosyada olmayan hiçbir eşik kodda kullanılamaz"* denirken `EK-G.3` içinde `1.15`, `0.015`, `50_000_000`, `0.999`, `10.0`, `100 - 0.5*exit_risk` gibi `EK-F` dışı sabitler hâlâ gömülüdür.
4. **Sorunun oluşturabileceği risk:** Ajanların veya ileride geliştiricilerin hangi parametreyi/kuralı esas alacağını şaşırması; `null == LOCKED` politikası sıkı uygulanırsa `AK-01/02/04/05/07` kapılarının kilitlenmesi, uygulanmazsa eski hatalı `REV-D` varsayılanlarının devreye girmesi.
5. **Önerilen çözüm:** Proje Sahibi / Risk Komitesi `EK-M` `ODR-01..08` kararlarını imzaladıktan sonra `v7_draft` ayrımı kaldırılmalı, tüm onaylı değerler doğrudan `KISIM VI` ve `EK-F` ana bloklarına tek aktif kural olarak işlenmeli ve `EK-G` prototiplerindeki tüm magic number'lar temizlenmelidir.
6. **Öncelik:** **Kritik**
7. **Önerinin mevcut tasarıma etkisi:** `KISIM VI` ile `EK-J/M/O` arasındaki ikili yapıyı tek SSOT belgesine indirger (`Bölüm 83` uyumu).
8. **Nasıl doğrulanabileceği:** `EK-F` içinde `null` taslak parametresi ve `KISIM VI` ile çelişen paralel karar notu kalmadığı çapraz kontrolle doğrulanır.

### `BULGU-FG03` — Negatif EPS/FCF Durumunda `79A.3` Temel Tez Çöküşünün Sessizce Atlanması ve `36/31/34` Şema Ayrışması
1. **İlgili bölüm veya kural:** `Bölüm 79A.3` (`L5107`), `EK-G.3` (`L7977–7989`), `Bölüm 80A.6` (`L5538–5563`), `EK-J.5` (`L9365–9368`).
2. **Mevcut durum:**
   - `Bölüm 79A.3` (`L5107`) negatif EPS/FCF'de `ROIC` yerine `EV/Sales` ve gelir büyümesi ivmesi kullanılacağını belirtir; ancak ne `79A.3` içinde eşik formülü verilmiştir ne de `EK-G.3` (`L7977`) `roic_curr is None` durumunda alternatif kontrol çalıştırır.
   - `Bölüm 80A.6` (`L5538`) `PositionState` kontratını **`24` kolon** olarak verirken `80A.1` **`33` alan**, `EK-J.5` **`36` alan** (`SatDecision 31`, `SatAuditEvent 34`) tanımlar; `EK-G.4c` ise yalnızca **`5`** audit alanı yazar.
3. **Tespit edilen sorun:** Negatif EPS/FCF'li bir şirketin temel tezi çöktüğünde (`ROIC = None` veya anlamsız), `79A.3` kesicisi hiç tetiklenmez. Şema sözleşmelerinde ise `24` vs `33` vs `36` alan uyuşmazlığı sürer.
4. **Sorunun oluşturabileceği risk:** Yüksek büyüme hikâyesiyle alınmış zarar eden şirketlerde temel bozulma hâlinde zorunlu `EXIT` kesicisinin çalışmaması; ajan ve rapor şemalarının eksik alan üretmesi.
5. **Önerilen çözüm:** `79A.3`'e negatif EPS/FCF için açık deterministik kesici formülü (`Brüt Marj daralması AND Gelir Büyümesi < %10 veya 2 çeyrek ardışık yavaşlama AND Yüksek Hacimli 50-SMA/21-EMA kırılımı → EXIT`) yazılmalı; `80A.6` `24` kolonlu eski prototip şeması `36 / 31 / 34` kanonik şemayla güncellenmelidir.
6. **Öncelik:** **Yüksek**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 79A.3` edge-case'ini formülize eder ve `80A.6` ile `EK-J.5` şemalarını tekilleştirir.
8. **Nasıl doğrulanabileceği:** `roic_curr = None` ve negatif FCF'li bir şirkette brüt marj daralması + büyüme çöküşü + hacimli 50-SMA kırılımıyla `FUNDAMENTAL_THESIS_COLLAPSE` üretildiği ve şema alan sayılarının `36 / 31 / 34` olduğu doğrulanır.

### `BULGU-FG04` — Örnek JSON Aritmetik Sapması, Histerezis Teyit Belirsizliği ve Kalıntı Referanslar
1. **İlgili bölüm veya kural:** `Bölüm 77A` JSON (`L4274`, `L4298`, `L4317`), `EK-L VER-05` (`L9524`), `EK-F` (`L7048`), `EK-J.5` (`L9373`).
2. **Mevcut durum:**
   - `77A` örnek JSON'da `current_price=94.20`, `highest_price_since_entry=100.10` iken `drawdown_from_peak_pct` değeri `-5.80` yazılmış (doğrusu `-5.8941% → -5.89`, `EK-L VER-05` kendisi sapmayı notlamış ama JSON'u düzeltmemiştir!).
   - Aynı JSON'da `L4298` `"Forward Risk/Reward dropped to 1.15"` metnini korur (oysa `EK-J.5` `Forward_RR` ve `Effective_RR_Net` ayrımında keyfi `1.15` eşiğinin koruyucu satışı engellememesi gerektiğini vurgular).
   - `HYSTERESIS_CONFIRM_EOD_BARS` (`1` vs `2` resmi NYSE EOD kapanışı) `null` (`OWNER_APPROVAL_REQUIRED`) bırakılmıştır.
3. **Tespit edilen sorun:** Örnek sözleşme içinde düzeltilmemiş aritmetik hata (`-5.80` vs `-5.89`) ve tanımsız `1.15` eşiği kalması örnekten öğrenen ajanların yanlış hesap kalıpları kopyalamasına yol açar; `1` vs `2` bar histerezis belirsizliği FP/FN dengesini açık bırakır.
4. **Sorunun oluşturabileceği risk:** Örnek JSON'un referans alınması sonucu yanlış yuvarlama/yüzde hesabı veya `Forward R/R` yanlış yorumu; histerezis kapanış kuralında tutarsızlık.
5. **Önerilen çözüm:** `77A` JSON'daki `-5.80` değeri `-5.89` olarak güncellenmeli, `L4298` `Forward_RR_Net` formülüyle ilişkilendirilmeli ve `ODR-06` ile `HYSTERESIS_CONFIRM_EOD_BARS` (`1` resmi EOD kapanışı mı `2` ardışık resmi EOD kapanışı mı) kesinleştirilmelidir.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** `Bölüm 77A` örnek kontratındaki sayısal hatayı giderir ve `ODR-06` kararını kapatır.
8. **Nasıl doğrulanabileceği:** `77A` JSON içindeki tüm türetilmiş alanların (`unrealized_pnl_pct`, `drawdown_from_peak_pct`, `profit_floor_price`, `r_gain`) Python/aritmetik doğrulamadan `%100 PASS` aldığı teyit edilir.

### `BULGU-FG05` — Denetim İzi (`audit_trail`) Parçalanması ve FP/FN Kalibrasyon Körlüğü
1. **İlgili bölüm veya kural:** `Bölüm 74 İlke 9` (`L3517`), `Bölüm 77A Adım 10` (`L4257`), `Bölüm 87.3` (`L6309`), `EK-F` (`L6901–6936`), `EK-G.4c` (`L8486–8489`).
2. **Mevcut durum:** Şartname `34` zorunlu SAT audit alanı, `prev_hash`/`record_hash` SHA-256 zinciri ve `OOS_FORECAST`/`OOS_TRADE` kayıtlarını zorunlu tutar. Ancak `EK-G.4c` akışında `34` alanın yalnızca `5`'i üretilmektedir (`V8-10`); ayrıca `Data Sanity Guard`, `Exit_Risk_Score` ve `Signal_Quality` eşiklerinin yanlış pozitif (FP — gereksiz `TRIM/HOLD` alarmı) ve yanlış negatif (FN — kaçırılan çöküş/bozuk bar) oranlarını izleyen sistematik bir FP/FN geri besleme döngüsü sadece Faz-2/Faz-3 genel metriklerine bırakılmıştır.
3. **Tespit edilen sorun:** Mevcut ajan süreçlerinde bir karar reddedildiğinde veya karantinaya alındığında bunun sonradan FP mi yoksa doğru koruma mı olduğunu sınıflandıran yapılandırılmış bir **Karar Sonrası Geriye Dönük Denetim (Post-Mortem FP/FN Tagging)** protokolü tanımlı değildir.
4. **Sorunun oluşturabileceği risk:** Aşırı sıkı eşiklerin sessizce tüm sinyalleri `WAIT`/`HOLD`'a boğması (yüksek FN / fırsat maliyeti) veya gevşek eşiklerin bozuk/yanlış sinyalleri geçirmesi (yüksek FP) durumlarının geç fark edilmesi.
5. **Önerilen çözüm:** Ajan-temelli denetim kayıtlarına her `WAIT` / `DATA_SANITY_GUARD` / `EXIT` kararı için `T+5` ve `T+20` sonrasında `FP` / `FN` / `TP` etiketleme kuralı eklenmeli ve `audit_trail` şeması tek `34` alanlı kanonik yapıya bağlanmalıdır.
6. **Öncelik:** **Orta**
7. **Önerinin mevcut tasarıma etkisi:** Mevcut `audit_trail` ve `OOS_FORECAST` kayıtlarına geri-besleme etiketi ekler.
8. **Nasıl doğrulanabileceği:** Geçmiş örnek karar setinde `WAIT` ve `QUARANTINE` olaylarının `T+10` sonrasında yanlış alarm / doğru koruma oranlarının raporlanabildiği doğrulanır.

---

## 10. DENETİM KAPSAMINDAKİ 10 KRİTİK SORUYA DOĞRUDAN YANITLAR

1. **Finansal analiz ve değerleme yaklaşımı gerçekçi, tutarlı ve sektöre duyarlı mı?**  
   **Hayır (`YETERSİZ`).** FCF kalitesi ve SBC çift sayım kilidi (`78.4`) iyi düşünülmüş olsa da `ARFEZ_Score`'un `%43`'ü (`S_macro`, `S_sector`, `S_sent`) formülsüzdür; `S_fund` (`78.3`) negatif skorlama ve borç/runway disiplininde ağır açıklar taşır; banka/sigorta/GYO'larda geçersiz oranlar uygulanır; `KISIM VI`'da `WACC` formülü ve `Leasing/NCI/Preferred` köprüsü eksiktir.
2. **Veri kalitesi, PIT disiplini, kurumsal aksiyonlar ve kaynak doğrulaması yeterli mi?**  
   **Kısmen yeterli (`KISMEN YETERLİ`).** `available_at <= decision_time` kuralı, L2/L3 yoksa `"INFERRED"`/`"UNKNOWN"` dürüstlüğü ve `EK-J.7` merkezlenmiş `MAD_60` tasarımı sağlamdır; ancak `EK-J.7` ana `80A.4` ve `EK-F`'te hâlâ pasiftir (`null == LOCKED`), proxy spread iki yerde `10×` farklı tanımlıdır, ADR/FX normalizasyonu formülize edilmemiştir ve canlı SEC/portföy verileri (`GOOGL/DDOG/META/SKHY`) `DOĞRULANAMADI` statüsündedir.
3. **Risk yönetimi (piyasa, sektör, likidite, borç/refinansman, kur/makro, stres testi ve sermaye koruma) açıklarını kapatıyor mu?**  
   **Kısmen yeterli (`KISMEN YETERLİ`).** 5 durumlu Kill Switch, Stop monotonluğu, Tarihsel VaR/ES, Intraday Collar ve Çift Cezalandırma Yasağı güçlüdür. Ancak `EK-G.3`'teki ters aksiyon önceliği ve cooldown hatası (`BULGU-C01`), `KISIM VI`'da borç vade/refinansman/ICR/runway ve FX/enflasyon/vergi kontrollerinin bulunmaması ile `79A.4` (`ceil` vs `EXIT`) çelişkisi kritik boşluklardır.
4. **Karar mekanizması kanıta dayalı mı, yetersiz veride durabiliyor mu, iyimserlik/kötümserlik yanlılığı taşıyor mu?**  
   **Hayır (`YETERSİZ`).** `class_probability` kapısı yön (`argmax == BULLISH`) kontrolü yapmaz (`%70 BEARISH` geçebilir); `EK-G.3` eksik veride durmak yerine iyimser varsayılanlar (`beta_rs=+0.01`, `vix=18`, `1.15`, `50M`) atar; `ARFEZ_Score` ile `Forecast Engine` çapraz çelişki kapısı yoktur; `43%` formülsüz alanda ajan iyimserliği kontrolsüzdür.
5. **Formüller, birimler, çarpanlar, eşikler ve matematiksel kurallar kendi içinde tutarlı ve uç durumlara dayanıklı mı?**  
   **Hayır (`YETERSİZ`).** `Bölüm 79.2` içinde `c_norm` prose vs kod `200×` birim hatası, `78.3` `EBITDA <= 0` süreksizliği, `Val_Z` dip/turnaround çarpan şişmesi, `confidence_score = 100 - 0.5*exit_risk` ters korelasyonu ve `77A` JSON `-5.80` vs `-5.89` sapması mevcuttur. (`EK-O.3` ve `EK-L` `AK-02/03/04/07` formüllerini düzeltmiş olsa da bunlar `KISIM VI`'ya işlenmemiştir.)
6. **Çoklu ajan / tek ajan yapısı rol sınırlarını ve hata yakalamayı sağlıyor mu?**  
   **Hayır (`YETERSİZ`).** Belge başı ve `EK-K` tek ajanlı **`Google/Gemini`** modeli derken `87.2` ve `EK-F` 4 ajanlı yapı tanımlar; 4-ajanlı planda denetçi `CLAUDE` %10 bütçeyle ilk kesilen ajandır; `8 *_PROMPT.md` ve `A0–A7` belgeleri `v6.2.1`'de kalmıştır.
7. **Ajanların kendi kendini ve birbirini denetleme, halüsinasyon/uydurma veri engelleme ve yanlış uzlaşmayı önleme mekanizmaları yeterli mi?**  
   **Hayır (`YETERSİZ`).** `UNTRUSTED_DATA` izolasyonu (`76.12`) ve sahte sayı yazmama disiplini (`EK-J.6`, `EK-L`) iyidir; fakat tek ajanlı güncel düzende bağımsız akran denetimi (peer verification) yoktur, `bear_case`/`conflicting_factors` alanları bağlayıcı karar kapısına bağlı değildir ve formülsüz `%43`'lük alan ajanı sayı/puan tahminine zorlar.
8. **Ana şartname (`KISIM VI` + `EK-F`), gömülü tasarım (`EK-G`) ve `REV-E` kapatma ekleri (`EK-J`, `EK-M`, `EK-O`) tek doğruluk kaynağı oluşturuyor mu?**  
   **Hayır.** `KISIM VI`/`EK-F` (`REV-D`), `EK-G` (prototip magic number'lar + öncelik bug'ları) ve `EK-J/M/O` (`REV-E` `null == LOCKED` taslakları) arasında çözümlenmemiş 6 ana alanda ikili norm çakışması vardır. Ayrıca `77 Adım 4` hâlâ `SUPERSEDED` sayılan `Bölüm 61.16`'ya atıf yapar.
9. **Kontrol, denetim izi (`audit_trail`), hata durdurma (`stop-on-fail`) ve FP/FN mekanizmaları operasyonel olarak güvenilir mi?**  
   **Kısmen yeterli (`KISMEN YETERLİ`).** 8 güvenlik kilidi, `WAIT("DATA_QUALITY")`, `Kill Switch` katmanları ve `34` alanlı audit sözleşmesi güçlü bir çerçevedir; ancak `EK-G.4c` yalnızca 5 audit alanı üretip dolum onayı olmadan pozisyonu kapatmakta, `Data Sanity Guard` sıçrama eşikleri `null` beklemekte ve FP/FN post-mortem geri beslemesi eksik kalmaktadır.
10. **Mevcut haliyle `ARFEZ AI v7.0` ajan-temelli araştırma ve karar destek süreçlerinde güvenle kullanılabilir mi; kullanılmadan önce hangi kritik düzeltmeler şarttır?**  
    **Doğrudan güvenle kullanılamaz; yalnızca deneysel/taslak analiz çalışması yapılabilir.** Kullanım öncesi `Kritik` sınıfındaki 10 bulgunun tamamı (`c_norm` birim hatası, `class_probability` `argmax` hatası, `EK-G.3` öncelik/cooldown/iyimser-default hataları, `%43` formülsüz faktörler, `78.3` borç/runway eksikliği, `EK-J.7` Data Sanity Guard birleştirmesi, tek/çoklu ajan + bağımsız denetçi rolü ve SSOT `REV-D/REV-E` birleşimi) kapatılmalıdır.

---

## 11. ÖNCELİKLENDİRİLMİŞ DÜZELTME VE OLGUNLAŞTIRMA YOL HARİTASI

*(Not: Aşağıdaki düzeltmeler şartname ve ajan süreçleri içindir; yazılım inşa adımları puan dışı "Kavramsal Uygulama Fazı Gereksinimi" olarak ayrılmıştır.)*

### Faz A — Acil Şartname ve Matematik Blokajlarını Kaldırma (`Kritik` — Go/No-Go Öncesi Şart)
1. **`c_norm` Birim Hizalaması (`BULGU-FG01`):** `Bölüm 79.2 L4823–4825` satırlarını `0.0005 * Entry` olarak düzelt.
2. **`class_probability` Yön Şartı (`BULGU-D01`):** `76.3` ve `78.5`'e `argmax == BULLISH` koşulunu ekle.
3. **`%43` Formülsüz Faktörler & Ajan Sınırı (`BULGU-A01`, `BULGU-E02`):** `S_macro`, `S_sector`, `S_sent` için deterministik rubrik/formül yaz; ajan çıktısını yalnızca yapılandırılmış kanıt/etiketle sınırla.
4. **`S_fund` & Borç/Runway Disiplini (`BULGU-A02`, `BULGU-C02`):** `78.3` negatif puanlama, `ICR < 1.5x`, refinansman duvarı ve `Cash Runway` kapılarını ekle.
5. **Gömülü Referans Motoru Mantık Düzeltmeleri (`BULGU-C01`, `BULGU-D02`):** `EK-G.3` aksiyon önceliğini `EXIT > TRIM_75 > TRIM_50 > TRIM_25 > WATCH > HOLD` yap; iyimser varsayılanları (`beta_rs=0.01`, `vix=18`, `1.15`, `50M`) silip `DATA_MISSING` kuralını uygula.
6. **SSOT ve `Data Sanity Guard` Birleştirmesi (`BULGU-B01`, `BULGU-FG02`):** `EK-M` `ODR-01..08` kararlarını imzalayıp `EK-J` & `EK-F.v7_draft` kurallarını doğrudan `KISIM VI` + `EK-F` ana bloklarına tek norm olarak birleştir.
7. **Bağımsız Ajan Denetimi Tasarımı (`BULGU-E01`):** Tek `Google/Gemini` vs 4-ajan çelişkisini kaldır; izole `Analyst` + bağlamdan yalıtılmış `Red-Team Verifier` (veya bütçe kesim sırası tersine çevrilmiş denetçi) protokolünü zorunlu kıl.

### Faz B — Analitik Kapsam, Sektör ve Tutarlılık İyileştirmeleri (`Yüksek`)
8. **Sektörel Adaptör & WACC/Kıdemli Haklar (`BULGU-A03`, `BULGU-A04`):** Banka/Sigorta/GYO oran setlerini ve `78.4` içine açık `WACC`, `Leases/NCI/Preferred`, `g < WACC` ve `Bear/Base/Bull` senaryo şartını ekle.
9. **ADR/FX Normalizasyonu & Negatif EPS Tez Çöküşü (`BULGU-B02`, `BULGU-FG03`):** `KRW↔USD`/`1:10 ADS` dönüşüm formülünü ve `79A.3` negatif EPS kesici formülünü yaz; `80A.6` şemasını `36/31/34` ile eşitle.
10. **Model Çatışma Kapısı, Güven Skoru & `TRIM` Clearing (`BULGU-C03`, `BULGU-C04`, `BULGU-D03`, `BULGU-D04`):** `100 - 0.5*exit_risk` formülünü kaldır; `ARFEZ_Score` vs `Forecast Engine` uyum kapısını kur; `79A.4 L5129` `ceil` ve `EK-F L6881` `ROUND_UP_REMAINING: true` artığını temizle; `Bölüm 61.16/38.3/69.4` kurallarını `KISIM VI`'ya taşı.
11. **`A0–A7` ve `*_PROMPT.md` Senkronizasyonu (`BULGU-E03`):** Tüm prompt ve görev belgelerini `v7.0` SSOT ile hizala.

### Faz C — Operasyonel Hijyen ve Geri Besleme (`Orta`)
12. `L4090`/`L4797` proxy spread tanımını `0.10 * Range_avg_20d` ile düzelt (`BULGU-B03`); `Val_Z` dip/turnaround korumasını ekle (`BULGU-A05`); `PYRAMID_CANDIDATE` (`BULGU-D05`), dolum-öncesi pozisyon mutasyonu (`BULGU-C05`), `77A` JSON `-5.89` (`BULGU-FG04`), zorlayıcı `conflicting_factors` (`BULGU-E04`) ve `T+5/T+20` FP/FN etiketlemesini (`BULGU-FG05`) kapat; canlı SEC/portföy verilerini bağla (`BULGU-B04`).

### Kavramsal Uygulama Fazı Gereksinimleri *(Puan Dışı — Gelecek Yazılım Fazı İçin)*
- İleride kodlama fazına geçildiğinde bu şartnamedeki deterministik motorların ayrık yazılım modüllerine, ACID atomik veritabanına (`fill_ledger`, `used_nonces`, `audit_trail` SHA-256 zinciri), Ed25519/JCS doğrulama servisine, otomatik regresyon/birim test paketine ve `Bölüm 81A` 4'lü walk-forward ablation koşumuna dönüştürülmesi gerekecektir (`LIVE_EXECUTION_ALLOWED: false` kilidi bu doğrulamalar tamamlanmadan açılamaz).

---

## 12. NİHAİ YETERLİLİK DEĞERLENDİRMESİ — 6 SONUÇ SORUSUNA KESİN YANITLAR

1. **ARFEZ AI v7.0 mevcut doküman ve süreçleriyle teknik/analitik açıdan yeterli midir?**  
   **Hayır.** Güvenlik kilitleri ve kavramsal mimarisi güçlü olmakla birlikte, aktif normatif kurallardaki `%43` formülsüz puanlama boşluğu, `200×` slippage birim çelişkisi, `class_probability` yön eksikliği ve `REV-D` vs `REV-E` ikili şartname parçalanması nedeniyle mevcut hâliyle **yeterli değildir**.
2. **Finansal analiz ve değerleme kararları tek başına bu şartnameyle tutarlı ve hatasız üretilebilir mi?**  
   **Hayır.** Banka/sigorta/GYO şirketlerinde geçersiz oranların bulunması, `KISIM VI`'da WACC formülü ve kıdemli bilanço yükümlülüklerinin (`NCI/Preferred/Leasing`) eksik olması, `78.3` sağlık skorundaki süreksizlik/yüksek-büyüme muafiyeti ve `S_macro/sector/sent` formülsüzlüğü nedeniyle tutarlı değerleme üretilemez.
3. **Risk yönetimi ve sermaye koruma mekanizmaları gerçek piyasa stresinde tutarlı çalışır mı?**  
   **Kısmen; kritik düzeltme olmadan güvenilir değildir.** Kill Switch ve Stop monotonluğu sağlamdır; ancak `EK-G.3`'te yüksek riskli `EXIT`/`TRIM_75` kararlarını `TRIM_25`/`HOLD`'a düşüren öncelik/cooldown hatası, borç refinansmanı/ICR/nakit pisti kapılarının eksikliği ve `Data Sanity Guard` eşiklerinin hâlâ `null` kilitli kalması stres anında hata riski doğurur.
4. **Mevcut ajan yapısı (`Google/Gemini` tek ajan + eski 4-ajan/7-ajan kalıntıları) halüsinasyon, doğrulama yanlılığı ve hesap hatasını önlemeye yeterli midir?**  
   **Hayır.** Tek ajanlı düzende bağımsız akran kontrolü (Red-Team Verifier) yoktur; şartname içinde tek ajan (`EK-K`) ile 4 ajan (`87.2`) birbiriyle çelişir; 4-ajanlı planda denetçi `CLAUDE` ilk kesilen ajandır; `8 *_PROMPT.md` dosyası güncel değildir ve formülsüz `%43`'lük alan ajanları öznel puanlamaya itmektedir.
5. **Şartnamenin iç tutarlılığı (`KISIM VI`, `EK-F`, `EK-G`, `EK-J/M/O`) uygulama fazına geçiş için hazır mıdır?**  
   **Hazır değildir.** Önce `REV-D` ana metni ile `REV-E` (`EK-J/M/O`) kapatmaları tek bir kanonik gövdede birleştirilmeli (`ODR-01..08` imzalanarak `null` alanlar ve çelişen eski satırlar temizlenmeli), ardından yukarıdaki `Kritik` ve `Yüksek` matematik/mantık hataları giderilmelidir.
6. **Ajan-temelli kullanım veya faz geçişi öncesinde mutlaka kapatılması gereken asgari ("go/no-go") şartlar nelerdir?**  
   (i) `c_norm` (`L4823`) ve proxy spread (`L4090`) birim çelişkilerinin düzeltilmesi; (ii) `class_probability` `argmax == BULLISH` şartının eklenmesi; (iii) `EK-G.3` aksiyon önceliği, cooldown bypass, ters `confidence_score` ve iyimser fallback hatalarının giderilmesi; (iv) `ARFEZ_Score` `%43` formülsüz kısmının ve `78.3`/`78.4`/`79A.3` finansal stres/WACC/sektör kurallarının tamamlanması; (v) `KISIM VI` + `EK-F` + `EK-J/M`'nin tek SSOT belgesine indirilmesi; (vi) tek/çoklu ajan modelinin ve izole `Red-Team` doğrulama sürecinin `*_PROMPT.md` dosyalarıyla senkronize edilmesi.
