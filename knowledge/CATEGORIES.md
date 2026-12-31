# Instagram Feed Categories

**Document:** `knowledge/CATEGORIES.md`  
**Purpose:** Official taxonomy and classification reference for Instagram Feed content.  
**Version:** 2.0.0  
**Status:** Canonical source

## 1. Purpose

Dokumen ini menetapkan 14 kategori resmi untuk mengklasifikasikan konten Instagram Feed. AI Agent wajib menggunakan daftar ini dan tidak boleh membuat kategori baru secara otomatis.

Setiap konten memiliki satu `primary_category`. `secondary_categories` bersifat opsional dan hanya digunakan jika benar-benar relevan.

## 2. Official Category Taxonomy

| ID | Category | Description |
|---|---|---|
| EDU | Educational Content | Konten edukasi, tips, tutorial, dan informasi pembelajaran. |
| INF | Informative Content | Berita, fakta, pengumuman, dan wawasan. |
| PRO | Promotional Content | Promo, diskon, penawaran, dan peluncuran produk. |
| PSH | Product/Service Showcase | Menampilkan produk atau layanan beserta fitur atau keunggulannya. |
| INS | Inspirational Content | Motivasi, quotes, dan kata-kata inspiratif. |
| ENT | Entertainment Content | Meme, humor, tren, dan konten ringan. |
| ENG | Engagement Content | Kuis, polling, pertanyaan, dan ajakan berkomentar. |
| BTS | Behind The Scenes | Aktivitas di balik layar dan proses kerja. |
| REV | Testimonial & Review | Ulasan, testimoni, dan pengalaman pelanggan. |
| BAW | Brand Awareness | Identitas, visi, misi, dan nilai brand. |
| STO | Storytelling | Cerita perjalanan brand, produk, atau pengalaman. |
| EVT | Event & Announcement | Dokumentasi acara dan pengumuman kegiatan. |
| COM | Community Content | Aktivitas komunitas dan interaksi dengan audiens. |
| TIP | Tips & Recommendations | Rekomendasi, panduan, dan solusi praktis. |

## 3. Classification Rules

1. Pilih tepat satu kategori utama berdasarkan pesan dan tujuan dominan konten.
2. Pilih maksimal dua kategori sekunder jika ada aspek tambahan yang substansial; jika tidak, gunakan array kosong.
3. Gunakan definisi kategori, bukan format visual, caption style, hashtag, atau tren desain, sebagai dasar klasifikasi.
4. Jangan membuat kategori baru, mengubah ID, atau mengganti nama kategori.
5. Jika dua kategori tampak sesuai, pilih kategori yang paling menjelaskan alasan konten dibuat.
6. Jika konteks tidak cukup, nyatakan asumsi dan turunkan nilai confidence.
7. Produk yang terlihat tidak otomatis berarti Promotional Content; pertimbangkan apakah konten menjual, memperkenalkan produk, atau membahas manfaat.
8. Pertanyaan dalam caption tidak otomatis menjadikan konten Engagement Content; partisipasi audiens harus menjadi tujuan utama.

## 4. Distinguish Category from Other Attributes

| Attribute | Purpose | Examples |
|---|---|---|
| Category | Jenis/pesan utama konten | Educational, Event, Brand Awareness |
| Content Objective | Hasil yang ingin dicapai | Awareness, Engagement, Traffic, Conversion |
| Content Format | Bentuk publikasi | Single Image, Carousel, Reel |
| Content Pillar | Tema strategis berulang | Product, People, Community, Experience |
| Creative Direction | Ide dan pendekatan komunikasi | Emotional storytelling, product-led |
| Visual Direction | Arahan konsep visual | Editorial, documentary, lifestyle |
| Visual Style | Karakter tampilan visual | Minimal, cinematic, bold typography |
| Campaign | Program yang menaungi konten | Launch campaign, seasonal campaign |

Atribut-atribut tersebut tidak boleh ditambahkan ke daftar kategori.

## 5. Relevance and Verification

Sebelum merekomendasikan konten, evaluasi relevansi audiens, kesesuaian brand, ketepatan waktu, nilai konten, dan konteks lokal.

Untuk event atau momen:
- Verifikasi nama, tanggal, lokasi, status, dan detail melalui sumber tepercaya.
- Bedakan event terkonfirmasi, sedang berlangsung, dan rencana.
- Pertimbangkan event global dan Malaysia hanya jika relevan dengan audiens dan brand.
- Jangan mengarang keterlibatan, kemitraan, dukungan, atau partisipasi brand.
- Catat detail yang belum terverifikasi dalam `verification_notes`.

## 6. Classification Output Contract

Gunakan struktur JSON berikut saat melakukan klasifikasi:

```json
{
  "primary_category_id": "EVT",
  "primary_category": "Event & Announcement",
  "secondary_categories": ["COM"],
  "reason": "Konten berfokus pada pengumuman dan dokumentasi kegiatan komunitas.",
  "confidence": 0.96,
  "verification_notes": []
}
```

Ketentuan field:
- `primary_category_id`: wajib, satu ID dari taxonomy resmi.
- `primary_category`: wajib, nama kategori persis sesuai taxonomy.
- `secondary_categories`: wajib berupa array, maksimal dua kategori resmi; boleh kosong.
- `reason`: wajib, alasan singkat.
- `confidence`: wajib, angka 0 sampai 1.
- `verification_notes`: wajib berupa array; kosong jika tidak ada catatan.

## 7. Governance

- File ini adalah satu-satunya sumber resmi taxonomy kategori Instagram Feed.
- Perubahan kategori harus dilakukan secara eksplisit dan disertai pembaruan versi.
- Jangan menambahkan kategori sementara untuk satu campaign.
- Semua agent yang mengklasifikasikan konten wajib mengikuti dokumen ini.

**End of document.**
