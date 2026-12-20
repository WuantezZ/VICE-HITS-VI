# VICE HITS · v1.1.0

**802 tracks · 23 sources · 52 hours · 18.3 MB download**

[English](#english) · [Türkçe](#türkçe)

## English

VICE HITS adds one station to the GTA VI radio wheel. It brings familiar hits and deep cuts from 23 sources into a single shuffled rotation, playing directly from your local `audio.rpf`. No duplicate MP3 library or streaming subscription is required for the game soundtrack.

- The playlist shuffles again after each cycle. A new session starts a fresh shuffle.
- The radio clock advances when you tune away.
- Each `.vhit` file points to one recording. Remove a reference to leave that song out of the rotation, or add your own music.
- The download contains no licensed song recordings. The station reads the original game audio on demand. No separate MP3 library is required.

### Installation

Requires Windows x64, VODKA with [VISE](https://github.com/letilav0/VISE) and GTA VI build **1.0.2.1**. The catalog expects the matching `audio.rpf` file of **28,543,454,672 bytes**.

1. Close the game and extract `VICE-HITS-v1.1.0.zip` completely.
2. Back up any existing `plugins/gta6-custom-radio.asi` and `plugins/gta6-custom-radio/` outside the plugins folder. Keep your personal music. Do not combine this build with `vi_radio.asi`, which uses the same station ID.
3. Run `Set-Game.cmd` in the extracted folder. Enter the path to the **folder containing** `audio.rpf`, without quotation marks. Wait for **OK**.
4. Copy the extracted `plugins` folder into your VODKA folder. The ASI should sit directly inside `vodka-win64/plugins/`.
5. Start the game, enter a vehicle and select **VICE HITS** on the radio wheel.

### Customize the playlist

Close the game before editing `plugins/gta6-custom-radio/music/`. Move unwanted `.vhit` files outside that folder and add your own MP3, FLAC, WAV or OGG files. Keep at least one playable track. Copying the old MP3 collection back alongside its references will cause repeats. See `Tracks.csv` for the catalog.

If you move the game, update `plugins/gta6-custom-radio/vice-audio.txt` with the full path **including** `audio.rpf`. To uninstall, move the ASI and matching folder out of `plugins`. Restore your previous backup if needed.

### Optional Radio Controls v1.0.0

Install `RadioControls.asi` separately for the controls below. VICE HITS can play without the panel.
Click the link to download: https://github.com/WuantezZ/Radio-Controls-VI

### Controls

Keep the vehicle radio wheel open. On the default Xbox layout, hold D-pad Left. Release any trigger already held when opening the wheel, then press it again to seek.

| Action | Xbox | Keyboard | Availability |
|---|---|---|---|
| Seek backward / forward | LT / RT | `U` / `O` | Broadcasts with timing data and seek support |
| Volume down / up | B / Y | `9` / `0` | Game stations, VICE HITS and Spotify |
| Restart / skip segment | View / Menu | `-` / `=` | Game stations |
| Previous / next track | View / Menu | `-` / `=` | VICE HITS and Spotify |
| Pause / resume | RS | `P` | VICE HITS and Spotify |
| Cycle sources | X | `.` | VICE HITS when multiple sources are available |
| Toggle track repeat | LS | `[` | Local and archive tracks |

**RS** and **LS** mean clicking the right and left sticks. A light trigger press seeks 1 second. A full press or keyboard input seeks 5 seconds. Hold to repeat. Volume changes by 5 points per step. Punctuation keys follow the US keyboard layout.

**Spotify** — Start a song in Spotify, select VICE HITS, then press X or `.` with the wheel open. Available commands depend on the player, account and broadcast.

## Türkçe

VICE HITS, GTA VI radyo menüsüne yeni bir istasyon ekler. Oyunun lisanslı müziklerinden tanıdık hitleri de içeren **802 parçalık** listeyi 23 kaynaktan bir araya getirir. Şarkıları doğrudan oyunundaki `audio.rpf` dosyasından çalar. Yaklaşık 52 saatlik müzik için ayrıca MP3 indirmen veya Spotify kullanman gerekmez.

Liste her tur sonunda yeniden karıştırılır. Yeni oyun oturumunda sıra değişebilir. Başka istasyona geçtiğinde yayın saati ilerlemeye devam eder. Mod paketinde lisanslı ses kayıtları bulunmaz.

### Kurulum

Windows x64, VODKA, [VISE](https://github.com/letilav0/VISE) ve **GTA VI 1.0.2.1** gerekir. Desteklenen `audio.rpf` dosyasının boyutu **28.543.454.672 bayttır**.

1. Oyunu kapat ve `VICE-HITS-v1.1.0.zip` dosyasını tamamen çıkar.
2. Önceki `plugins/gta6-custom-radio.asi` dosyasını ve `plugins/gta6-custom-radio/` klasörünü varsa plugins dışına yedekle. Kişisel müziklerini sakla. Aynı istasyon kimliğini kullanan `vi_radio.asi` ile birlikte yükleme.
3. Çıkardığın klasörde `Set-Game.cmd` dosyasını çalıştır. `audio.rpf` dosyasının **bulunduğu klasörün** yolunu tırnaksız gir ve **OK** yazısını bekle.
4. Paketteki `plugins` klasörünü VODKA ana klasörüne kopyala. ASI dosyası doğrudan `vodka-win64/plugins/` altında olmalı.
5. Oyunu başlat, bir araca bin ve radyo menüsünden **VICE HITS** istasyonunu seç.

### Kendi müziğini ekleme

Oyunu kapatıp `plugins/gta6-custom-radio/music/` klasörünü aç. Her `.vhit` bir şarkıya işaret eder. İstemediklerini klasör dışına taşı. Kendi MP3, FLAC, WAV veya OGG dosyalarını ekleyebilirsin. En az bir çalınabilir parça bırak. Eski MP3 arşivini aynı parçaların referanslarıyla birlikte kullanırsan şarkılar tekrarlanır. Tam liste `Tracks.csv` dosyasında.

Oyun klasörünü taşırsan `plugins/gta6-custom-radio/vice-audio.txt` dosyasına bu kez **audio.rpf dahil tam dosya yolunu** yaz. Modu kaldırmak için ASI dosyasını ve aynı adlı klasörü plugins dışına taşı. Gerekirse eski yedeğini geri yükle.

### İsteğe bağlı Radio Controls v1.0.0

Aşağıdaki kontroller için `RadioControls.asi` ayrıca kurulmalıdır. VICE HITS bu panel olmadan da müzik çalar.
İndirmek için: https://github.com/WuantezZ/Radio-Controls-VI

### Kontroller

Araçta radyo menüsünü açık tut. Varsayılan Xbox düzeninde sol yön tuşunu basılı tutarak açabilirsin. Menü açıldığında basılı olan gaz veya fren tetiğini önce bırak, ardından sarma için yeniden bas.

| İşlev | Xbox | Klavye | Kullanılabildiği yer |
|---|---|---|---|
| Geri / ileri sar | LT / RT | `U` / `O` | Süre bilgisi sağlayan yayınlar |
| Sesi azalt / artır | B / Y | `9` / `0` | Oyun radyoları, VICE HITS ve Spotify |
| Mevcut bölümü başa al / sonraki bölüme geç | View / Menu | `-` / `=` | Oyun radyoları |
| Önceki / sonraki parça | View / Menu | `-` / `=` | VICE HITS ve Spotify |
| Duraklat / devam et | RS | `P` | VICE HITS ve Spotify |
| Kaynak değiştir | X | `.` | Birden fazla kaynak varsa VICE HITS içinde |
| Parça tekrarını aç / kapat | LS | `[` | Yerel parçalar ve oyun arşivinden okunan parçalar |

**RS** sağ çubuğa, **LS** sol çubuğa basmak demek. Hafif tetik basışı 1 saniye, tam basış veya klavye 5 saniye sarar. Basılı tutunca işlem tekrarlanır. Ses her adımda 5 puan değişir. Klavye simgeleri ABD düzenine göredir. Türkçe klavyede noktalama tuşlarının yerleri değişebilir.

**Spotify** için uygulamada bir parça başlat. Oyunda VICE HITS'i seç ve radyo menüsü açıkken X veya `.` ile kaynak değiştir. Spotify'ın izin verdiği komutlar hesaba, cihaza ve yayına göre değişebilir.

## Credits

Based on [GTA6 Custom Radio v1.9.2 by kunaiss](https://github.com/kunaiss/GTA-6-Custom-Radio-Station/releases/tag/v1.9.2), with archive playback using [libopus](https://opus-codec.org/) and track identification aided by [AWC tools](https://github.com/Albotterin/AWC_from_RPF9_Extractor) and the [game credits](https://www.rockstargames.com/VI/credits). See the Credits folder for notices. Unofficial fan project. Music belongs to its respective rights holders.

### Build details

Local build with modified playback, controls bridge and UI. Credits/SOURCE.txt identifies the upstream version. Check upstream redistribution permissions before publication.
