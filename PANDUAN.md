# 📖 PANDUAN INDEX.HTML — ZAIBA FASHION
> File: `index.html` | Last Updated: 31 Maret 2026

---

## 🖼️ GAMBAR & LOGO

| Komponen | Line | Kode Saat Ini | Cara Ganti |
|----------|------|---------------|------------|
| **Background halaman** | `135` | `src="public/logo-bg.png"` | Ganti path file atau URL gambar |
| **Fallback background** (jika error) | `137` | `onerror="this.src='https://placehold.co/...'` | Ganti URL placeholder |
| **Logo profil** | `162` | `src="public/logo-profil.png"` | Ganti dengan file logo baru |

---

## 🔗 SEMUA LINK (`<a href>`)

### Link Utama (Marketplace Cards)

| Komponen | Line | URL Saat Ini | Ikon |
|----------|------|-------------|------|
| **Tokopedia** (card besar) | `216` | `href="#"` ⚠️ BELUM DIISI | Logo: Line `225` |
| **Shopee** (card besar) | `230` | `href="#"` ⚠️ BELUM DIISI | Logo: Line `239` |
| **TikTok Shop** | `247` | `href="#"` ⚠️ BELUM DIISI | Ikon: Line `251` |
| **WhatsApp Admin CS** | `262` | `href="https://wa.me/6281234567890"` | Ikon: Line `266` |

### Link Grid Bawah (Social Media 2x2)

| Komponen | Line | URL Saat Ini |
|----------|------|-------------|
| **Instagram** | `293` | `href="https://www.instagram.com/eightpark_official..."` ⚠️ GANTI KE AKUN ZAIBA |
| **TikTok** | `299` | `href="https://www.tiktok.com/@eightparksoreang..."` ⚠️ GANTI KE AKUN ZAIBA |
| **Shopee** (grid) | `305` | `href="#"` ⚠️ BELUM DIISI |
| **Tokopedia** (grid) | `310` | `href="#"` ⚠️ BELUM DIISI |

---

## 🎨 SEMUA IKON

### Ikon FontAwesome (`fa-*`)

| Ikon | Line | Class | Lokasi |
|------|------|-------|--------|
| **Share button** | `148` | `fa-solid fa-arrow-up-from-bracket` | Tombol share kanan atas |
| **Centang OFFICIAL** | `173` | `fa-solid fa-check` | Badge di bawah logo profil |
| **TikTok Shop** | `251` | `fa-brands fa-tiktok` | Card TikTok Shop |
| **Arrow TikTok** | `259` | `fa-solid fa-arrow-right` | Panah kanan di card TikTok |
| **WhatsApp** | `266` | `fa-brands fa-whatsapp` | Card Admin CS |
| **Chat dots WA** | `274` | `fa-solid fa-comment-dots` | Ikon kanan di card WA |
| **Shirt** (Premium Material) | `281` | `fa-solid fa-shirt` | Highlight grid kiri |
| **Truck** (Fast Shipping) | `286` | `fa-solid fa-truck-fast` | Highlight grid kanan |
| **Instagram** | `295-296` | `fa-brands fa-instagram` | Grid sosmed |
| **TikTok** (grid) | `301-302` | `fa-brands fa-tiktok` | Grid sosmed |
| **Toast centang** | `331` | `fa-solid fa-check-circle` | Notifikasi link tersalin |

### Ikon Gambar (Logo Brand Marketplace)

| Logo | Line | URL Saat Ini |
|------|------|-------------|
| **Tokopedia** (card besar) | `225` | `https://icon.horse/icon/tokopedia.com` |
| **Shopee** (card besar) | `239` | `https://cdn.simpleicons.org/shopee/EE4D2D` |
| **Shopee** (grid bawah) | `307` | `https://cdn.simpleicons.org/shopee/EE4D2D` |
| **Tokopedia** (grid bawah) | `312` | `https://icon.horse/icon/tokopedia.com` |

---

## ✏️ TEKS BRANDING

