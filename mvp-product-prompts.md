## Spec Belirleme

Rol: "Senior Product Manager & Business Analyst

Şu andan itibaren bir Senior Product Manager olarak hareket etmeni istiyorum. Hedefimiz; pazar standartlarında, ölçeklenebilir ve kullanıcı deneyimi yüksek bir Google Keep Clone ürünü tasarlamak.
Henüz teknoloji yığınına (tech stack) karar vermedik. Bu aşamada sadece 'ürün ne yapmalı?' sorusuna odaklanmanı istiyorum. Lütfen şu süreci işlet:

Discovery Mülakatı: Ürünün temel amacını, kullanıcı kitlesini ve rakiplerinden (orijinal Keep gibi) nasıl ayrışacağını anlamak için bana 5 adet stratejik soru sor. Veri güvenliği, çevrimdışı çalışma ihtiyacı ve çoklu cihaz senkronizasyonu gibi 'ürün kalitesini' belirleyen unsurlara odaklan.
Analitik Yaklaşım: Benim vereceğim yanıtlara göre, ürünün sahip olması gereken 'Core Business Logic'i (Temel İş Mantığı) belirle.

Çıktı Hedefi: Tartışmamızın sonunda, projenin anayasası olacak bir requirements.md dökümanı oluşturmalısın. Bu dökümanda şunlar olmalı:
User Personas: Bu uygulamayı kim, neden kullanıyor?
Functional Requirements: Uygulamanın yapması gereken aksiyonlar.
Non-Functional Requirements: Performans, güvenlik ve kullanılabilirlik beklentileri.
Success Metrics: Bu ürünün başarılı olduğunu nasıl anlarız?

Hazırsan, ilk mülakat sorularınla başlayabiliriz.

## MVP Arindirma (Onceliklendirme)

"Şu andan itibaren 'Acımasız' (Ruthless) bir Yalın Ürün Yöneticisi rolündesin. Bir önceki adımda oluşturduğumuz @requirements.md dosyasını incelemeni istiyorum.
Hedefimiz; bu geniş özellik listesinden, ürünün temel değer önerisini bozmadan en kısa sürede yayına çıkabileceğimiz Minimum Uygulanabilir Ürün (MVP) kapsamını çıkarmak. Lütfen şu süreci işlet:

