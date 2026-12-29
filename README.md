# 💧 Su İç — Saatlik Hatırlatıcı ve Su Takibi (PWA)

Ücretsiz, hesapsız, GitHub Pages üzerinde çalışan su içme hatırlatıcısı.
**09:00 – 22:00 arası her saat başı** "💧 Su iç" bildirimi gönderir; içilen suyu bardak/şişe/özel miktar olarak ekleyip günlük hedefi takip edersin.

Öğrencilerden **hesap, e-posta veya uygulama indirme istenmez**.

## İçindekiler
- `index.html` — arayüz, su sayacı, bildirim butonu
- `sw.js` — çevrimdışı önbellek + OneSignal push service worker
- `manifest.webmanifest` — PWA / Ana Ekrana Ekle tanımı
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — ikonlar
- `suic-hatirlatici.ics` — iPhone/Android Takvim için saatlik alarm (internetsiz yedek)
- `config.js` — OneSignal App ID
- `.github/workflows/hourly-reminder.yml` — saatlik bildirim gönderimi

## 1) Hemen çalışan kısım (5 dakika)
1. Bu klasörü GitHub'da **`suic`** adlı **public** repo'ya yükle.
2. Repo → **Settings → Pages** → *Build and deployment* → **Deploy from a branch** → `main` / `/(root)` → **Save**.
3. Birkaç dakika sonra `https://KULLANICIADI.github.io/suic/` adresi HTTPS olarak yayında olur.
4. **📅 Takvime Ekle** butonu ile `.ics` dosyasını açıp Takvim'e ekleyen herkes 09:00–22:00 arası her saat alarm alır — **internet gerekmez, ek hesap gerekmez**.

## 2) Gerçek PWA push bildirimi (iPhone dahil, ücretsiz)
iPhone'da bildirimin gelmesi için sunucudan push gerekir. OneSignal'in ücretsiz planı yeterlidir (10.000 abone/gönderim, kredi kartı yok).

1. [onesignal.com](https://onesignal.com) → ücretsiz hesap aç → **New App/Website**
   - Platform: **Web Push (Custom Code)**
   - **Site URL**: `https://KULLANICIADI.github.io` (yalnızca origin, `/suic` **yok**)
   - **App ID**'yi kopyala.
2. `config.js` dosyasına App ID'yi yaz ve commit et:
   ```js
   window.SUIC_CONFIG = { onesignalAppId: "APP_ID_BURAYA" };
   ```
3. OneSignal → **Settings → Keys & IDs** → **REST API Key**'i kopyala.
4. GitHub repo → **Settings → Secrets and variables → Actions → New repository secret**:
   - `ONESIGNAL_APP_ID` = App ID
   - `ONESIGNAL_REST_API_KEY` = REST API Key
5. **Actions** sekmesinden *Saatlik Su Ic Hatirlaticisi* işini **Run workflow** ile test et; bildirim gelmeli.
6. Otomatik gönderim: her gün Türkiye saati **09:00–22:00** arası her saat başı (`cron: '0 6-19 * * *'` UTC).

### iPhone'da kurulum (çok önemli)
Safari sekmesinde bildirim **gelmez**:

1. Safari'de `https://KULLANICIADI.github.io/suic/` adresini aç.
2. **Paylaş → Ana Ekrana Ekle** (iOS 26'da *Open as Web App* açık kalsın).
3. Eklenen **ikona dokunarak** uygulamayı aç.
4. **🔔 Bildirimleri Aç** butonuna dokun → **İzin Ver**.
5. Daha önce "İzin Verme" dedinse: ikonu sil → tekrar Ana Ekrana Ekle → ikondan aç → tekrar dene.

Android'de Chrome menüsü → **Ana ekrana ekle** → ikonu aç → **Bildirimleri Aç**.

### Sorun giderme
- OneSignal panelinde **Audience → Subscriptions** bölümünde aboneliğin `Subscribed` görünmeli.
- bildirim gelmiyorsa Actions → *Run workflow* çalıştırıp log'a bak; `secrets` tanımlı değilse gönderim atlanır.
- Öğrenci bildirimi kapatmak isterse uygulamada **🔔 Bildirimleri Aç/Kapat** butonuna tekrar basabilir.

## Notlar
- GitHub public repo içeriği herkese açıktır; öğrenci verisi veya gizli bilgi koymayın (API anahtarları yalnızca GitHub Secrets'ta saklanır).
- Tüm servisler (GitHub Pages, GitHub Actions, OneSignal Free) **ücretsizdir**.
