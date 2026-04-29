# 🐾 Grooming House — Pet Fashion | Sayt Sənədləşməsi

**Sayt:** grooming.az  
**Salon:** Grooming House — Heyvanlara Baxım Mərkəzi  
**Ünvan:** Sumqayıt şəhəri, İcra Hakimiyyəti 79f (Azercell müştəri xidmətləri ilə üzbəüz)  
**Telefon:** +994 55 944 40 11  
**Email:** abaszade1997@mail.ru  
**İş saatları:** Hər gün 10:00 — 20:00

---

## 📁 Fayl strukturu

```
/
├── index.html          → Saytın əsas HTML faylı
├── style.css           → Bütün dizayn və animasiyalar
├── script.js           → Dil sistemi, slayder, form, videolar
├── grooming-logo.png   → Salon logosu (favicon üçün də istifadə edilir)
├── hero-video.mp4      → Hero bölməsinin arxa fon videosu
├── cat-cleaning.mp4    → Pişik banyosu videosu
├── cat-cleaning-1.mp4  → Pişik qulluğu videosu
├── cat-cleaning-2.mp4  → Tük qurutma videosu
├── dog-cleaning.mp4    → It banyosu videosu
├── dog-cleaning-1.mp4  → It qırxılması videosu
├── dog-cleaning-2.mp4  → Grooming prosesi videosu
├── samedog-before.jpg  → Before/After slider 1 (əvvəl)
├── samedog-after.jpg   → Before/After slider 1 (sonra)
├── dog-1.jpg           → Before/After slider 2 (sonra)
├── dog-5.jpg           → Before/After slider 2 (əvvəl)
├── cat-style.jpg       → Before/After slider 3 (sonra)
├── cat-1.jpg           → Before/After slider 3 (əvvəl)
├── dog-2.jpg           → Qalereya şəkli
├── dog-3.jpg           → Qalereya şəkli
├── dog-4.jpg           → Qalereya şəkli
├── dog-6.jpg           → Qalereya şəkli
├── cat-style-1.jpg     → Qalereya şəkli
├── cat-style-2.jpg     → Qalereya şəkli
├── anbians-1.jpg       → Qalereya şəkli
├── anbians-2.jpg       → Qalereya şəkli
├── anbians-3.jpg       → Qalereya şəkli
├── anbians-4.jpg       → Qalereya şəkli
├── anbians-5.jpg       → Qalereya şəkli
├── anbians-6.jpg       → Qalereya şəkli
├── anbians-7.jpg       → Qalereya şəkli
├── anbians-8.jpg       → Qalereya şəkli
└── anbians-9.jpg       → Qalereya şəkli
```

> ⚠️ **Vacib:** Bütün fayllar eyni qovluqda olmalıdır. Əks halda şəkil və videolar yüklənməyəcək.

---

## 🌐 Bölmələr

| Bölmə | ID | Təsvir |
|---|---|---|
| Navbar | — | Logo, menyu, dil düymələri, "Rezerv et" |
| Hero | `#home` | Arxa fon video, animasiyalı başlıq, statistika |
| Xidmətlər | `#services` | 6 xidmət kartı, qiymətlər |
| Əvvəl & Sonra | `#results` | 3 interaktiv slider |
| Xidmət Prosesi | `#process` | 6 video (hover/touch ilə oynanır) |
| Komanda | `#team` | 3 baxıcı, şəkil, ad, bio |
| Tüklü Dostlarımız | `#gallery` | 12 şəkilli masonry qalereya |
| Rezervasiya | `#booking` | Form → WhatsApp-a yönləndirir |
| FAQ | `#faq` | 6 sual-cavab |
| Əlaqə | `#contact` | Ünvan, email, saat, xəritə, sosial şəbəkələr |
| Footer | — | Logo, linklər, əlaqə |

---

## 🌍 Dil sistemi

Sayt **3 dili** dəstəkləyir: **AZ / RU / EN**

Dil dəyişmək üçün navbarda AZ / RU / EN düymələrindən birini basın.

### Yeni mətn əlavə etmək
`script.js` faylında `translations` obyektini tap. Hər dil üçün ayrı blok var:

```js
const translations = {
  az: { ... },
  ru: { ... },
  en: { ... }
}
```

HTML-də dəyişdirilməsi lazım olan elementə `data-i="açar_adı"` atributu əlavə et, sonra `translations` obyektinə həmin açar adını 3 dildə yaz.

---

## 💰 Qiymətləri dəyişmək

`index.html` faylında bu 6 sətri tap və rəqəmləri yenilə:

```html
<span data-i="s1_price">25 AZN</span>   ← Qırxılma
<span data-i="s2_price">20 AZN</span>   ← Duş qəbulu
<span data-i="s3_price">10 AZN</span>   ← Dırnaq tutumu
<span data-i="s4_price">10 AZN</span>   ← Qulaq gigiyenası
<span data-i="s5_price">15 AZN</span>   ← Dərmanlanma
<span data-i="s6_price">30 AZN</span>   ← Boyanma
```

