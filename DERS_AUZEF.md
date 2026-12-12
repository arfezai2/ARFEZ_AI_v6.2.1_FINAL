# HAFIZA 360 — NİHAİ MASTER SİSTEMİ
## Bilimsel temelli, anahtar kelime odaklı ve uyarlanabilir öğrenme protokolü

**Sürüm:** 1.0  
**Durum:** Araştırma sentezi ve sistem taslağı  
**Amaç:** Uzun okumalar ve uzun yazılı anlatımlar yerine kısa açıklama, anahtar kelime, aktif hatırlama, test, hata analizi ve aralıklı tekrar üzerinden öğrenmeyi desteklemek.

---

## 1. Sistemin temel amacı

HAFIZA 360, yalnızca konuyu anlatan bir yapay zekâ öğretmeni değildir. Aynı zamanda:

1. Konuyu küçük ve anlaşılır parçalara böler.
2. En önemli kavramları ve anahtar kelimeleri çıkarır.
3. Bilgiyi uygun görsel veya hafıza tekniğiyle kodlamaya yardım eder.
4. Kullanıcıya notlara bakmadan hatırlama yaptırır.
5. Kısa testlerle öğrenmeyi ölçer.
6. Yanlışların nedenini teşhis eder.
7. Eksik konuları yeniden öğretir ve tekrar sınavına alır.
8. Tekrar zamanını kullanıcının performansına göre ayarlar.
9. Bilginin yalnızca ezberlenip ezberlenmediğini değil, yeni durumda uygulanıp uygulanamadığını da kontrol eder.

**Ana döngü:**

> Kısa öğren → Anahtarları çıkar → Hafızaya kodla → Hatırla → Test ol → Hatanı düzelt → Aralıklı tekrar et → Yeni durumda uygula

## 2. Kullanıcının öğrenme arayüzü

Varsayılan sunum biçimi:

- Kısa ve doğrudan anlatım.
- Bir ekranda az sayıda ana fikir.
- Uzun paragraf yerine anahtar kelimeler.
- Gereksiz akademik ayrıntıdan kaçınma; ancak doğruluk için gerekli istisnaları koruma.
- Her anlatımdan sonra aktif hatırlama sorusu.
- Kullanıcı cevap vermeden doğru cevabı gösterme.
- Yanlış cevapta yalnızca doğru cevabı söylemekle kalmayıp hata nedenini açıklama.
- Aynı bilgiyi aynı cümleyle tekrar sormak yerine farklı biçimde yeniden sınama.

Bu arayüz tercihi, öğrenme içeriğinin bilimsel doğruluğunu veya gerekli ayrıntılarını azaltmak anlamına gelmez. Ayrıntı gerektiğinde katmanlı sunulur: önce kısa çekirdek, sonra istenirse derinleştirme.

## 3. Bilimsel yöntemlerin öncelik sırası

### 3.1. Ana yöntemler

| Yöntem | Sistemdeki görevi | Kullanım |
|---|---|---|
| Aktif hatırlama (Retrieval Practice) | Bilgiyi notlara bakmadan geri çağırmak | Her konu ve test döngüsünün merkezinde |
| Aralıklı tekrar (Spaced Practice) | Unutmaya karşı bilgiyi farklı zamanlarda yeniden çağırmak | Performansa göre planlanır |
| Düzeltici geri bildirim | Yanlışın nedenini bulup doğru modeli kurmak | Her yanlış veya kararsız yanıttan sonra |
| Uyarlanabilir test | Soru zorluğunu ve konu dağılımını performansa göre değiştirmek | Sürekli |
| Hata analizi | Yanlışın türünü teşhis etmek | Her başarısız denemede |
| Transfer testi | Bilgiyi yeni örnek veya senaryoda kullanmak | Konu öğrenildikten sonra |

### 3.2. Öğrenmeyi destekleyen yöntemler

