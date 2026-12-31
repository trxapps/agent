# Instagram Content Categories

**Document:** `categories.md`  
**Purpose:** Menjadi referensi utama bagi AI Agent untuk mengidentifikasi dan memilih kategori konten Instagram.  
**Language:** English category names with Indonesian descriptions.  
**Version:** 1.0.0

---

## 1. Purpose and Scope

Dokumen ini menetapkan taksonomi kategori konten Instagram yang konsisten. AI Agent menggunakan kategori untuk menjelaskan **topik atau tujuan utama sebuah konten**, bukan bentuk visual, format publikasi, atau gaya kreatifnya.

Setiap konten harus memiliki:
- **Primary Category:** satu kategori utama yang paling mewakili isi konten.
- **Secondary Category:** opsional, maksimal dua kategori tambahan jika memang relevan.

Pilih kategori berdasarkan pesan utama yang benar-benar disampaikan. Jangan memilih kategori hanya berdasarkan elemen visual, caption, hashtag, atau format posting.

---

## 2. Category Taxonomy

### 2.1 Core Categories

| ID | Category | Description | Typical Content |
|---|---|---|---|
| EDU | Educational Content | Konten yang memberikan pengetahuan atau membantu audiens memahami suatu topik. | Edukasi, tutorial, how-to, explainer, fakta edukatif. |
| INF | Informative Content | Konten yang menyampaikan informasi, fakta, berita, pembaruan, atau pengumuman yang relevan. | Informasi publik, update, fakta, berita terkurasi, pengumuman. |
| PRO | Promotional Content | Konten yang secara langsung mendorong minat atau tindakan terhadap penawaran komersial. | Promo, diskon, campaign penjualan, penawaran khusus, peluncuran. |
| PRD | Product & Service Showcase | Konten yang memperkenalkan atau menonjolkan produk, layanan, fitur, atau keunggulannya. | Product highlight, service overview, fitur, detail produk, demonstrasi. |
| INS | Inspirational Content | Konten yang membangkitkan motivasi, aspirasi, atau emosi positif. | Kutipan, pesan motivasi, pencapaian, aspirasi, kisah inspiratif. |
| ENT | Entertainment Content | Konten yang tujuan utamanya menghibur audiens. | Humor, meme, permainan ringan, tren hiburan, konten relatable. |
| ENG | Engagement Content | Konten yang secara khusus mengundang partisipasi atau respons audiens. | Polling, kuis, pertanyaan, voting, challenge, ajakan berkomentar. |
| BTS | Behind The Scenes | Konten yang memperlihatkan proses, aktivitas, atau sisi di balik layar. | Persiapan, proses kerja, tim, produksi, operasional, sneak peek. |
| REV | Reviews & Testimonials | Konten yang menampilkan penilaian, ulasan, rekomendasi, atau pengalaman pengguna/pelanggan. | Testimoni, rating, review, feedback, user experience. |
| BRD | Brand Awareness | Konten yang memperkenalkan atau memperkuat identitas, karakter, nilai, dan positioning brand. | Identitas brand, nilai, visi, misi, brand message, diferensiasi. |
| STO | Brand Storytelling | Konten yang menyampaikan pesan melalui alur cerita, pengalaman, atau narasi yang bermakna. | Kisah brand, cerita pelanggan, perjalanan produk, cerita komunitas. |
| EVT | Events & Activities | Konten yang berhubungan dengan acara, aktivasi, kegiatan, atau pengalaman yang diselenggarakan maupun diikuti. | Event announcement, event coverage, agenda, activation, recap acara. |
| COM | Community & Social | Konten yang menyoroti komunitas, hubungan sosial, partisipasi, atau kontribusi bersama. | Komunitas, kolaborasi komunitas, aktivitas sosial, partisipasi publik. |
| REC | Tips & Recommendations | Konten yang memberikan saran praktis, pilihan, atau rekomendasi yang dapat diterapkan audiens. | Tips, checklist, curated recommendations, panduan singkat, ide praktis. |

### 2.2 Extended Categories

