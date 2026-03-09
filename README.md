# Instagram Takip İsteği İptal – Parser

Instagram'dan indirdiğiniz `pending_follow_requests.html` dosyasını parse ederek **bekleyen takip isteklerini toplu iptal** etmenizi sağlayan tek sayfalık araç. Uzantı yok, sadece `index.html`.

## 🔒 Şifre ve Kullanıcı Adı Gerektirmez

**Instagram şifreniz ve kullanıcı adı bu araç tarafından hiçbir şekilde istenmez veya toplanmaz.**

- Script, zaten **giriş yaptığınız** tarayıcı oturumunu kullanır
- Tüm işlemler **sizin tarayıcınızda** gerçekleşir
- Verileriniz **hiçbir sunucuya gönderilmez**
- Parser sayfası tamamen **client-side** çalışır

## Nasıl Çalışır?

### 1. Girdi

- Kullanıcı `pending_follow_requests.html` dosyasını **seçer** veya içeriğini **yapıştırır**
- Bu dosya Instagram'ın "Verilerinizi indirin" özelliğiyle oluşturulur

### 2. Parse Mantığı

```javascript
// HTML içindeki tüm instagram.com/kullanici_adi linklerini bul
const regex = /instagram\.com\/([a-zA-Z0-9_.]+)/g;

// Sistem sayfalarını filtrele (accounts, explore, direct, reel, p, stories)
// Tekrarları kaldır (Set)
const usernames = [...new Set([...html.matchAll(regex)]
  .map(m => m[1])
  .filter(u => !['accounts','explore','direct','reel','p','stories'].includes(u)))];
```

- Regex ile `instagram.com/` sonrası kullanıcı adlarını çıkarır
- Sistem sayfalarını eler
- Tekrarları siler

### 3. Script Üretimi

Parse edilen kullanıcı adlarıyla **self-contained** bir JavaScript scripti üretilir:

| Adım | Ne yapıyor? |
|------|-------------|
| `getUserId(username)` | `web_profile_info` API ile username → user_id dönüşümü |
| `unfollowUser(userId)` | `POST /web/friendships/{id}/unfollow/` – Instagram'ın kendi endpoint'i |
| `getCookie('csrftoken')` | Oturum doğrulaması için cookie (zaten giriş yaptığınız oturum) |
| Döngü | Her kullanıcı için sırayla: user_id al → unfollow → 3 sn bekle |

### 4. Çıktı

- Script **panoya kopyalanır**
- Kullanıcı **instagram.com** açıp F12 → Console'a yapıştırır
- Script sadece `www.instagram.com` üzerinde çalışır (cookie + origin)
- Durdurmak için: `stopInstagramUnfollow()`

## Akış Özeti

```
pending_follow_requests.html  →  index.html  →  Script (panoya)
        ↓                            ↓
  Instagram ZIP              Regex + filtre
  indirme çıktısı             Kullanıcı adları
                                     ↓
                            instagram.com Console
                            (zaten giriş yapmış olmalısınız)
                                     ↓
                            API ile toplu iptal
```

## Kullanım

1. **index.html** dosyasını tarayıcıda açın (veya GitHub Pages: `https://serhatd0.github.io/instagram-takip-istegi-iptal/`)
2. `pending_follow_requests.html` dosyasını seçin veya içeriğini yapıştırın
3. (Opsiyonel) **Bu kullanıcıdan sonra başla** alanına bir kullanıcı adı yazın
4. **Parse Et & Scripti Kopyala** butonuna tıklayın
5. **instagram.com** açın, **giriş yapın** (normal şekilde), F12 → Console → Yapıştır → Enter

## Verilerinizi Nasıl İndirirsiniz?

1. Instagram uygulamasına girin
2. Profil → Menü (☰) → **Hareketlerin**
3. **Bilgilerini indir** → **Bilgileri indir veya aktar**
4. Hesabı seçin → **Cihaza indir**
5. ZIP'i açın → `followers_and_following/pending_follow_requests.html`

## Teknik

- **Tek dosya** – Bağımlılık yok, doğrudan tarayıcıda açılır
- **Client-side** – Veri sunucuya gönderilmez
- **Şifre/kullanıcı adı yok** – Sadece mevcut tarayıcı oturumunuz kullanılır
- **Instagram API** – `web_profile_info` + `friendships/unfollow` (resmi web arayüzüyle aynı)

## Uyarı

Eğitim amaçlıdır. Kendi sorumluluğunuzda kullanın.