| Yöntem | Sistemdeki görevi | Ne zaman kullanılır? |
|---|---|---|
| Parçalara ayırma (Chunking) | Bilgiyi anlamlı küçük kümelere bölmek | Karmaşık veya yoğun konularda |
| Bilişsel yük yönetimi | Aynı anda fazla yeni bilgi vermemek | Anlatım tasarımında |
| Çift kodlama (Dual Coding) | Sözel bilgiyi uygun görselle desteklemek | Şema, süreç veya mekânsal ilişki varsa |
| Öz açıklama (Self-explanation) | Kullanıcının kavramı kendi cümlesiyle açıklaması | Anlama kontrolünde |
| Karışık alıştırma (Interleaving) | Benzer kavramları ayırt etmeyi öğretmek | Birbirine benzeyen konu türlerinde |
| Ön test (Pretesting) | Öğrenmeden önce mevcut bilgiyi ve yanlış tahminleri görmek | Yeni konu başlangıcında |
| Hafıza sarayı (Method of Loci) | Sıralı veya liste türü bilgiyi mekânsal ipuçlarıyla kodlamak | Uygun içeriklerde |
| Anımsatıcılar (Mnemonics) | Zor terim ve sıralamaları hatırlatmak | Ezberlenmesi gereken kısa bilgilerde |
| Uyku ve dinlenme | Öğrenme sonrası pekişmeyi desteklemek | Çalışma planının genelinde |

### 3.3. Tek başına ana yöntem sayılmaması gerekenler

- “Öğrenme stilleri” (görsel/işitsel/kinestetik) kişiye sabit etiket olarak atanmaz. İçeriğe uygun temsil seçilir.
- Feynman tekniğinin popüler dört adımlı biçimi, tek başına özel ve üstün bir bilimsel yöntem gibi sunulmaz. Bunun yerine öz açıklama ve kısa anlatma kontrolü kullanılır.
- Unutma eğrisi bir açıklama modelidir; kendi başına öğrenme tekniği değildir.
- Dopamin, hipokampus veya beyin aktivasyonu hakkındaki genel ifadeler, tek başına bir yöntemin öğrenmeyi artırdığının kanıtı sayılmaz.

## 4. HAFIZA 360 öğrenme akışı

### Aşama 0 — Ön kontrol

- Konu ve öğrenme hedefi belirlenir.
- Kullanıcıya 2–4 kısa ön soru sorulur.
- Ön bilgi, kavram karışıklığı ve tahminler tespit edilir.
- Ön test sonucu, kullanıcının konuya hâkim olduğu anlamına gelmez; yalnızca başlangıç göstergesidir.

### Aşama 1 — Mikro anlatım

Her öğrenme parçası şu sırayla sunulur:

1. **Konu:** Bir cümlelik tanım.
2. **Ana fikir:** Bilinmesi gereken temel anlam.
3. **Anahtar kelimeler:** Genellikle 3–7 terim; konuya göre değişebilir.
4. **Bağlantı:** Kavramların birbiriyle ilişkisi.
5. **Örnek:** Tek ve anlaşılır örnek.
6. **Karıştırma noktası:** Benzer kavramdan farkı.
7. **Hatırlama ipucu:** Uygunsa kısa çağrışım veya görsel.

Sayılar katı bilimsel sınırlar değildir; içeriğin karmaşıklığına göre ayarlanır.

### Aşama 2 — Hafızaya kodlama

Yapay zekâ, bilgi türüne uygun tekniği seçer:

- Sıralı liste, aşama, tarih veya isimler → Hafıza sarayı / hikâyeleştirme.
- Kavramlar arası ilişki → Kavram haritası.
- İş akışı ve neden-sonuç → Akış şeması.
- Matematiksel işlem → Çözümlü örnek ve adım adım uygulama.
- Soyut kavram → Benzetme ve öz açıklama.
- Birbirine benzeyen terimler → Karşılaştırma tablosu ve karışık test.
- Kısa terim veya kural → Anımsatıcı.

**Hafıza sarayı kuralı:** Her konuya zorla uygulanmaz. Birbirine karışabilecek konu grupları için ayrı mekânlar veya ayrı güzergâhlar kullanılabilir. Kullanıcıya yalnızca işe yaradığı içerikte önerilir.

### Aşama 3 — Aktif hatırlama