> ⚠️ `script.js`-də `s1_price`, `s2_price` və s. açarları **yoxdur** — qiymətlər dil sistemindən çıxarılıb ki, dil dəyişəndə itməsin.

---

## 📸 Şəkilləri dəyişmək

### Before/After slayderləri
`index.html`-də 3 slider var. Hər birində `src="..."` hissəsini öz şəkillərinlə əvəz et:

```html
<!-- Slider 1 -->
<img class="ba-after" src="SONRA_SEKIL.jpg">
<img class="ba-before" src="EVVEL_SEKIL.jpg">

<!-- Slider 2 -->
<img class="ba-after" src="SONRA_SEKIL.jpg">
<img class="ba-before" src="EVVEL_SEKIL.jpg">

<!-- Slider 3 -->
<img class="ba-after" src="SONRA_SEKIL.jpg">
<img class="ba-before" src="EVVEL_SEKIL.jpg">
```

### Qalereya
`index.html`-də `gallery-masonry` class-lı div-i tap. Hər `<img src="...">` sətrindəki fayl adını dəyiş.

### Komanda şəkilləri
`index.html`-də `team-photo` class-lı 3 `<img>` tagi var. `src="..."` hissəsini real şəkillərlə əvəz et.

---

## 📅 Rezervasiya formu

Form doldurulub göndərildikdə avtomatik olaraq **WhatsApp**-a yönləndirir. Məlumatlar bu nömrəyə gedir:

```
+994 55 944 40 11
```

Nömrəni dəyişmək üçün `script.js`-də `submitForm` funksiyasında bu sətri tap:

```js
const waUrl = `https://wa.me/994559444011?text=...`
```

`994559444011` hissəsini yeni nömrə ilə əvəz et (ölkə kodu ilə, + işarəsiz).

---

## 👥 Komanda məlumatlarını dəyişmək

`script.js`-də hər 3 dil blokunda bu açarları tap:

```js
t1_name:"Ad Soyad",   t1_role:"Vəzifə",   t1_bio:"Bio mətn",
t2_name:"Ad Soyad",   t2_role:"Vəzifə",   t2_bio:"Bio mətn",
t3_name:"Ad Soyad",   t3_role:"Vəzifə",   t3_bio:"Bio mətn",
```

---

## 🎨 Rəng dəyişmək

`style.css` faylının ən yuxarısında CSS dəyişənləri var:

```css
:root {
  --green: #4a7c3f;        ← Əsas yaşıl rəng
  --green-light: #6aab5e;  ← Açıq yaşıl
  --green-pale: #f0f9ec;   ← Çox açıq yaşıl (arxa fon)
  --gold: #c9a84c;         ← Qızılı (hero bölməsi)
  --dark: #1a2e17;         ← Tünd yaşıl (footer, başlıqlar)
}
```

---

## 🗺️ Xəritəni dəyişmək

`index.html`-də `<iframe src="...">` tagını tap. `src` atributunu Google Maps-dan aldığın yeni embed linki ilə əvəz et.

Google Maps embed linki almaq üçün:
1. Google Maps-da yeri tap
2. "Paylaş" → "Xəritəni yerləştir" seç
3. `src="..."` içindəki linki kopyala

---

## 🚀 Hostinqə yükləmək

Bütün faylları (HTML, CSS, JS, şəkillər, videolar) hostinq serverinə yüklə. `index.html` əsas fayl kimi qalmalıdır.

**Tövsiyə olunan hostinq xidmətləri:**
- Netlify (pulsuz, sürükle-burax ilə yükləmə)
- Vercel (pulsuz)
- cPanel hostinq (ödənişli, .az domenləri üçün uyğun)

---

## ✏️ Tez dəyişikliklər cədvəli

| Nəyi dəyişmək istəyirsən | Harada |
|---|---|
| Qiymətlər | `index.html` → `s1_price`...`s6_price` |
| Telefon nömrəsi | `index.html` + `script.js` (whatsapp linki) |
| Ünvan | `index.html` + `script.js` (translations) |
| İş saatları | `script.js` → `book_hours`, `con_hours` |
| Komanda adları | `script.js` → `t1_name`, `t2_name`, `t3_name` |
| Komanda şəkilləri | `index.html` → `team-photo` img tagları |
| Before/After şəkilləri | `index.html` → `ba-before`, `ba-after` img tagları |
| Qalereya şəkilləri | `index.html` → `gallery-masonry` div |
| Xəritə | `index.html` → iframe src |
| Rənglər | `style.css` → `:root` dəyişənləri |

---

*Grooming House — Pet Fashion © 2025 | Sumqayıt*
