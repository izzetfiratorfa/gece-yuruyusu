# Gece Yürüyüşü: mimari

Tek sayfalık, sunucusuz bir tarayıcı oyunu. GitHub Pages'te durağan dosya olarak yayımlanır; derleme adımı, paket yöneticisi, hesap ya da veritabanı yoktur.

## Dosyalar

| Dosya | Görev |
|---|---|
| `index.html` | Bütün kod ve görünüm: sahne motoru, çizimler, Web Audio ortam sesi, rapor kartı, Gece Defteri, odalar |
| `data/sahneler.json` | 31 sahne: saat, yer, başlık, metin, seçenekler, koşullu eklemeler |
| `data/sonlar.json` | 4 eksen, 4 son, "gecenin izleri" cümleleri |
| `data/sarkilar.json` | 13 Peyk şarkısı: Spotify kimliği, albüm, yıl |
| `data/kutuphane.json` | Gece Kütüphanesi: 14 kayıt, her birinin kaynağı |
| `data/arsiv.json` | "İrfan Alış — Bir Sesin İzinde": bölümler, paragraf başına kaynak anahtarları, kaynak listesi |
| `sw.js` | Çevrimdışı önbellek. Sayfa ve veri dosyaları için önce ağ, ağ yoksa önbellek |
| `manifest.webmanifest`, `icon.svg`, `og.png` | Ana ekrana ekleme ve paylaşım önizlemesi |

İçerik kodda değil `data/` klasöründe durur. Bir sahnenin metnini, bir kütüphane kaydını ya da bir kaynağı değiştirmek için yalnızca ilgili JSON dosyası düzenlenir. Sayfa açılırken sahne, son ve şarkı dosyaları birlikte yüklenir; kütüphane ve arşiv yalnızca o oda açılınca yüklenir.

## Tarayıcıda saklananlar (localStorage)

| Anahtar | İçerik |
|---|---|
| `geceYuruyusu.v1` | Süren ya da son biten oyun (sürüm 3 biçimi; eski biçimler `migrate()` ile açılır) |
| `geceYuruyusu.sonlar` | Bulunan sonların listesi |
| `geceYuruyusu.ses` | Ses tercihi |
| `geceYuruyusu.gren` | Hareketli gren tercihi |
| `geceYuruyusu.defter` | Gece Defteri: en fazla 200 gece kaydı |

## Gece kaydı

Her bitmiş gece tek bir küçük kayıtla anlatılır. Rapor kartı (PNG), kopyalanan metin, Gece Defteri ve paylaşım bağlantısı hep bu kayıttan üretilir. PNG saklanmaz; defterden açılan bir gecenin kartı kayıttan yeniden çizilir.

```json
{
  "v": 1,
  "id": "1767312000000-y",
  "tarih": "2027-01-02",
  "bas": "02:14",
  "bit": "05:47",
  "rota": ["Oda", "Arka sokak", "Gece büfesi", "Şafak"],
  "son": "y",
  "cep": ["bir kutu kibrit"],
  "kullanilan": ["sahipsiz anahtar"],
  "izler": ["simit", "anahtar"],
  "soz": "",
  "sarki": "deniz",
  "eksen": {"y": 6, "h": 2, "d": 1, "k": 0},
  "not": "",
  "sonCumle": ""
}
```

`not` ve `sonCumle` oyuncunun kendi yazdığı tek serbest metinlerdir; yalnızca defterde durur, karta, bağlantıya ya da başka bir yere girmez. Eksik alanlı eski kayıtlar okunurken varsayılanlarla tamamlanır, tanınmayan sonu olan bozuk kayıtlar atlanır.

## Ekranlar

`cover`, `play`, `report`, `epilog` (Şafağı Bekle), `defter`, `kutuphane`, `arsiv`, `hakkinda`, `baskasi` (bağlantıyla gelen gece). Odalara başlıktaki Menü'den, kapaktaki bağlantılardan ya da adresle (`#defter`, `#kutuphane`, `#arsiv`, `#hakkinda`) girilir.

## Güvenlik ilkeleri

- Kullanıcıdan ya da bağlantıdan gelen hiçbir metin `innerHTML` ile basılmaz; hepsi `textContent`.
- Bağlantıyla gelen gece yalnızca bilinen yer, eşya, iz ve cümleleri kabul eder; biri tanınmazsa bağlantı reddedilir, bilinmeyen duvar yazısı düşürülür.
- Dış bağlantılar yalnızca `https://` ise ve `rel="noopener"` ile açılır.
- Spotify oynatıcısı yalnızca "Burada çal"a basılınca yüklenir.
