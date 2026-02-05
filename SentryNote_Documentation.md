## 1. Requirements (Gereksinimler)

### User Personas
- **The Privacy Enthusiast**: Hassas bilgilerini dev teknoloji şirketlerinden korumak isteyen profesyoneller.
- **The Information Architect**: Notları üzerinden organize ve hızlı erişim isteyen ileri seviye kullanıcılar.

### Functional Requirements
- **Local-First Not Yönetimi**: Çevrimdışı tam işlevsellik (CRUD).
- **E2EE Senkronizasyon**: Not içerikleri cihazda şifrelenerek sunucuya gönderilir. Meta veriler (başlık, tarih, etiketler) şifrelenmez.
- **Basit Arama**: Başlık ve etiketlerde tam metin araması.

### Non-Functional Requirements
- **Güvenlik**: AES-256 standartları ile içerik şifreleme.
- **Performans**: Uygulama açılışının 2 saniyenin altında olması, arama < 200ms.
- **Çakışma Yönetimi**: "Last Write Wins" (LWW) politikası + kullanıcıya uyarı gösterimi.

---

## 2. MVP Scope (Ürün Kapsamı)

### MVP Felsefesi
En basit çalışan ürünle **gizlilik** ve **hız** vaadini test etmek.

### Must-Have (Olmazsa Olmazlar)
- ✅ Local-First CRUD işlemleri (not ekleme, düzenleme, silme, listeleme).
- ✅ E2EE: Not içerikleri şifrelenmiş, meta veriler şifrelenmemiş.
- ✅ Basit tam metin araması (başlık + etiketler).
- ✅ Basit senkronizasyon: Polling ile çoklu cihaz desteği.