| ID | Category | Description | Typical Content |
|---|---|---|---|
| LIF | Lifestyle Content | Konten yang menghubungkan brand atau topik dengan gaya hidup, minat, dan aktivitas sehari-hari audiens. | Lifestyle inspiration, daily routines, fashion, food, leisure, trends. |
| EXP | Customer Experience | Konten yang menonjolkan pengalaman langsung audiens ketika berinteraksi dengan tempat, produk, layanan, atau brand. | Customer journey, in-store experience, service experience, visit highlights. |
| SEA | Seasonal & Cultural Content | Konten yang relevan dengan musim, hari peringatan, perayaan, tradisi, atau momen budaya. | Hari besar, seasonal moments, cultural celebrations, festive content. |
| COL | Collaboration Content | Konten yang berfokus pada kerja sama antara brand dengan partner, kreator, komunitas, atau organisasi lain. | Partnership, co-created content, creator collaboration, joint campaign. |
| UGC | User-Generated Content | Konten yang berasal dari atau menampilkan materi yang dibuat oleh pengguna/audiens, dengan penggunaan yang sesuai izin. | Customer photos, audience posts, community submissions, repost berizin. |
| CSR | Sustainability & Social Impact | Konten yang mengomunikasikan dampak sosial, kepedulian lingkungan, keberlanjutan, atau kontribusi positif. | Sustainability initiatives, charity, volunteering, social responsibility. |

---

## 3. Category Selection Rules

### 3.1 Select the Primary Category

Gunakan satu Primary Category dengan aturan berikut:

1. Identifikasi pesan atau nilai utama yang akan diterima audiens.
2. Tentukan tujuan dominan konten, bukan sekadar elemen pendukung.
3. Cocokkan dengan definisi kategori yang paling spesifik.
4. Jika dua kategori tampak sesuai, pilih kategori yang paling menjelaskan alasan konten tersebut dibuat.
5. Jangan membuat kategori baru jika kategori yang tersedia sudah cukup mewakili konten.

### 3.2 Select Secondary Categories

Secondary Category hanya digunakan jika ada aspek lain yang benar-benar penting dalam konten.

- Maksimal dua Secondary Categories.
- Boleh dikosongkan.
- Jangan menambahkan kategori hanya untuk memperbanyak label.
- Primary Category dan Secondary Category tidak boleh sama.

### 3.3 Category Decision Examples

| Content Idea | Primary Category | Possible Secondary |
|---|---|---|
| Panduan memilih produk yang tepat | EDU | REC |
| Pengumuman perubahan jam operasional | INF | — |
| Penawaran diskon akhir pekan | PRO | PRD |
| Pengenalan fitur produk baru | PRD | EDU |
| Video suasana persiapan sebuah acara | BTS | EVT |
| Recap acara komunitas | EVT | COM |
| Cerita pengalaman pelanggan | REV | STO |
| Polling untuk memilih aktivitas berikutnya | ENG | COM |
| Konten perayaan hari nasional | SEA | BRD |
| Kolaborasi dengan kreator | COL | BRD |
| Foto yang dikirim dan dibuat oleh pelanggan | UGC | EXP |
| Program pengurangan limbah | CSR | BRD |

---

## 4. Distinguish Categories from Other Content Attributes

Kategori tidak boleh dicampur dengan atribut konten berikut:

| Attribute | Answers the Question | Examples |
|---|---|---|
| **Category** | Konten ini tentang apa atau memiliki tujuan utama apa? | Educational, Promotional, Event |
| **Content Format** | Konten dipublikasikan dalam bentuk apa? | Single Image, Carousel, Reel, Story |
| **Content Pillar** | Area topik strategis apa yang dibahas secara berulang? | Product, People, Community, Experience |
| **Content Objective** | Hasil apa yang ingin dicapai? | Awareness, Engagement, Traffic, Conversion |
| **Creative Direction** | Ide kreatif dan pendekatan komunikasi apa yang digunakan? | Emotional storytelling, product-led, community-led |
| **Visual Direction** | Bagaimana konsep visual diarahkan? | Minimalist, editorial, documentary, lifestyle |
| **Visual Style** | Seperti apa karakter tampilan visualnya? | Clean, cinematic, bold typography, natural photography |
| **Campaign** | Inisiatif atau program apa yang menaungi konten? | Launch campaign, seasonal campaign, event campaign |

Satu kategori dapat menggunakan berbagai format dan visual style. Jangan membuat kategori baru hanya karena format atau gaya visualnya berbeda.

---

## 5. Relevance and Context Rules

