**Türkçe** · [English](#english)

# Lisans notları

Burock DoCo aşağıdaki açık kaynaklı yazılımları ve yazı tipini kullanır.
Bu bileşenlerin lisans metinleri programın içinde de vardır: **F4 AYARLAR → hesaplar ve diğer → hakkında → lisanslar**.

1.2'den itibaren **gallery-dl**, **deno** ve **FFmpeg** (ffmpeg ve ffprobe) kurulum dosyasının içinde gelmez.
Program bunları ilk açılışta aşağıda yazan resmi adreslerden, değiştirilmemiş olarak indirir ve doğrular. Yeni sürümleri
daha sonra arka planda inebilir; aşağıdaki sürümler Burock DoCo 1.3 çıktığında indirilenlerdir. **yt-dlp** kurulum
dosyasıyla gelir ve kendini günceller.

## yt-dlp

- Görevi: videoları indiren motor
- Lisans: **The Unlicense** (kamu malı)
- Kaynak kodu: https://github.com/yt-dlp/yt-dlp
- Lisans metni: https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE

## gallery-dl

- Görevi: fotoğrafları ve çoklu gönderileri indirir
- Lisans: **GNU GPL v2**
- Sürüm: `1.32.22`
- İndirildiği yer: https://codeberg.org/mikf/gallery-dl/releases
- Kaynak kodu: https://codeberg.org/mikf/gallery-dl
- Lisans metni: https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt

## deno

- Görevi: yt-dlp'nin YouTube için kullandığı JavaScript çalıştırıcısı
- Lisans: **MIT**
- Sürüm: `2.9.9`
- İndirildiği yer: https://github.com/denoland/deno/releases
- Kaynak kodu: https://github.com/denoland/deno
- Lisans metni: https://github.com/denoland/deno/blob/main/LICENSE.md

## FFmpeg

- Görevi: indirilen görüntü ve sesi birleştirir, dosyaları başka formatlara dönüştürür ve onarır
- Lisans: **GNU GPL v3** (programın indirdiği derleme `--enable-gpl --enable-version3` ile derlenmiştir)
- Derleme: `n9.1-7-gb19b76de55` (BtbN'in FFmpeg-Builds derlemesi, GPL)
- İndirildiği yer: https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-11-30-12-45
- Bu derlemenin kaynak kodu: https://github.com/FFmpeg/FFmpeg/commit/b19b76de55
- Derleme betikleri: https://github.com/FFmpeg-Builds/FFmpeg-Builds
- Lisans metni: https://www.gnu.org/licenses/gpl-3.0.txt

## JetBrains Mono

- Görevi: programın yazı tipi
- Lisans: **SIL Open Font License 1.1**
- Kaynak: https://github.com/JetBrains/JetBrainsMono
- Lisans metni: https://openfontlicense.org/open-font-license-official-text/

## Tauri

- Görevi: programın penceresi ve altyapısı
- Lisans: **MIT** ya da **Apache 2.0**
- Kaynak: https://github.com/tauri-apps/tauri

---

<a id="english"></a>

## English

Burock DoCo uses the open-source software and the font below.
Their license texts are also inside the app: **F4 SETTINGS → accounts and more → about → licenses**.

Since 1.2, **gallery-dl**, **deno** and **FFmpeg** (ffmpeg and ffprobe) are not inside the installer. On the first start
the app downloads them, unmodified, from the official addresses below and verifies them. Newer versions may be downloaded
in the background later; the versions below are the ones downloaded when Burock DoCo 1.3 came out. **yt-dlp** comes with
the installer and updates itself.

### yt-dlp

- Purpose: the engine that downloads the videos
- License: **The Unlicense** (public domain)
- Source code: https://github.com/yt-dlp/yt-dlp
- License text: https://github.com/yt-dlp/yt-dlp/blob/master/LICENSE

### gallery-dl

- Purpose: downloads photos and posts with several items
- License: **GNU GPL v2**
- Version: `1.32.22`
- Downloaded from: https://codeberg.org/mikf/gallery-dl/releases
- Source code: https://codeberg.org/mikf/gallery-dl
- License text: https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt

### deno

- Purpose: the JavaScript runtime yt-dlp uses for YouTube
- License: **MIT**
- Version: `2.9.9`
- Downloaded from: https://github.com/denoland/deno/releases
- Source code: https://github.com/denoland/deno
- License text: https://github.com/denoland/deno/blob/main/LICENSE.md

### FFmpeg

- Purpose: joins the downloaded picture and sound, converts files to other formats and repairs them
- License: **GNU GPL v3** (the build the app downloads was made with `--enable-gpl --enable-version3`)
- Build: `n9.1-7-gb19b76de55` (BtbN's FFmpeg-Builds build, GPL)
- Downloaded from: https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-11-30-12-45
- Source code of this build: https://github.com/FFmpeg/FFmpeg/commit/b19b76de55
- Build scripts: https://github.com/FFmpeg-Builds/FFmpeg-Builds
- License text: https://www.gnu.org/licenses/gpl-3.0.txt

### JetBrains Mono

- Purpose: the app's typeface
- License: **SIL Open Font License 1.1**
- Source: https://github.com/JetBrains/JetBrainsMono
- License text: https://openfontlicense.org/open-font-license-official-text/

### Tauri

- Purpose: the app's window and foundation
- License: **MIT** or **Apache 2.0**
- Source: https://github.com/tauri-apps/tauri
