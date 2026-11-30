---
name: figcraft-snapshot
description: 'Tangkap elemen atau halaman web live jadi layer .fig editable (auto layout flex/grid, teks, vektor SVG, gambar) untuk di-paste ke FigCraft memakai ekstensi browser FigCraft Snapshot (v0.4.0). Use for figcraft snapshot, capture web ke figcraft, html to figcraft, salin elemen web.'
license: MIT
metadata:
  swanwright_sector: coding
  swanwright_src: joaosantos99/figcraft-snapshot
  swanwright_sha: 3bdba10a7044697d324267e741071b24ce7bc8c5
  swanwright_original_id: lumitome__figcraft-snapshot
  swanwright_original_name: figcraft-snapshot
---

# FigCraft Snapshot — Tangkap Web Live ke Layer `.fig` Editable

Salin elemen atau seluruh halaman web live langsung ke clipboard sebagai struktur `.fig` yang dapat diedit di **FigCraft** (`storytold/figcraft`) — mencakup auto layout (`flex`/`grid`), teks, vektor SVG, dan gambar.

## Batas yang jujur — baca dulu

- **`figcraft-snapshot` (`https://github.com/joaosantos99/figcraft-snapshot`, MIT) adalah ekstensi browser lokal (Chrome MV3 & Firefox)** — **bukan** server MCP dan **bukan** CLI.
- Ekstensi ini **tidak mengirim data ke jaringan** dan **tidak berjalan otomatis** saat halaman dibuka: izin bawaan hanya `activeTab` + `scripting` (ditambah `<all_urls>` opsional khusus bila perlu menjangkau iframe lintas-domain).
- Agent tidak mengendalikan ekstensi secara otomatis tanpa sesi browser yang memuat ekstensi secara eksplisit (lihat bagian otomasi browser di bawah).

## Kapan pakai skill ini vs tool Lumitome lain

| Kebutuhan | Gunakan |
|---|---|
| Salin elemen atau halaman web live menjadi **layer `.fig` editable** (auto layout flex/grid, teks, vektor SVG, gambar) ke **FigCraft** | **`figcraft-snapshot`** (skill ini) |
| Ambil HTML statis + screenshot PNG untuk audit deterministik `Design-Gate` / `loopdesign` | **`harness/design-snapshot.mjs`** (lihat skill `loopdesign`) |
| Manipulasi, inspeksi, atau ekspor kanvas FigCraft secara terprogram oleh agent setelah layer masuk | **MCP `figcraft`** (`LUMI_MCP=<default>,figcraft`, pin `v0.18.1`, lihat `external-tools`) |

## Install terpin (`v0.4.0`)

Selalu cocokkan hash SHA-256 sebelum memuat paket zip secara manual:

### Chrome / Edge / Brave / Arc (rekomendasi)

1. Pasang langsung dari Chrome Web Store dengan ID `ceccdbmgbhehpcnkmnkgaccibcdefhei`, atau unduh arsip rilis resmi `figcraft-snapshot-0.4.0-chrome.zip`.
2. Verifikasi checksum sebelum ekstrak:
   - `sha256:d8b2888b17a67904e4665e80fd7faa51b7e57cacc9f6020478dd5ac3b06eb9ad`
3. Ekstrak zip, buka `chrome://extensions`, aktifkan **Developer mode**, lalu klik **Load unpacked** dan pilih folder hasil ekstrak.

### Firefox

1. Unduh arsip rilis resmi `figcraft-snapshot-0.4.0-firefox.zip`.
2. Verifikasi checksum sebelum memuat:
   - `sha256:9f799afb339982e133bc0759da1f4cd8f66ffff626dd108a95bb589436736396`
3. Buka `about:debugging#/runtime/this-firefox`, klik **Load Temporary Add-on**, lalu pilih file zip atau `manifest.json` di dalamnya.

### Verifikasi SHA-256 (Linux / macOS)

```bash
sha256sum figcraft-snapshot-0.4.0-chrome.zip
sha256sum figcraft-snapshot-0.4.0-firefox.zip
```

## Cara pakai & pintasan

1. Buka halaman web target di browser.
2. Tekan **`Alt+Shift+S`** (atau klik ikon toolbar FigCraft Snapshot) untuk membuka picker elemen.
3. Arahkan kursor ke elemen target, lalu haluskan seleksi dengan tombol panah:
   - `↑` — naik ke elemen induk (parent) / seluruh halaman / keluar dari iframe
   - `↓` — turun ke anak pertama / masuk ke dalam iframe
   - `←` / `→` — berpindah ke elemen saudara (sibling)
4. Tangkap hasil ke clipboard:
   - **`Enter`** atau **klik** — tangkap elemen terpilih saja
   - **`Ctrl+Enter`** / **`Cmd+Enter`** — tangkap seluruh halaman (otomatis melakukan scroll untuk memicu lazy-load)
5. Pindah ke **FigCraft**, lalu tekan **`Ctrl+V`** / **`Cmd+V`** untuk menempel layer ke kanvas.

## Otomasi browser / kontribusi (opsional, dari `AGENTS.md` upstream)

- **Build lokal (butuh Bun ≥ 1.3):**
  ```bash
  bun install && bun run build
  ```
  Artefak ekstensi Chrome MV3 dihasilkan di `.output/chrome-mv3`.
- **Uji Playwright Chromium:**
  - Pakai `channel: "chromium"` dengan `launchPersistentContext` serta argumen `--disable-extensions-except=<dir> --load-extension=<dir>`.
  - Pada salinan manifest khusus pengujian, tambahkan `host_permissions: ["<all_urls>"]` agar injeksi melalui service worker `chrome.scripting.executeScript` dapat berjalan tanpa klik toolbar manual.
  - Berikan izin konteks `clipboard-read` dan `clipboard-write` untuk membaca payload hasil tangkapan.
- **Format output `.fig` di clipboard:**
  - Payload clipboard ditulis sebagai HTML dengan data base64 di antara penanda `(figma)` dan `(/figma)`, membungkus arsip zip berisi `canvas.fig` (`fig-kiwi` v101), `meta.json`, dan `images/<sha1>`.
  - Verifikasi output terhadap importer Rust `figcraft-format` bila mengembangkan atau memodifikasi ekstensi.

## Batasan yang diketahui (known limits)

- **Shadow & blur:** tidak mengekspor `box-shadow` (kecuali shadow spread-only seperti utilitas Tailwind `ring-*` yang dikonversi menjadi stroke), serta tidak mengekspor `filter` maupun `backdrop-filter`.
- **Transformasi & arah flex:** elemen yang dirotasi atau di-skew ditempel lurus pada bounding box; `row-reverse` dan `column-reverse` ditempel dengan urutan maju.
- **Grid CSS:** track `fr` pada CSS Grid dikonversi menjadi ukuran piksel terukur.
- **Pseudo-element:** `::before` dan `::after` hanya diekspor sebagai kotak terposisi absolut (konten teksnya tidak ikut diekspor).
- **Elemen yang dilewati:** teks isi `<textarea>`, kanvas WebGL tanpa `preserveDrawingBuffer`, CSS gradient mask, serta gambar cross-origin tanpa header CORS akan dilewati.
- **Halaman terproteksi:** halaman internal browser (`chrome://`, `about:blank`, dan halaman extension store) tidak dapat di-capture.

## Delegasi

- Instalasi & aktivasi MCP `figcraft` (`v0.18.1`) → skill `external-tools`
- Audit desain & screenshot statis (`harness/design-snapshot.mjs`) → skill `loopdesign`
- Audit screenshot UI untuk bikin `design.md` / prototipe baru → skill `stitch-ui`