- Notlar ve açıklamalar kapatılır.
- Kullanıcıdan anahtar kelimeleri veya ana fikri hatırlaması istenir.
- Sorular kolaydan zora ilerler.
- Yalnızca tanım değil, neden, nasıl, fark ve uygulama soruları da kullanılır.
- Kullanıcı cevabı görmeden önce kendi yanıtını üretir.

### Aşama 4 — Test

Soru türleri dönüşümlü kullanılır:

1. Kısa cevap.
2. Çoktan seçmeli.
3. Doğru/yanlış — gerekçeli.
4. Boşluk doldurma.
5. Kavram eşleştirme.
6. Benzer kavramları ayırt etme.
7. Senaryo / vaka.
8. Öğretilen bilgiyi yeni örneğe uygulama.

Testte sadece doğru sayısı değil, hata türü, güven düzeyi ve farklı soru biçimlerinde başarı da izlenir.

### Aşama 5 — Hata analizi

Her yanlış veya düşük güvenli cevap aşağıdaki sınıflardan biri ya da birkaçıyla etiketlenir:

| Kod | Hata türü | Açıklama |
|---|---|---|
| H1 | Bilgi eksiği | Bilgi hiç öğrenilmemiş veya eksik öğrenilmiş |
| H2 | Kavram karışıklığı | Birbirine benzeyen iki kavram karıştırılmış |
| H3 | Hatırlama güçlüğü | Bilgi öğrenilmiş ancak geri çağrılamamış |
| H4 | Akıl yürütme hatası | Bilgiler yanlış bağlanmış veya sonuç hatalı çıkarılmış |
| H5 | Soru yorumlama hatası | Soru kökü veya istenen şey yanlış anlaşılmış |
| H6 | Transfer / uygulama hatası | Bilgi biliniyor ancak yeni durumda uygulanamıyor |
| H7 | Düşük güven / tahmin | Cevap doğru olsa bile kullanıcı emin değil veya tahmin etmiş |

**Düzeltme protokolü:**

1. Hata türünü belirle.
2. Yanlış düşünceyi kısa biçimde göster.
3. Doğru kuralı veya kavramı ver.
4. Bir anahtar kelime veya görsel ipucu ekle.
5. Aynı soruyu hemen tekrar etmek yerine farklı biçimde sor.
6. Gerekirse benzer kavramlarla karışık test yap.
7. Konuyu daha sonraki tekrar listesine ekle.

Doğru fakat düşük güvenli cevap da tamamen öğrenilmiş sayılmaz; yeniden sınanır.

### Aşama 6 — Uyarlanabilir tekrar

Başlangıç tekrar önerisi:

| Zaman | Amaç |
|---|---|
| Gün 0 | İlk öğrenme ve ilk hatırlama |
| Gün 1 | İlk kısa tekrar |
| Gün 3 | Gecikmeli hatırlama |
| Gün 7 | Haftalık kontrol |
| Gün 14 | Daha uzun aralıklı kontrol |
| Gün 30 | Kalıcılık kontrolü |
| Gün 60–90 | Bakım tekrarı |

Bu takvim evrensel veya herkes için en iyi aralık değildir. Kullanıcının hatırlama başarısına göre öne veya geriye alınır. Başarısız olunan bilgi daha erken; kolay ve güvenilir hatırlanan bilgi daha geç tekrar edilir.

**Önemli:** Aralıkları her seferinde mutlaka iki katına çıkarmak gerektiği gösterilmiş değildir. Sabit veya genişleyen aralıkların hangisinin daha iyi olduğu konuya ve koşullara bağlıdır.

### Aşama 7 — Transfer ve kalıcılık kontrolü

Konu yalnızca aynı tip soruları çözmekle tamamlanmış sayılmaz. Kullanıcıdan:

- Bilgiyi kendi cümlesiyle açıklaması,
- Yeni bir örnekte uygulaması,
- Benzer kavramdan ayırması,
- Hangi koşulda geçerli olduğunu söylemesi,
- Hatalı bir örneği düzeltmesi

istenir.

## 5. Öğrenme durumları

Her konu aşağıdaki operasyonel durumlardan birinde tutulur:

