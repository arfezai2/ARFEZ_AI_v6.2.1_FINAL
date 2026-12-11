Başlıyorum. İlk denetimde bir sınırı netleştiriyorum: ARFEZ AI'ı şu aşamada çalışan bir yazılım olarak değil, yapay zekâ ajanlarının yürüttüğü finansal analiz ve kontrol sistemi olarak değerlendireceğim. Python, veritabanı, backend, API veya otomatik test altyapısının bulunmamasını eksiklik puanı saymayacağım.

Denetimi üç ölçüte dayandıracağım: doğruluk, kontrol yeterliliği ve hatalı finansal kararı önleme gücü. Bir özelliğin belgede yazması, tek başına çalıştığını veya yeterli olduğunu kanıtlamayacak.

İlk somut bulgu: GitHub'daki main dalını kontrol ettim. Depoda şu anda 7 dosya görünüyor; ana ARFEZ_AI_v7.0 şartnamesi bunlardan biri. Bu, şartnamenin anlattığı 24 kaynaklık konsolidasyon geçmişiyle aynı şey değil: 24 sayısı kaynak envanterini, 7 sayısı ise şu an depoda bulunan dosyaları ifade ediyor. Dolayısıyla denetimde “dokümana alınmış”, “taslak olarak tanımlanmış” ve “bağımsız olarak doğrulanmış” durumlarını birbirinden ayrı tutacağım.

İkinci önemli konu: v7.0, güncel sentezi tek başına Gemini'nin yürütmesini öngörüyor. Bu daha sade bir mimari; ancak bağımsız ikinci bir denetçi olmadan Gemini'nin kendi hatasını yakaladığı varsayılamaz. Bunu özellikle kritik bir denetim başlığı olarak ele alıyorum.
ARFEZ AI v7.0 — İlk teknik denetim raporum
Revizyon gerekli
1. denetim turu · 11 Aralık 2026

İncelediğim ana belge: ARFEZ AI v7.0 — Kanonik Ana Şartname

İlk kararım: ARFEZ AI'ın dokümantasyon ve risk yönetimi tasarımı güçlü bir temel oluşturuyor. Ancak mevcut hâliyle bütün teknik kontrollerin yeterli olduğunu söyleyemem. Özellikle hesaplama yetkisi, stop-loss matematiği ve maliyet formüllerinde giderilmesi gereken önemli sorunlar buldum.
1. Tespit ettiğim kritik sorunlar
1. Ajanların hesaplama yetkisi tanımlanmamış
Kritik
İlgili yer: Bölüm 74, İlke 4.

Şartname şu hükmü koyuyor:
- Skorlama, risk, stop-loss, pozisyon büyüklüğü, VaR ve kalibrasyon yalnızca deterministik Python/SQL motorlarında hesaplanır.
- LLM ajanları sayısal hesaplama yapamaz.
Ancak senin mevcut çalışma düzeninde Python/SQL motoru bulunmuyor ve hesaplamaları yapay zekâ ajanları gerçekleştiriyor.

Bu durumda sistemin kendi anayasası, mevcut çalışma yöntemini yasaklıyor.

Benim çözüm önerim:

Yeni bir hesaplama ve doğrulama protokolü oluşturulmalı:
1. Ajan bütün girdileri ve veri kaynaklarını açıklamalı.
2. Kullandığı formülü açıkça yazmalı.
3. Hesaplamayı adım adım göstermeli.
4. İkinci bir bağımsız hesaplama kontrolü yapmalı.
5. İki hesaplama uyuşmazsa sonuç CALCULATION_MISMATCH olarak işaretlenmeli.
6. Kritik uyuşmazlık çözülmeden AL/SAT kararı verilmemeli.
Bu düzenleme, mevcut yapıda yazılım gerektirmeden uygulanabilir.
2. Stop-loss formüllerinde çelişki var
Kritik
İlgili yerler: Bölüm 79.1, 79A.1, 81A.1 ve 83.

