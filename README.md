<div align="center">

# ✨ Senden

**Mikro-hikayeler için Türkçe sosyal yazarlık platformu**

*500 kelime. Gerçek duygular. Seninle.*

[![React Native](https://img.shields.io/badge/React%20Native-0.81.5-61DAFB?style=flat-square&logo=react)](https://reactnative.dev)
[![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?style=flat-square&logo=expo)](https://expo.dev)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2024-F7DF1E?style=flat-square&logo=javascript)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-lightgrey?style=flat-square)](https://expo.dev)
[![Status](https://img.shields.io/badge/Durum-MVP%20Tamamlandı-brightgreen?style=flat-square)]()

</div>

---

## 📖 Proje Hakkında

**Senden**, Türkçe konuşan yazarlar ve okuyucular için tasarlanmış bir mikro-hikaye platformudur. Tumblr'ın hikaye estetiğinden ve Wattpad'in topluluk ruhundan ilham alarak oluşturulmuştur.

Kullanıcılar 500 kelimeye kadar yazılı hikayeler veya sesli gönderiler paylaşabilir, favori yazarlarını takip edebilir, hikayeleri keşfedebilir ve yazarlarla doğrudan iletişime geçebilir.

Uygulama tamamen **Türkçe** geliştirilmiştir; etiket sistemi, genre seçenekleri ve UI dili Türkçe okuyucu ve yazarlara özel tasarlanmıştır.

---

## ✨ Özellikler

### 📚 İçerik
- **Mikro-hikayeler** — maksimum 500 kelime, odaklı okuma deneyimi
- **Sesli gönderiler** — mikrofon ile anlık kayıt veya dosya yükleme, AudioCard bileşeni
- **6 genre** — Romantik, Gerçek Hayat, Distopya, Korku, Aile, Fantastik
- **Etiket sistemi** — `#istanbul`, `#gececalışması`, `#mikrofantastik` gibi 10'a kadar özel etiket
- **Tip sistemi** — okuyucunun yazara destek gönderebileceği toggle mekanizması

### 🏠 Feed
- Takip edilen yazarlar & keşif hikayeleri ayrı bölümlerde
- Beğeni ♥, yorum 💬, kaydet 🔖, paylaş ↗ aksiyonları
- Tek tıkla takip / takipten çıkma

### 🔍 Keşfet
- Başlık, yazar ve `#etiket` araması
- Genre filtresi
- Trend hikayeler & popüler etiketler bölümü

### ✍️ Yaz
- Başlık + içerik + genre + etiket editörü
- **Ses kaydı** — anlık kayıt, süre takibi, oynatma önizlemesi
- **Dosya yükleme** — cihazdan ses dosyası seçimi
- Kelime sayacı (500 limit)
- Yayına al / taslak kaydet toggle

### 👤 Profil & Sosyal
- Yazar profil sayfası (biyografi, istatistikler, hikaye listesi)
- Profil düzenleme
- Önerilen yazarlar keşif ekranı
- Kütüphane — kaydedilen hikayeler
- Chat — yazarla doğrudan mesajlaşma

### 🎨 Tema Sistemi
- 3 hazır tema: **Tumblr Mavisi** · **Siyah** · **Beyaz**
- Tüm renkler merkezi `theme.js` üzerinden yönetilir — anlık tema değişimi

---

## 🗂️ Proje Yapısı

```
senden/
├── App.js                          # Root navigator (Stack + Bottom Tabs)
├── app.json                        # Expo config
├── package.json
└── src/
    ├── theme.js                    # 3 tema + ThemeContext
    ├── data/
    │   └── index.js                # Mock hikayeler, yazarlar, bildirimler
    ├── components/
    │   └── AudioCard.js            # Ses oynatıcı bileşeni
    └── screens/
        ├── OnboardingScreen.js     # 3 slide'lı karşılama
        ├── LoginScreen.js          # Email/şifre + sosyal login UI
        ├── RegisterScreen.js       # Kayıt formu + tür seçimi
        ├── FeedScreen.js           # Ana akış
        ├── ExploreScreen.js        # Arama, genre filtresi, trendler
        ├── WriteScreen.js          # Yazı & ses editörü
        ├── StoryDetailScreen.js    # Hikaye detay sayfası
        ├── ProfileScreen.js        # Yazar profil sayfası
        ├── EditProfileScreen.js    # Profil düzenleme
        ├── SuggestedAuthorsScreen.js
        ├── LibraryScreen.js        # Kaydedilen hikayeler
        ├── ChatScreen.js           # Mesajlaşma
        ├── NotificationsScreen.js  # Bildirim akışı
        └── SettingsScreen.js       # Tema & hesap ayarları
```

---

## 🚀 Kurulum

### Gereksinimler

- [Node.js 18+](https://nodejs.org)
- [Expo Go](https://expo.dev/go) uygulaması (Android veya iOS)

### Adımlar

```bash
# 1. Repoyu klonla
git clone https://github.com/bilalorgen/senden.git
cd senden

# 2. Bağımlılıkları yükle
npm install

# 3. Başlat
npx expo start
```

Terminalde QR kod çıkacak — **Android** için Expo Go, **iOS** için kamera uygulamasıyla tara.

---

## 🛠️ Teknoloji Yığını

| Paket | Versiyon | Kullanım |
|---|---|---|
| `react-native` | 0.81.5 | Core framework |
| `expo` | ~54.0.0 | Build & geliştirme araçları |
| `@react-navigation/native` | ^6.1.18 | Stack + Tab navigasyon |
| `expo-av` | ~15.0.2 | Ses kaydı & oynatma |
| `expo-document-picker` | ~13.0.2 | Cihazdan dosya seçimi |
| `expo-linear-gradient` | ~15.0.8 | Gradient UI elementleri |
| `react-native-safe-area-context` | ~5.6.0 | Safe area yönetimi |
| `react-native-screens` | ~4.16.0 | Native ekran optimizasyonu |

---

## 🗺️ Yol Haritası

- [ ] **Supabase** entegrasyonu — auth, veritabanı, realtime
- [ ] Gerçek kullanıcı kaydı & giriş (email + Google/Apple)
- [ ] Hikaye yükleme & okuma istatistikleri
- [ ] Push notifications (Expo Notifications)
- [ ] Tip ödeme sistemi entegrasyonu
- [ ] App Store & Google Play yayını

---

## 👤 Geliştirici

**Bilal Örgen**

[![GitHub](https://img.shields.io/badge/GitHub-bilalorgen-181717?style=flat-square&logo=github)](https://github.com/bilalorgen)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-bilal--örgen-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/bilal-örgen-13az)

---

<div align="center">
<i>Senden — çünkü her hikaye senden gelir.</i>
</div>
