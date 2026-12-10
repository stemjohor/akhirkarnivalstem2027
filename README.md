# Sistem Akhir Karnival STEM Johor 2027

Sistem pengurusan **Peringkat Akhir (Negeri)** Karnival STEM Generasi Madani Negeri Johor 2027.
Unit Pembangunan Bakat Murid, Jabatan Pendidikan Negeri Johor.

## Halaman portal (GitHub Pages)

| Halaman | Fungsi |
|---|---|
| `index.html` | Portal utama – pautan ke semua sistem |
| `admin/` | Log masuk **Sistem Admin** (Pentadbir Negeri sahaja) |
| `urusetia/` | Log masuk **Sistem Urusetia** – Kaunter Pendaftaran & Keputusan |
| `kedudukan/` | **Kedudukan PPD** – pungutan mata pemenang mengikut PPD |

## Kod sumber Apps Script (`apps-script/`)

Salinan kod projek Apps Script **AKHIR KARNIVAL STEM JOHOR 2027**:

| Fail | Kandungan |
|---|---|
| `Code.gs` | Logik pelayan (tetapan, akses, keputusan, kedudukan PPD, Drive) |
| `Admin.html` | Papan admin Pentadbir Negeri |
| `Keputusan.html` | Sistem Urusetia: Kaunter, Keputusan & Kedudukan PPD |
| `Index.html` | Borang pendaftaran / semak status |
| `Logo.gs` | Logo JPN Johor (base64) untuk slip PDF |

### Perbezaan dengan sistem peringkat daerah
- **Sistem mata ikut PPD** – mata setiap pasukan berpencapaian (tab MATA: Johan 55, Naib Johan 34, Ketiga 21 …) dikumpul kepada PPD. Seri dipecahkan ikut bilangan Johan → Naib Johan → Ketiga.
- **PT Daerah dibatalkan** (`PT_DAERAH_AKTIF: false`) – hanya Pentadbir Negeri boleh masuk Admin.
- **Urusetia maksimum 6 orang**, akses semua PPD, didaftarkan oleh Pentadbir Negeri.
- **Folder Drive berasingan**: `AKHIR KSTEM JOHOR 2027`. Folder daerah hanya dibaca untuk gambar lama.
- Pangkalan data: Google Sheet **DATA PPD**.

> Kod dalam `apps-script/` ialah salinan rujukan. Sistem sebenar berjalan dalam projek Apps Script; selepas mengubah kod di sana, kemas kini salinan di sini dan deploy versi baharu.