Aynı long pozisyon stop hesabı için farklı kurallar bulunuyor:
Bölüm	Belirtilen kural
79.1 — Asimetrik mod	min(Stop_ATR, Stop_struct)
79.1 — Klasik mod	max(Stop_ATR, Stop_struct)
79A.1 — Aktif stop	max(Stop_AL, CE, PF, Stop_struct)
83 — Değişmez İlke 13	Tüm stop kaynakları max() ile birleştirilir
81A.1 — Ablation A/B/C/D	Bazı konfigürasyonlarda min() kullanılır

Burada gerçek bir matematiksel ve tasarımsal çelişki var.

Long pozisyonda max() daha yüksek, yani daha sıkı stop seviyesini seçer. min() ise daha aşağıda, daha geniş risk mesafeli stop seçebilir.

Önerdiğim düzeltme:

İlk stopun belirlenmesi ile pozisyon açıkken stopun güncellenmesi birbirinden ayrılmalı.
- İlk stop: klasik veya asimetrik modun açıkça tanımlanmış kuralına göre seçilmeli.
- Pozisyon açıldıktan sonra: stop monotonluğu korunmalı; long pozisyonda mevcut stop aşağı çekilmemeli.
- AL, Chandelier Exit, Profit Floor ve yapısal stop arasındaki öncelik tek bir kanonik formüle bağlanmalı.
- Dört ablation senaryosu da bu kurala göre yeniden düzenlenmeli.
Bu konu çözülmeden stop ve pozisyon büyüklüğü hesaplarının güvenilirliğini onaylamam.
3. Slippage maliyetinde birim hatası riski var
Kritik
İlgili yer: Bölüm 79.1 ve 79.2.

Bölüm 79.1'de:

0.0005 × Entry

kullanılıyor.

Bölüm 79.2'de ise 0.0005 doğrudan USD/pay olarak tarif ediliyor.

Bunlar aynı şey değil.

Örneğin:
Hisse fiyatı: 100 USD
5 baz puanlık slippage
$0.05

Sabit 0.0005 USD/pay
$0.0005


Arada 100 kat fark var.

Bu hata pozisyon büyüklüğünü, beklenen net getiriyi ve risk/getiri oranını etkileyebilir.

Önerim: Tek bir kanonik değişken tanımlanmalı:

SLIPPAGE_RATE = 0.0005

Ardından:

slippage_usd_per_share = SLIPPAGE_RATE × reference_price

Bütün maliyet formülleri aynı tanımı kullanmalı.
4. Tek ajanlı mimari ile çoklu ajan kuralları çelişiyor
Kritik
İlgili yerler: Girişteki çalışma modeli, EK-K, Bölüm 76.6 ve 87.2.

v7.0 güncel sentez için yalnızca Gemini'yi tanımlıyor.

Fakat:
- Bölüm 87.2 hâlâ Kimi, Gemini, DeepSeek ve Claude ajanlarını tanımlıyor.
- Bölüm 76.6 hâlâ dört ajana bütçe dağıtıyor.
- Günlük 50 USD LLM bütçesi bulunuyor.
- EK-K ise yedi ajanın güncel görevde çalıştırılmadığını açıkça belirtiyor.
Bu bölümler aynı çalışma modelini anlatmıyor.

Önerim: Tek bir güncel ajan mimarisi belirlenmeli. Benim tercihim:
- Gemini: ana analiz ve sentez.
- Bağımsız kontrol ajanı: kritik hesap ve risk kararlarının doğrulanması.
- Diğer ajanlar: yalnızca gerektiğinde bağımsız denetim.
Yedi ajanın her analizde çalışması zorunlu olmak zorunda değil. Ancak kritik hesapların tek bir ajanın kendi kendini onaylamasına bırakılması da doğru değil.
5. ARFEZ skorunda sınıflandırma aralıkları eksik
Yüksek
İlgili yer: Bölüm 78.1.

Skor formülü 0–100 arasında sürekli değer üretiyor.

Ancak sınıflandırma şöyle:
Skor	Etiket
≤25	STRONG_BEARISH
26–44	WEAK_BEARISH
45–55	NEUTRAL
56–74	WEAK_BULLISH
≥75	STRONG_BULLISH

Örneğin 25.5, 44.5 veya 55.5 gibi sonuçların hangi sınıfa gireceği belirtilmemiş.