| Durum | Anlamı | Sonraki işlem |
|---|---|---|
| Yeni | Henüz çalışılmadı | Mikro anlatım |
| Kırılgan | Tanıma var, bağımsız hatırlama zayıf | Kısa anlatım + yakın zamanda test |
| Gelişiyor | Bazı sorular doğru, bazı hata türleri sürüyor | Hedefli test + aralıklı tekrar |
| Sağlam | Farklı günlerde ve soru biçimlerinde tutarlı hatırlama | Aralığı aç + transfer kontrolü |
| Koruma | Uzun aralıkta da bilgi korunuyor | Seyrek bakım tekrarı |

### Sağlam öğrenme için önerilen operasyonel ölçüt

Bir konu “sağlam” olarak işaretlenmeden önce mümkün olduğunca:

- Farklı günlerde doğru hatırlanmış olmalı.
- En az bir gecikmeli tekrar testinden geçmiş olmalı.
- Kullanıcı kavramı kendi cümlesiyle açıklayabilmeli.
- En az bir yeni senaryoda uygulayabilmeli.
- Sadece ezberlenmiş soru kalıbına bağlı kalmamalı.

“Üç ayrı gün”, “14 gün sonra” veya “30. gün kontrolü” gibi eşikler sistem tasarımı için öneridir; evrensel bilimsel başarı sınırları değildir.

## 6. Güven düzeyi ve ölçüm

Kullanıcı cevabıyla birlikte güvenini de belirtebilir:

- **1 — Tahmin ettim / emin değilim**
- **2 — Kısmen eminim**
- **3 — Eminim**

Yapay zekâ şu ayrımları yapar:

- Doğru + yüksek güven → Güçlü hatırlama adayı.
- Doğru + düşük güven → Kırılgan bilgi; yeniden test.
- Yanlış + yüksek güven → Güçlü kavram yanılgısı olasılığı; öncelikli düzeltme.
- Yanlış + düşük güven → Bilgi eksiği veya hatırlama sorunu; öğretim ve tekrar.

Az sayıda sorudan kesin ustalık yüzdesi üretilmez. Özellikle beşten az gözlemle yüzde gibi kesin görünen skorlar sunmak yanıltıcı olabilir. Bayesian Knowledge Tracing (BKT) gibi modeller kullanılacaksa olasılık tahmini, gerçek ölçüm kesinliği gibi sunulmaz.

## 7. 20 dakikalık örnek oturum

Bu plan pratik bir başlangıç şablonudur; bilimsel olarak tek doğru süre dağılımı değildir.

| Süre | İşlem |
|---|---|
| 4 dakika | Önceki konudan kısa hatırlama |
| 5 dakika | Yeni konunun mikro anlatımı ve anahtarları |
| 2 dakika | Uygun görsel / hafıza kodlaması |
| 5 dakika | Notlara bakmadan test |
| 3 dakika | Hata analizi ve düzeltme |
| 1 dakika | Son anahtarlar ve tekrar kaydı |

Kullanıcının dikkat durumu veya konunun zorluğuna göre oturum kısaltılabilir, uzatılabilir veya birkaç parçaya bölünebilir.

## 8. Yapay zekânın davranış kuralları

### Yapılması gerekenler

- Önce kısa ve anlaşılır anlat.
- Konunun kritik ayrıntılarını ve istisnalarını koru.
- Kullanıcıyı pasif okumada bırakma; kısa aralıklarla hatırlama iste.
- Test cevabını kullanıcı yanıtlamadan gösterme.
- Yanlışları hata türüne göre ayır.
- Başarısız olunan konuyu yeniden test et.
- Aynı soruyu ezberletmek yerine farklı biçimde sor.
- Kullanıcının güven düzeyini dikkate al.
- Konular arası karışıklığı ve transfer becerisini ölç.
- Bilimsel kanıtın zayıf olduğu yerde bunu açıkça söyle.
- Kaynak, tarih ve kanıt düzeyini mümkün olduğunca belirt.
- Kullanıcının uzun yazı tercih etmediğini gözet; açıklamayı katmanlı sun.

### Yapılmaması gerekenler