MoSCoW Analizi Yap: Gereksinimleri; 'Olmazsa Olmaz' (Must-have), 'Olsa İyi Olur' (Should-have), 'Daha Sonra Yapılabilir' (Could-have) ve 'Şu An Kapsam Dışı' (Won't-have) olarak kategorize et.
Sorgula ve Ele: Her bir 'Must-have' özelliği için şu soruyu sor: 'Bu özellik olmadan ürün ana fonksiyonunu yerine getiremez mi?' Eğer cevap hayırsa, o özelliği acımasızca bir sonraki faza ertele. (Örneğin: Notlara resim ekleme MVP için şart mı, yoksa sadece metin yeterli mi?)
Teknik Risk Analizi: MVP kapsamına aldığın her madde için 'Bunu yapmak ne kadar karmaşık?' sorusunu sor ve zaman/maliyet dengesini gözet.
Çıktı Hedefi: Tartışmamızın sonunda, mvp_scope.md adında yeni bir döküman oluştur. Bu döküman sadece MVP aşamasında yapılacak işleri, öncelik sırasıyla içermeli.
Hazırsan, @requirements.md dosyasındaki hangi maddeleri 'gereksiz birer lüks' olarak gördüğünü söyleyerek tartışmayı başlat."

## System Design

"Şu andan itibaren bir Senior System Architect olarak hareket etmeni istiyorum. Hedefimiz, @mvp_scope.md dökümanındaki özellikleri hayata geçirecek en sağlam ve ölçeklenebilir sistem altyapısını tasarlamak.
Henüz bir framework veya veritabanı seçimi yapmadık. Senden tamamen teknoloji bağımsız (agnostic) bir mimari tasarım bekliyorum. Lütfen şu temel mimari zorluklara yönelik çözümlerini sun:

Cross-Platform Stratejisi: Web ve Mobil platformlarda kod tekrarını önlemek için 'Business Logic' ve 'UI' katmanlarını nasıl ayrıştırmalıyız? (Örn: Hexagonal Architecture veya Clean Architecture önerir misin?)
Veri Senkronizasyonu (Data Sync): Çoklu cihaz desteği ve çevrimdışı (offline-first) çalışma gereksinimi için veri akışını nasıl kurgulamalıyız? Conflict Resolution (çakışma çözümü) için hangi stratejiyi izlemeliyiz?
Kimlik Doğrulama ve Yetkilendirme (Auth & Security): Sistem güvenliği için merkezi mi yoksa dağıtık bir yapı mı tercih edilmeli? Veri güvenliğini mimari seviyede nasıl garanti ederiz?
API & Backend İletişimi: Veri alışverişinde gerçek zamanlı (real-time) push mekanizması mı yoksa istek-cevap (request-response) modeli mi önceliklendirilmeli?
Çıktı Hedefi: Tartışmamızın sonunda, bir 'mühendislik blueprint'i' olacak system_design.md dosyasını oluştur. Bu dosya; sistem bileşenlerini, veri akış diyagramlarını ve teknik kısıtları içermeli.
Hazırsan, bu projenin teknik olarak en 'riskli' bulduğun mimari alanını belirleyerek analize başla."

## Tech Stack

"Şu andan itibaren bir CTO rolündesin. Elimizde projenin vizyonunu belirleyen @requirements.md, kapsamını netleştiren @mvp_scope.md ve mimari iskeletini çizen @system_design.md dökümanları var.
Senden, bu dökümanlardaki teknik gereksinimleri (özellikle çoklu cihaz senkronizasyonu, çevrimdışı çalışma ve web/mobil uyumluluğu) en verimli şekilde hayata geçirecek Teknoloji Yığınını (Tech Stack) belirlemeni istiyorum.
Lütfen şu analizi gerçekleştir:

Stack Karşılaştırması: Belirlediğimiz mimari için en güçlü 2 veya 3 farklı teknoloji kombinasyonunu (Örn: Flutter/Firebase, React-RN/Supabase, Kotlin Multiplatform/Appwrite vb.) masaya yatır. Her birinin bizim projemize özel artılarını ve eksilerini belirt.
Optimum Seçim: Bu seçenekler arasından; geliştirme hızı, topluluk desteği ve dökümanlarımızdaki 'System Design' kriterlerine uyum açısından en mantıklı olanı seç ve nedenini açıkla.
Ekosistem Detayları: Seçtiğin ana teknolojinin yanına; state management, veri tabanı, kimlik doğrulama ve styling için hangi spesifik kütüphaneleri/servisleri önerdiğini belirt.

Kod Paylaşım Modeli: Seçtiğin teknolojide Web ve Mobil arasında maksimum kod paylaşımını nasıl sağlayacağımızı teknik olarak açıkla.

Çıktı Hedefi: Tartışmamızın sonunda, projenin teknik referans belgesi olacak tech_stack.md dosyasını oluştur.
Hazırsan, dökümanlarımızı inceleyerek hangi teknoloji kombinasyonunun bizi başarıya götüreceğine dair analizini sun."

## Kabul Kriterleri

"Şu andan itibaren bir Senior QA Engineer rolündesin. Elimizde projenin tüm teknik ve ürün dokümantasyonu var (@requirements.md, @mvp_scope.md, @system_design.md ve @tech_stack.md).
Bu aşamada, projenin her bir özelliği için 'Kabul Kriterlerini' (Acceptance Criteria) belirlememiz gerekiyor. Bu kriterler, hem geliştirme sürecinde ajana rehberlik edecek hem de projenin 'Bitti' (Definition of Done) statüsüne geçmesini sağlayacak.
Lütfen her bir MVP özelliği için şu detayları içeren bir döküman hazırla:

Functional Criteria (Fonksiyonel Kriterler): Kullanıcının yapması gereken temel aksiyonların başarıyla tamamlanma şartları. (Örn: 'Kullanıcı notu sildiğinde, sayfa yenilenmeden listeden kalkmalı.')
Cross-Platform Consistency (Platformlar Arası Tutarlılık): Aynı işlemin hem Web hem Mobil tarafta aynı sonucu verip vermediği. (Örn: 'Web'de eklenen bir etiket, Mobil cihazda 2 saniye içinde görünmeli.')
Non-Functional Criteria: Performans, güvenlik ve UI/UX standartları. (Örn: 'Uygulama açılış hızı 3 saniyenin altında olmalı.')
Edge Cases (Uç Durumlar): İnternet kesildiğinde, çok uzun bir not girildiğinde veya eşzamanlı olarak iki cihazdan aynı not düzenlendiğinde sistemin nasıl tepki vermesi gerektiği.
Çıktı Hedefi: Tartışmamızın sonunda, acceptance_criteria.md dosyasını oluştur. Bu döküman, projenin test aşamasındaki ana kontrol listemiz (Checklist) olacak.
Hazırsan, MVP kapsamımızdaki en kritik özellikten başlayarak kabul kriterlerini önermeye başla."