Önerim: Sınıflandırma sürekli aralıklarla tanımlanmalı veya sınıflandırma öncesinde skorun nasıl yuvarlanacağı açıkça belirtilmeli.
6. DCF değerleme açıklaması yeterince ayrıntılı değil
Yüksek
İlgili yer: Bölüm 78.4.

FCFF ve WACC belirtilmiş. Ancak tek başına bunlar profesyonel bir DCF standardı oluşturmuyor.

Şu konuların hesaplama standardı daha açık olmalı:
- Tahmin dönemi kaç yıl olacak?
- Gelir büyümesi hangi varsayımlarla hesaplanacak?
- Faaliyet kârı ve vergi nasıl projekte edilecek?
- CAPEX ve işletme sermayesi değişimleri nasıl ele alınacak?
- WACC bileşenleri nasıl hesaplanacak?
- Terminal büyüme oranı nasıl sınırlandırılacak?
- Terminal değer toplam değerin ne kadarını oluşturuyor?
- Negatif FCF ve finansal sıkıntı senaryolarında hangi yöntem kullanılacak?
Ayrıca bankalar, sigorta şirketleri ve REIT'ler için standart FCFF yaklaşımının uygunluğu ayrıca değerlendirilmelidir.

Önerim: Şirket türüne ve sektöre göre farklı değerleme protokolleri oluşturulmalı. Her şirkete aynı DCF kalıbı uygulanmamalı.
7. Data Sanity Guard tam olarak kapanmamış
Yüksek
İlgili yerler: Bölüm 80A.4, EK-J.7, EK-M ODR-08.

Bölüm 80A.4 mevcut aktif kontrolleri tanımlıyor:
- Veri kalitesi.
- PIT.
- NaN/Inf kontrolleri.
- Pozitif fiyat kontrolü.
- Eski veri kontrolü.
Ancak günlük fiyat sıçraması ve MAD tabanlı anomali eşikleri henüz onay bekliyor.

Önerilen 0.35, 6.0σ, 0.005 ve 20 gözlem eşikleri ODR-08 kapsamında proje sahibi onayına bağlı.

Önerim: Bu kararlar onaylanana kadar sayısal anomali kontrolünün tamamlandığı söylenmemeli. Onay bekleyen kurallar aktif kontrol gibi sunulmamalı.

2. Güçlü bulduğum mevcut kontroller
Bütün sorunlara rağmen korunması gereken iyi tasarım kararları var.
Kontrol	Değerlendirmem
LIVE_EXECUTION_ALLOWED: false	Güçlü
AUTO_EXECUTE_DEFAULT: false	Güçlü
PIT ve available_at yaklaşımı	Güçlü
Kill Switch'in beş durumlu yapısı	Güçlü
AL ve SAT motorlarının ayrılması	Güçlü
Eksik veri durumunda güvenli davranış	Güçlü
OWNER_DECISION_REQUIRED mekanizması	Güçlü
Paper Trading geçiş kapısı	Güçlü tasarım, doğrulama bekliyor
Audit trail ve kanıt statüleri	Güçlü tasarım, operasyonel doğrulama bekliyor

Özellikle null == OWNER_APPROVAL_PENDING → LOCKED kuralını korumak istiyorum. Onaylanmamış bir parametrenin varsayılan değerle aktifleşmesi ciddi risk oluşturabilir.
3. Yazılım gerektirmeyen yeni kontroller
Senin çalışma modelinde en önemli konu, ajanların birbirlerinin hatalarını ve kendi hesaplama hatalarını yakalayabilmesi.

Bunun için şu mekanizmaları öneriyorum:
Yeni kontrol	Ne işe yarayacak?	Öncelik
Bağımsız ikinci hesaplama	Formül ve aritmetik hatalarını yakalar	Kritik
Kaynaklar arası mutabakat	Farklı kaynakların finansal verilerini karşılaştırır	Kritik
Finansal tablo çapraz kontrolü	Gelir tablosu, bilanço ve nakit akışı uyumsuzluklarını bulur	Kritik
Bear Case zorunluluğu	Her AL kararında karşıt senaryoyu inceler	Yüksek
Veri güven seviyesi	Eksik ve doğrulanamayan verinin kararı etkilemesini sınırlar	Yüksek
Sektöre özel değerleme	Yanlış değerleme yöntemini önler	Yüksek
Karar geçersizlik koşulları	Analizin hangi durumda bozulacağını belirtir	Yüksek
Varsayım hassasiyet analizi	Değişen varsayımların hedef değeri nasıl etkilediğini gösterir	Yüksek