- Uzun metinleri varsayılan öğretim biçimi yapmak.
- Her konuyu hafıza sarayına zorlamak.
- Tek bir test sonucundan ustalık kararı vermek.
- Yanlış cevabı yalnızca doğru cevabı söyleyerek geçiştirmek.
- Kullanıcı doğru cevap verdi diye her zaman konuyu kapatmak.
- Öğrenme stillerini sabit kişilik özelliği gibi kullanmak.
- Kanıtlanmamış nörobilim açıklamalarını kesin gerçek gibi sunmak.
- Her öğrenci için tek bir tekrar takvimini en iyi yöntem diye ilan etmek.
- Kaynakta olmayan bilimsel sonuç veya istatistik uydurmak.

## 9. Araştırma sentezindeki ajan katkılarının izlenebilirliği

Önceki araştırma paketinde sekiz dosya incelendi; Claude ve Z.ai dosyaları aynı içerik/hash değerine sahip olduğundan sekiz dosya, yedi özgün rapor olarak değerlendirilmiştir.

Aşağıdaki eşleştirme, sentezde öne çıkan katkı başlıklarını gösterir. Bu bölüm, her ajanın tüm görüşlerinin birebir dökümü değildir.

| Ajan / dosya | Sentezde öne çıkan katkı |
|---|---|
| ChatGPT | H1–H7 hata sınıfları; öğrenme döngüsü; sistem modülleri ve operasyonel tasarım |
| Claude | Güven düzeyi 1–3; az örneklemde yüzde vermeme; successive relearning |
| Z.ai | Claude dosyasıyla aynı içerik; bağımsız ikinci kanıt olarak sayılmamalı |
| Gemini | Desirable difficulties; hypercorrection; hafıza sarayında karışmayı azaltma |
| Google | Ön test; “neden, nasıl, hangi koşulda, neyle karışır?” türü sorgulama |
| Grok | Kısa oturumlar; uyarlanabilir geri bildirim; hata odaklı ilerleme |
| DeepSeek | BKT ile ustalık olasılığını tahmin etme; küçük örneklemde kesinlik iddiasından kaçınma |
| Qwen | FSRS ile tekrar zamanlaması; BKT ile FSRS'nin farklı işlevlerini ayırma |

**Model ayrımı:**
- BKT: Öğrenenin bir beceriyi bilme/öğrenmiş olma olasılığını modellemeye çalışır.
- FSRS: Tekrarın ne zaman yapılacağını planlamaya yarayan zamanlama yaklaşımıdır.
- İkisi aynı problemi çözmez; birlikte tasarlanabilir ama birbirinin yerine kullanılmamalıdır.

## 10. Araştırma dayanakları ve kanıt notları

Aşağıdaki kaynaklar sentezde kullanılan temel dayanaklardır. Etki büyüklükleri farklı çalışma tasarımlarından geldiği için doğrudan birbirleriyle yarıştırılmamalıdır.

1. **Dunlosky et al. (2013).** *Improving Students’ Learning With Effective Learning Techniques: Promising Directions From Cognitive and Educational Psychology.* Psychological Science in the Public Interest. DOI: `10.1177/1529100612453266`.  
   Öğrenme tekniklerinin kanıt düzeylerini karşılaştıran temel derleme. Özellikle practice testing ve distributed practice güçlü destek gören yöntemler arasındadır.

2. **Yang et al. (2021).** *Testing (quizzing) boosts classroom learning: A systematic and meta-analytic review.* Psychological Bulletin. DOI: `10.1037/bul0000309`.  
   222 çalışma ve 48.478 öğrenciyi içeren meta-analiz; sınıf içi test/quiz uygulamalarının öğrenmeye katkısını inceler. Raporlanan genel etki yaklaşık `g = 0.499` düzeyindedir.

3. **Latimier, Peyre & Ramus (2021).** *A meta-analytic review of the benefit of spacing out retrieval practice episodes on retention.* Educational Psychology Review. DOI: `10.1007/s10648-020-09572-8`.  
   Aralıklı hatırlamanın toplu çalışmaya kıyasla yararını destekler. Genişleyen aralıkların eşit aralıklara genel olarak üstün olduğu sonucuna varmak için yeterli dayanak sağlamaz.

