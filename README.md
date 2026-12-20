# Denezo Client (mod) v0.2.1 — Fabric 1.21.11

Sadece istemci. Denezo Client launcher'ı bu modu otomatik kurar ve kilitler (silinemez, kapatılamaz).

- **Ana menü:** Vanilla menünün yerine Denezo resmi. Sadece saçlar dalgalanır (çizim yok, hazır resim). Butonlar solda, yarı saydam cam.
- **Sağ Shift:** Modül listesi. Şimdilik 2 modül:
  - **Şeytan Kanatları** (Kozmetik): siyah/kızıl kanatlar ve kırmızı hale. Boyut ve çırpma ayarlı. Sadece kendi karakterinde, üçüncü kişi bakışında görünür.
  - **Fullbright**: karanlıkta her yer aydınlık (sadece istemcide).
- **ESC menüsü:** Arka plan da aynı resim (modül listesinden kapatılabilir).

Ayar dosyası: `config/denezoclient.properties`.

## Derleme (GitHub)
1. Bu klasörün içindekileri yeni bir repoya yükle (repo adında nokta olmasın).
2. Actions > Build jar çalışınca `DenezoClient-jar` artifact'ından `DenezoClient-0.2.1.jar` iner.
3. Jar'ı launcher'ın `bundled-mods/` klasörüne koy (launcher kilitli paket olarak kurar).

Not: Resim sana ait kaynaktandır; yayınlarsan kullanım hakkı senin sorumluluğundadır. Kod gerçek Minecraft ile derlenip denenmedi.

## v0.2.1
- ESC menüsü: butonlar yarı saydam cam, menü açılırken butonlar soldan kayarak belirir (vanilla butonlar görünmez olur, tıklama aynen çalışır).
- Kasma koruması (Sağ Shift listesi > OYUN): FPS 5 saniye boyunca 30'un altında kalırsa çizim mesafesi, parçacıklar ve uzak varlıklar adım adım kısılır. Ayar dosyasına yazılmaz. İstersen kapatılır.
- Launcher ile birlikte: Sodium ve Fabric API zorunlu paket; launcher kurulmadan oyunu başlatmaz.
