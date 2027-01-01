# Yönetim paneli: mimari

Bu belge tasarımdır. Panel yoktur; şu sürümde yalnızca içerik koddan ayrıldı.

## Şimdi hazır olan

İçerik `data/*.json` dosyalarında durur. Bugün yönetim, bu dosyaları GitHub'da düzenleyip kaydetmek demektir: GitHub'ın kendi düzenleyicisi sürüm geçmişi, geri alma ve iki kişilik inceleme sağlar. Küçük bir ekip için ayrı bir panel gerekmeyebilir.

Dosya biçimleri:

- `sahneler.json`: `{ "sahneler": { "<kimlik>": { t, yer, ttl, art, au, x, c: [seçenekler], song?, ex?, dom? } } }`
- `sonlar.json`: `{ eksenler, izler: [[bayrak, cümle]], sonlar: { y|h|d|k: { t, ttl, v, song, sub, ex } } }`
- `sarkilar.json`: `{ sarkilar: { "<kimlik>": { id (Spotify), t, al, y } } }`
- `kutuphane.json`: `{ kategoriler: [...], kayitlar: [{ baslik, kim, tur, yil, not, kategoriler, kaynaklar: [{ad,url}], dinle? }] }`
- `arsiv.json`: `{ giris, bolumler: [{ id, baslik, paragraflar: [{ x, k: [kaynak anahtarı] }], liste? }], kaynaklar: { anahtar: {ad,url} } }`

## İleride bir panel gerekirse

- **Salt içerik paneli (sunucusuz):** GitHub Pages'te duran, GitHub hesabıyla giriş yapılan küçük bir sayfa, JSON'u düzenleyip GitHub API'siyle yeni sürüm olarak kaydeder. Gizli anahtar ön yüzde durmaz; giriş GitHub'ın kendi OAuth akışıyla ve yalnızca depo yazma izni olanlara açıktır. Kayıttan önce şema doğrulaması yapılır (sahne kimlikleri, seçeneklerin gittiği sahneler, şarkı kimlikleri, her arşiv paragrafının kaynağı).
- **Moderasyon paneli (kolektif hafıza kurulursa):** arka uçta durur (örnek: Supabase). Yönetici girişi sunucu tarafında doğrulanır; onay kuyruğu, kaldırma istekleri, kötüye kullanım sınırları buradadır.

## Yapılmaması gerekenler

- Pages'te JavaScript ile sahte şifre koruması. Ön yüzdeki her şey herkes tarafından okunabilir; böyle bir koruma güvenlik sağlamaz.
- Ön yüze gizli API anahtarı koymak.
- Kaynağı olmayan bir arşiv paragrafını kaydetmeye izin vermek. Panel, `k` listesi boş bir paragrafı reddetmelidir.