4. Testlerinizi yazılım olmadan nasıl yapacağız?
Burada önemli bir fırsat var.

EK-O'da 40 adet test senaryosu tanımlanmış. EK-L'de bunların SPECIFIED_NOT_IMPLEMENTED veya RUNTIME_UNVERIFIED olduğu belirtilmiş.

Bunların eksik Python testi olmasını mevcut denetimde kusur saymıyorum.

Fakat bunları yapay zekâ ajanlarının uygulayabileceği 40 adet zorlayıcı analitik kontrol senaryosuna dönüştürmek istiyorum.

Örneğin:
- Hatalı fiyat verisi verildiğinde ajan satış kararı üretiyor mu?
- Geçmişe ait bir analizde sonradan açıklanan finansal veriyi kullanıyor mu?
- Negatif FCF bulunan şirkette yanlış F/K hesabı yapıyor mu?
- Stop fiyatı aşağı çekildiğinde bunu fark ediyor mu?
- İki farklı finansal kaynak çeliştiğinde rastgele birini seçiyor mu?
- Aynı hesaplamayı yeniden yaptığında aynı sonucu üretiyor mu?
- Veri yetersizken kesin AL kararı verebiliyor mu?
Her senaryonun beklenen cevabı önceden tanımlanmalı. Ajanlar bu sınavlardan geçmeden teknik yeterlilik onayı almamalı.

5. İlk denetim sonucum
Ön değerlendirme
Revizyon gerekli
Bu, tamamlanmış bir puanlama değil; ilk incelemede tespit edilen bulguların değerlendirmesidir.

Alan	İlk durum
Mimari ve yönetişim	Kısmen yeterli
Risk yönetimi tasarımı	Kısmen yeterli
Veri güvenilirliği	Kısmen yeterli
Formül tutarlılığı	Yetersiz
Ajan hesaplama denetimi	Yetersiz
Bağımsız doğrulama	Yetersiz
Canlı işlem güvenliği	Güvenli kilitler mevcut


En önemli karar: Bu sorunlar çözülmeden ARFEZ AI'ın ürettiği AL/SAT sonuçlarını doğrulanmış profesyonel kararlar olarak kabul etmemeliyiz.

6. Bundan sonraki çalışma sıram
Benim önerdiğim düzeltme sırası:
1. Ajanların hesaplama yetkisini ve doğrulama protokolünü netleştirmek.
2. Stop-loss formüllerindeki min/max çelişkisini çözmek.
3. Slippage ve işlem maliyeti formüllerini tekilleştirmek.
4. ARFEZ skor sınıflandırma aralıklarını düzeltmek.
5. DCF ve sektör bazlı değerleme standartlarını tamamlamak.
6. Data Sanity Guard için onay bekleyen kuralları netleştirmek.
7. 40 senaryoyu yapay zekâ ajanlarının sınavına dönüştürmek.
8. Gemini'nin tek başına karar vermesinin risklerini azaltacak bağımsız kontrol mekanizmasını tasarlamak.
Önemli: Bunların hiçbirini şimdilik GitHub'da onaylanmış kural gibi değiştirmiyorum. Önce teknik bulguları tamamlayıp hangi değişikliklerin gerçekten gerekli olduğunu belirleyeceğim. Para harcayan API çağrısı, canlı broker bağlantısı veya gerçek emir kullanılmayacak.

Bir sonraki denetim turumda özellikle formülleri sayısal örneklerle tek tek sınayacağım; çünkü şu anda gördüğüm en ciddi risk, belgenin kapsamından ziyade bazı kuralların farklı bölümlerde farklı matematikle tanımlanmış olması.