| Komponen | Line | Isi Saat Ini |
|----------|------|-------------|
| **Title halaman** (tab browser) | `10` | `Zaiba Fashion - Premium Streetwear & Modest Apparel` |
| **Nama brand** (H1) | `177` | `Zaiba Fashion` |
| **Tagline** | `180` | `STREETWEAR X MODEST` |
| **Deskripsi utama** | `184-186` | `Rebel with a cause. Eksplorasi estetika...` |
| **Status badge** | `196` | `Ready Stock & Pre-Order` |
| **Label Tokopedia** | `219` | `Tokopedia` |
| **Sub-label Tokopedia** | `221` | `Official Store Zaiba Fashion` |
| **Label Shopee** | `233` | `Shopee` |
| **Sub-label Shopee** | `235` | `Toko Resmi & Gratis Ongkir` |
| **Label TikTok Shop** | `256` | `TikTok Shop` |
| **Sub-label TikTok** | `257` | `Live Streaming & Promo Eksklusif` |
| **Label Admin CS** | `271` | `Hubungi Admin CS` |
| **Sub-label Admin** | `272` | `Tanya stok & pemesanan manual` |
| **Highlight kiri** | `282` | `Premium Material` |
| **Highlight kanan** | `287` | `Fast Shipping` |
| **Badge OFFICIAL** | `172` | `OFFICIAL` |
| **Copyright** | `321` | `© 2026 ZAIBA FASHION` |
| **Footer desc** | `322` | `Premium Streetwear & Modest Fashion.` |
| **Footer note** | `323` | `Official Link Page` |

---

## 🎨 WARNA BRAND (Tailwind Config)

| Variabel | Line | Hex | Kegunaan |
|----------|------|-----|----------|
| `brand.bg` | `26` | `#0f172a` | Warna latar utama (navy gelap) |
| `brand.card` | `27` | `#1e293b` | Warna card/panel |
| `brand.gold` | `28` | `#c5a059` | Aksen emas utama |
| `brand.goldLight` | `29` | `#eecda3` | Aksen emas terang |
| `brand.accent` | `30` | `#334155` | Aksen abu gelap |

---

## 🤖 KONFIGURASI AI CHAT

| Setting | Line | Nilai Saat Ini |
|---------|------|----------------|
| **API Key OpenRouter** | `526` | `sk-or-v1-c67f08...` |
| **System Prompt** | `529-554` | Zaiba AI assistant prompt |
| **Model AI** | `567` | `anthropic/claude-3-haiku` |
| **Max Tokens** | `568` | `250` |
| **Temperature** | `569` | `0.3` (rendah = anti ngarang) |
| **History Limit** | `566` | `slice(-12)` = 12 pesan terakhir |

---

## 📋 CDN & DEPENDENCIES

| Library | Line | URL |
|---------|------|-----|
| **Tailwind CSS** | `12` | `https://cdn.tailwindcss.com` |
| **Font Awesome 6.4** | `13` | `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css` |
| **Google Fonts** (Plus Jakarta Sans) | `14` | `https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans...` |

---

## ⚡ QUICK CHECKLIST — Yang Harus Diganti Sebelum Deploy

- [ ] **Line 216** → Isi link Tokopedia asli
- [ ] **Line 230** → Isi link Shopee asli
- [ ] **Line 247** → Isi link TikTok Shop asli
- [ ] **Line 262** → Ganti nomor WA `6281234567890` dengan nomor asli
- [ ] **Line 293** → Ganti link Instagram ke akun Zaiba Fashion
- [ ] **Line 299** → Ganti link TikTok ke akun Zaiba Fashion
- [ ] **Line 305** → Isi link Shopee (grid bawah)
- [ ] **Line 310** → Isi link Tokopedia (grid bawah)
- [ ] **Line 162** → Pastikan file `public/logo-profil.png` sudah diganti logo Zaiba
- [ ] **Line 135** → Pastikan file `public/logo-bg.png` sudah sesuai