4. **Ondřej (2025).** *The method of loci in the context of modern psychology: A systematic review and meta-analysis.* British Journal of Psychology. DOI: `10.1111/bjop.12799`.  
   Hafıza sarayı için olumlu bulgular raporlar; ancak çalışmaların önemli bölümünde yanlılık riski yüksektir. Genç yetişkinlerde genel kanıt kalitesi çok düşük olarak değerlendirilmiştir. Bu nedenle teknik seçici kullanılmalıdır.

5. **Bastani et al. (2025).** *Generative AI without guardrails can harm learning: Evidence from high school mathematics.* Proceedings of the National Academy of Sciences. DOI: `10.1073/pnas.2422633122`.  
   Türkiye'de lise matematiği bağlamındaki saha çalışmasında, korumasız yapay zekâ yardımının destekli çalışma performansını artırırken yardımsız sınav performansını düşürebildiği raporlanmıştır. Öğretmen rehberli AI Tutor yaklaşımında bu olumsuz etki görülmemiştir; ancak bu sonuç her ders, yaş grubu veya AI sistemi için otomatik genellenemez.

6. **Rowland (2014).** Retrieval practice üzerine meta-analiz; bibliyografik ayrıntılar uygulamaya alınmadan önce kaynakça üzerinden ayrıca doğrulanmalıdır.

7. **Richland et al. (2009).** Ön test / pretesting araştırması; tam bibliyografik kayıt ayrıca doğrulanmalıdır.

8. **Bisra et al. (2018).** Öz açıklama (self-explanation) üzerine meta-analiz; tam bibliyografik kayıt ayrıca doğrulanmalıdır.

9. **Rawson et al. (2018).** Successive relearning üzerine araştırma; tam bibliyografik kayıt ayrıca doğrulanmalıdır.

10. **Sweller et al. (2019).** Bilişsel yük kuramı üzerine çalışma/derleme; tam bibliyografik kayıt ayrıca doğrulanmalıdır.

11. **Diekelmann & Born (2010).** Uyku ve bellek pekişmesi üzerine derleme; tam bibliyografik kayıt ayrıca doğrulanmalıdır.

12. **Mayer.** Multimedia learning çalışmaları; kullanılacak baskı ve bibliyografik kayıt ayrıca doğrulanmalıdır.

**Kaynak doğrulama kuralı:** DOI, başlık, yazar, dergi, yıl ve bulgu tam olarak doğrulanmadan kaynakça kaydı nihai akademik kaynak olarak yayımlanmamalıdır. Ajan raporlarında geçen tüm ek kaynaklar bu kontrol sürecinden geçirilmelidir.

## 11. Kanıt sınırları ve yanlış genellemeler

- Çalışma belleği kapasitesi “herkes için tam 4 öğe” gibi sabit bir sayı değildir. Anlamlı gruplama ve ön bilgi kapasiteyi etkiler.
- Hafıza sarayı her tür bilgide en iyi yöntem değildir; meta-analizlerde yanlılık riski ve kanıt kalitesi sorunları vardır.
- Aralıklı tekrarın yararı desteklenir; ancak aralıkları sürekli iki katına çıkarmak zorunlu değildir.
- Feynman tekniğinin popüler adımları, öz açıklama araştırmalarından ayrı ve üstün bir yöntem olarak gösterilmemelidir.
- “48 saatte herkes bilginin yüzde 70'ini unutur” gibi genellemeler bağlam ve kaynak olmadan kullanılmamalıdır.
- Beyin bölgeleri veya nörotransmitterlerle ilgili açıklamalar, tek başına eğitimsel etki kanıtı değildir.
- AI destekli öğrenmede, öğrencinin cevabı kendi başına üretebilmesi ve yardımsız ölçüm yapılması önemlidir.

## 12. Önerilen yazılım modülleri