### Won't-Have (Kapsam Dışı - Post-MVP)
- ❌ Semantik/AI destekli arama (v1.1'e atıldı).
- ❌ Zengin medya (ses/resim/video).
- ❌ Agentic özellikler (otomatik etiketleme, aksiyon önerileri).
- ❌ Dış API entegrasyonları (IMDB, hava durumu vb.).
- ❌ FCM push bildirimleri (Nice-to-Have - v1.1'e atıldı).
- ❌ İşbirlikçi düzenleme (Operational Transform/CRDT).

### MVP Teknik Özeti
- Plain text notlar.
- Master Key ile **sadece içerik** şifrelenir.
- Meta veriler (başlık, tarih, etiketler) açık saklanır.
- Basit full-text search (başlık + etiketlerde LIKE/CONTAINS sorgusu).

---

## 3. System Design (Sistem Tasarımı)

### Mimari Yaklaşım
- **Clean Architecture** ve **Ports-and-Adapters** yapısı.
- Web/Mobil arasında %80 kod paylaşımı (`packages/core`).

### Veri Modeli
```typescript
// Firestore'da şu şekilde saklanır:
{
  id: "note-123",
  userId: "user-456",
  title: "Haftalık Standup Notları", // ŞİFRELENMEMİŞ
  tags: ["iş", "toplantı"],          // ŞİFRELENMEMİŞ
  createdAt: 1707123456,             // ŞİFRELENMEMİŞ
  updatedAt: 1707123789,             // ŞİFRELENMEMİŞ
  contentEncrypted: "U2FsdGVkX1..."  // ŞİFRELENMİŞ İÇERİK
}
```

### Güvenlik Mimarisi
- **Key Derivation**: PBKDF2 ile cihazda Master Key türetimi (100,000 iterasyon).
- **İçerik Şifreleme**: AES-256-GCM ile not içeriği şifrelenir.
- **Meta Veriler**: Başlık, etiketler, tarih **açık** saklanır (Firestore sorguları için).

### Arama Nasıl Çalışır?
```typescript
// Basit tam metin araması
function searchNotes(query: string, notes: Note[]) {
  const lowerQuery = query.toLowerCase();
  return notes.filter(note => 
    note.title.toLowerCase().includes(lowerQuery) ||
    note.tags.some(tag => tag.toLowerCase().includes(lowerQuery))
  );
}
```

**Örnek**:
- Arama: "toplantı"
- Sonuç: "Haftalık Standup Notları" (etiket: "toplantı" eşleşti)

### Senkronizasyon Stratejisi
```
1. Kullanıcı notu kaydeder → Yerel DB'ye yazılır (WatermelonDB).
2. Arka planda:
   - İçerik şifrelenir.
   - Meta veriler + şifreli içerik Firestore'a gönderilir.
3. Diğer cihazlar:
   - Her 30 saniyede polling yapar.
   - updatedAt > lastSyncTime olan notları indirir.
   - Şifreyi çözer, yerel DB'ye yazar.
4. Çakışma durumunda:
   - Last Write Wins (timestamp'e göre).
   - Kullanıcıya "Bu not başka cihazda güncellendi" uyarısı.
```

---

## 4. Tech Stack (Teknoloji Yığını)

### Frontend
- **Web**: React + Vite
- **Mobil**: React Native

### Kod Yönetimi
- **Monorepo**: Turborepo
- **Core Logic**: `packages/core` (Pure TypeScript)
  - Şifreleme modülü
  - Firestore senkronizasyon mantığı
  - Arama modülü (basit filtreleme)

### Yerel Veritabanı
- **Mobil**: `@nozbe/watermelondb` (SQLite tabanlı, offline-first)
- **Web**: IndexedDB (Dexie.js wrapper)

### Backend Servisleri (Firebase)
- **Auth**: Firebase Auth
- **Database**: Firestore (NoSQL)
  - Meta veriler açık saklanır (sorgulanabilir).
  - İçerik şifrelenmiş blob olarak saklanır.

### Şifreleme
- **Web**: SubtleCrypto API (AES-256-GCM)
- **Mobil**: `react-native-quick-crypto` (native performans)

---

## 5. Kabul Kriterleri (Acceptance Criteria)

### E2EE Success Condition
- Firestore'da `contentEncrypted` alanına bakıldığında içerik tamamen okunamaz (ciphertext).
- Meta veriler (`title`, `tags`) açık okunabilir.

### Consistency Success Condition
- Web'de kaydedilen not mobilde en geç **30 saniye** içinde belirmeli (polling döngüsü).

### Local-First Success Condition
- İnternet yokken eklenen 10 not, bağlantı geldiğinde veri kaybı olmadan senkronize olmalı.

### Arama Success Condition
- "toplantı" araması → başlık veya etiketinde "toplantı" geçen tüm notlar bulunmalı.
- Arama süresi < 200ms.

### Edge Case Yaklaşımı
- **Race Condition**: Aynı anda yapılan düzenlemelerde LWW + kullanıcıya "Not başka cihazda değiştirildi" uyarısı.
- **Master Key Reset**: Şifreyi unutursa verilere erişemeyeceğine dair net uyarı + "Kurtarma Kodu" sistemi (12 kelimelik seed phrase).

### Definition of Done
- ✅ %60 birim test kapsamı (kritik akışlar).
- ✅ 30MB altı uygulama paketi (AI modeli yok).
- ✅ Arama < 200ms.
- ✅ Uygulama açılışı < 2 saniye.

---

## 6. Post-MVP Roadmap (Nice-to-Have)

### v1.1 (Q2 2025)
- ✨ Semantik/AI destekli arama (embedding modeli).
- ✨ FCM push bildirimleri (sessiz sync).
- ✨ Not geçmişi (version history).

### v1.2 (Q3 2025)
- ✨ İşbirlikçi düzenleme (basit CRDT).
- ✨ Zengin medya desteği (resim ekler).
- ✨ Otomatik etiketleme (AI tabanlı).

### v2.0 (Q4 2025)
- ✨ Agentic özellikler (aksiyon önerileri).
- ✨ Dış API entegrasyonları (hava durumu, haberler).

---

## 7. Teknik Notlar

### Neden Meta Veriler Şifrelenmedi?
- **Firestore Sorguları**: Şifreli veriyi sorgulamak imkansız.
- **Performans**: Tüm notları indirip istemcide çözmek mobilde yavaş.
- **Trade-off**: Başlık/etiket görünür ama **içerik tamamen korumalı**.

### Basit Arama vs Semantik Arama
- **MVP**: Basit LIKE/CONTAINS sorgusu (hızlı, sıfır overhead).
- **v1.1**: Embedding modeli ile anlam tabanlı arama (örn: "toplantı" → "standup", "brief" de bulur).

### Polling vs FCM
- **MVP**: 30 saniye polling (basit, güvenilir).
- **v1.1**: FCM eklenecek (instant sync).
- **Neden Şimdi Değil**: FCM entegrasyonu +2 hafta, MVP'yi geciktirir.

---

## 8. Geliştirme Takvimi (Tahmini)

| **Faz** | **Süre** | **Çıktı** |
|---------|----------|-----------|
| **Setup & Core** | 1 hafta | Monorepo, Firebase, şifreleme modülü |
| **Local CRUD** | 2 hafta | WatermelonDB entegrasyonu, offline CRUD |
| **Sync Logic** | 2 hafta | Firestore polling, çakışma yönetimi |
| **Basit Arama** | 1 hafta | Full-text search (başlık + etiketler) |
| **UI/UX** | 2 hafta | React + RN arayüz |
| **Test & QA** | 1 hafta | Birim testler, kabul testleri |
| **TOPLAM** | **9 hafta** | MVP ready |

---

## 9. Riskler ve Mitigasyon

| **Risk** | **Etki** | **Çözüm** |
|----------|----------|-----------|
| Master Key kaybı | Veri kaybolur | Kurtarma kodu sistemi (12 kelime) |
| Polling yavaş | Senkronizasyon gecikmesi | v1.1'de FCM ekle |
| LWW veri kaybı | Kullanıcı şikayeti | Net uyarı + version history (v1.1) |
| Basit arama yetersiz | Kullanıcı etiketlemeyi unutur | v1.1'de semantik arama ekle |

---

## 10. Başarı Metrikleri

- 📊 **MAU (Aylık Aktif Kullanıcı)**: 500+ (İlk 3 ay).
- 🔒 **E2EE Adoption**: %100 (tüm notlar şifrelenmiş).
- ⚡ **Ortalama Arama Süresi**: < 200ms.
- 📱 **Uygulama Boyutu**: < 30MB.
- ⭐ **App Store Rating**: > 4.0/5.

---

## 11. Özellik Karşılaştırması

| **Özellik** | **MVP** | **v1.1** | **v2.0** |
|-------------|---------|----------|----------|
| Local-First CRUD | ✅ | ✅ | ✅ |
| E2EE İçerik | ✅ | ✅ | ✅ |
| Basit Arama | ✅ | ✅ | ✅ |
| Semantik Arama | ❌ | ✅ | ✅ |
| FCM Push | ❌ | ✅ | ✅ |
| Zengin Medya | ❌ | ❌ | ✅ |
| Agentic AI | ❌ | ❌ | ✅ |

---

**Son Notlar**:
- AI/Semantik arama tamamen çıkarıldı → **Uygulama boyutu 30MB'ın altına düştü**.
- MVP sadece **basit tam metin araması** yapacak (başlık + etiketler).
- Geliştirme süresi **9 haftaya** düştü (2 hafta kazanıldı).
- Kullanıcılar iyi etiketleme yaparsa basit arama yeterli olacak.
- v1.1'de semantik arama eklendiğinde **"Game Changer"** feature olarak pazarlanabilir.
