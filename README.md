# CesiumJS Local Loader (LAS → 3D Tiles Viewer)

Bu layihə **CesiumJS əsaslı lokal 3D vizualizasiya tətbiqidir**.

Tətbiq:
- 3D Tiles (folder) yükləyə bilir
- LAS fayllarını birbaşa yox, əvvəlcə **xarici konvertasiya** ilə 3D Tiles formatına çevirib sonra açır
- GeoTIFF (DEM) yükləyib terrain mesh kimi göstərir
- Point Cloud üçün point size və attenuation idarəsi verir
- DEM üçün colormap tətbiq edir

⚠️ **Vacib:**  
Bu layihəni istifadə etməzdən əvvəl **layihəni ayağa qaldırmaq (local server işə salmaq)** lazımdır. Sadəcə `index.html` faylını iki dəfə klikləyib açmaq düzgün işləməyə bilər.

---

## 📦 Layihə strukturu

```

.
├── index.html
├── package.json
├── package-lock.json

````

- `index.html` – əsas tətbiq (Cesium viewer + UI)
- `package.json` – Cesium dependency konfiqurasiyası
- `package-lock.json` – npm lock faylı

---

## 🛠 Tələblər

- Node.js (tövsiyə: v20+)
- npm

---

## 🚀 Layihəni ayağa qaldırmaq (MÜTLƏQ)

### 1️⃣ Dependency-ləri quraşdır

Repo-nu klonladıqdan sonra:

```bash
npm install
````

Bu, `package.json` içində göstərilən Cesium dependency-ni quraşdıracaq.

---

### 2️⃣ Local server işə sal

⚠️ Cesium və 3D Tiles **local file system**-dən birbaşa düzgün işləməz.
Ona görə HTTP server lazımdır.

Variant 1 (sadə):

```bash
npx serve .
```

Variant 2 (əgər http-server quraşdırılıbsa):

```bash
npx http-server .
```

Variant 3 (VS Code Live Server extension)

---

### 3️⃣ Brauzerdə aç

Server başladıqdan sonra:

```
http://localhost:3000
```

və ya göstərilən portu aç.

---

## 🔄 LAS → 3D Tiles İş Axını

Bu frontend birbaşa LAS oxumur.

Əvvəl:

1. LAS faylını Python ilə 3D Tiles-ə çevir
2. Yaranan `tileset.json` və `tiles/` qovluğunu seç
3. "Add 3D Tiles (Folder)" düyməsi ilə yüklə

Bu layihə sadəcə viewer rolunu oynayır.

---

## 🌍 Dəstəklənən Formatlar

### ✅ 3D Tiles

* `tileset.json`
* `.pnts`

### ✅ GeoTIFF

* DEM kimi mesh-ə çevrilir
* EPSG:4326, EPSG:3857 və UTM dəstəyi
* Colormap tətbiq etmək mümkündür

### ⚠️ LAS

Birbaşa deyil. Xarici konvertasiya tələb olunur.

---

## 🧠 Niyə Local Server Lazımdır?

* Browser CORS səbəbilə `file://` protokolunda JSON və binary faylları düzgün yükləmir
* 3D Tiles dinamik olaraq `.pnts` və alt JSON-ları çağırır
* Ona görə HTTP server mütləqdir

---

## 📝 Qeyd

Əgər 3D Tiles açılmırsa:

* `tileset.json` strukturunu yoxla
* Relative path-lərin düzgün olduğuna əmin ol
* Server istifadə etdiyindən əmin ol