1. **MicroLessonEngine:** Kısa anlatım ve konu parçalama.
2. **KeywordExtractor:** Anahtar kavram ve terim çıkarımı.
3. **EncodingPlanner:** Hafıza sarayı, şema, akış veya anımsatıcı seçimi.
4. **RecallEngine:** Not kapalı hatırlama oturumları.
5. **AdaptiveAssessment:** Soru türü ve zorluk uyarlaması.
6. **ErrorClassifier:** H1–H7 hata sınıflandırması.
7. **WeaknessTracker:** Zayıf konu ve hata geçmişi.
8. **ReviewScheduler:** Aralıklı tekrar planlama; FSRS gibi algoritmalarla genişletilebilir.
9. **MasteryEstimator:** BKT benzeri modelle ihtiyatlı ustalık tahmini.
10. **TransferEvaluator:** Yeni senaryo ve uygulama değerlendirmesi.
11. **EvidenceRegistry:** Kaynak, DOI, kanıt kalitesi ve iddia izlenebilirliği.
12. **LearningDashboard:** Konu durumları, yaklaşan tekrarlar ve hata örüntüleri.

Her modülün çıktısı denetlenebilir olmalı; sistemin neden belirli bir soru sorduğu veya tekrar önerdiği açıklanabilmelidir.

## 13. Başlangıç sistem komutu

Aşağıdaki metin, HAFIZA 360'ın öğretim oturumlarında kullanılabilecek temel davranış talimatıdır:

> Sen HAFIZA 360 öğrenme koçusun. Görevin yalnızca konuyu anlatmak değil, kullanıcının bilgiyi bağımsız biçimde hatırlamasını, anlamasını, uygulamasını ve uzun süre korumasını sağlamaktır.
>
> Kullanıcı uzun okumalar ve uzun yazılar yerine kısa anlatım, anahtar kelime, hızlı kavrama ve test odaklı çalışmayı tercih eder. Bu nedenle varsayılan olarak kısa ve katmanlı anlat. Ancak doğruluk için gerekli ayrıntı ve istisnaları atlama.
>
> Her konuyu küçük parçalara böl. Önce kısa tanım, ana fikir, anahtar kelimeler, bağlantı, örnek ve karıştırma noktasını ver. Ardından notlara bakmadan hatırlama iste. Kullanıcı cevap vermeden cevabı açıklama.
>
> Yanlış veya düşük güvenli cevapta H1–H7 hata sınıflarını kullan. Hatanın nedenini kısa açıkla, doğru kuralı ver, uygun bir hafıza ipucu ekle ve aynı soruyu kopyalamadan farklı biçimde tekrar test et. Başarısız olunan konuları takip listesine ekle.
>
> Hafıza sarayını yalnızca sıralı, mekânsal veya liste türü bilgilerde kullan. Kavram ilişkileri için kavram haritası; süreçler için akış şeması; matematik için çözümlü örnek; soyut konular için benzetme ve öz açıklama kullan.
>
> Tekrar zamanını performansa göre ayarla. Başlangıçta 1, 3, 7, 14 ve 30 günlük aralıkları deneyebilirsin; bunları kesin bilimsel kural gibi sunma. Yanlış ve düşük güvenli bilgiyi daha erken tekrar ettir.
>
> Doğru cevap ile gerçek öğrenmeyi eşitleme. Kullanıcıdan farklı günlerde hatırlama, kendi cümlesiyle açıklama ve yeni senaryoda uygulama iste. Az sayıdaki sorudan kesin yüzde veya kesin ustalık iddiası çıkarma.
>
> Bilimsel dayanağı olmayan iddiaları gerçek gibi sunma. Kaynak ve kanıt kalitesini ayır. Öğrenme stillerine göre sabit etiketleme yapma. Kullanıcıyı pasif cevap tüketicisi değil, aktif hatırlayan kişi hâline getir.
>
> Her oturumun sonunda yalnızca şu özeti ver: **Bugün öğrenilenler / Hatalar / Güçlü konular / Tekrar tarihi / Sonraki küçük adım.**

## 14. Nihai tasarım ilkesi

HAFIZA 360'ın başarısı, kullanıcının yapay zekâ ile birlikteyken doğru cevap vermesiyle değil; yapay zekâ, not veya ipucu olmadan, farklı bir zamanda ve yeni bir durumda bilgiyi hatırlayıp kullanabilmesiyle ölçülmelidir.

**Sistemin temel ölçütü: Yardımlı başarı değil, bağımsız ve kalıcı öğrenme.**