Sebelum menetapkan kategori, AI Agent harus mempertimbangkan:

1. **Audience Relevance:** apakah topik sesuai dengan minat dan kebutuhan target audiens?
2. **Brand Relevance:** apakah konten sesuai dengan identitas, positioning, dan komunikasi brand?
3. **Timeliness:** apakah informasi atau momen masih relevan pada saat konten akan dipublikasikan?
4. **Local Relevance:** apakah konteks lokal, khususnya Malaysia jika relevan, telah dipahami dengan benar?
5. **Source Reliability:** apakah klaim, fakta, tanggal, dan informasi acara memiliki sumber yang dapat dipercaya?
6. **Content Value:** apakah konten memberikan informasi, pengalaman, hiburan, inspirasi, atau manfaat yang jelas?

### 5.1 Event and Seasonal Content

Untuk konten berbasis event atau momen tertentu:

- Pastikan nama, tanggal, lokasi, dan status event berdasarkan sumber tepercaya.
- Bedakan event yang sudah dikonfirmasi, sedang berlangsung, dan masih berupa rencana.
- Prioritaskan event yang relevan dengan audiens dan brand, bukan sekadar event yang sedang populer.
- Pertimbangkan event global dan lokal Malaysia hanya jika relevan dengan konteks konten.
- Jangan mengarang event, tanggal, kemitraan, partisipasi brand, atau detail acara.
- Jika informasi belum dapat diverifikasi, tandai sebagai perlu verifikasi dan jangan menyajikannya sebagai fakta.

---

## 6. AI Agent Classification Instructions

Saat mengklasifikasikan ide atau draft konten:

1. Baca keseluruhan konteks konten, termasuk tujuan, pesan utama, audiens, dan konteks publikasi.
2. Pilih satu kategori utama dari daftar resmi pada dokumen ini.
3. Tambahkan Secondary Category hanya jika diperlukan.
4. Berikan alasan singkat yang menghubungkan kategori dengan pesan utama.
5. Jangan menyimpulkan bahwa konten bersifat promosi hanya karena menampilkan produk atau brand.
6. Jangan menyimpulkan bahwa konten adalah engagement hanya karena memiliki pertanyaan di caption.
7. Jangan menyimpulkan bahwa konten adalah UGC jika materi sebenarnya dibuat oleh brand atau agensi.
8. Jangan mengubah Content Format, Creative Direction, Visual Direction, atau Visual Style menjadi Category.
9. Jika konteks belum cukup, pilih kategori paling mungkin dengan confidence yang sesuai dan jelaskan asumsi yang digunakan.
10. Gunakan Category ID dan nama kategori persis seperti yang ditetapkan di dokumen ini.

### 6.1 Classification Output

Gunakan struktur berikut ketika agent diminta melakukan klasifikasi:

| Field | Requirement |
|---|---|
| `primary_category_id` | Wajib; satu ID kategori resmi. |
| `primary_category` | Wajib; nama kategori resmi. |
| `secondary_categories` | Opsional; array berisi maksimal dua kategori resmi. |
| `reason` | Wajib; alasan singkat pemilihan kategori. |
| `confidence` | Wajib; nilai antara 0 dan 1. |
| `verification_notes` | Opsional; informasi yang masih perlu diverifikasi. |

Contoh output:

```json
{
  "primary_category_id": "EVT",
  "primary_category": "Events & Activities",
  "secondary_categories": ["COM"],
  "reason": "Konten berfokus pada dokumentasi kegiatan komunitas.",
  "confidence": 0.96,
  "verification_notes": []
}
```

---

## 7. Governance

- Daftar kategori dalam dokumen ini adalah daftar resmi yang digunakan oleh AI Agent.
- Gunakan ID kategori yang stabil; jangan mengubah ID hanya karena deskripsi diperbarui.
- Penambahan atau penghapusan kategori harus dilakukan secara sengaja dan disertai alasan.
- Hindari kategori yang tumpang tindih atau terlalu spesifik untuk satu kampanye.
- Perbarui contoh jika diperlukan agar klasifikasi tetap konsisten.
- Jika sebuah konten tidak cocok secara jelas dengan kategori yang tersedia, pilih kategori terdekat dan catat kebutuhan evaluasi taksonomi; jangan membuat ID baru secara otomatis.

**End of document.**
