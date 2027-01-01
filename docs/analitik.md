# Analitik: değerlendirme

Bu belge değerlendirmedir. Sayfaya hiçbir analitik eklenmedi, hiçbir hizmete kaydolunmadı. Eklemek Fırat'ın onayını bekler.

## Ölçülmek istenen

Fırat'ın çizdiği sınır: başlangıç, tamamlanma, son dağılımı ve paylaşım sayısı ölçülebilir. Kişisel hikâyeler ve oyuncu kayıtları analitiğe gitmez.

## Seçenekler (2 Ocak 2027'de hizmetlerin kendi sayfalarından okundu)

### GoatCounter

- Açık kaynak, çerez kullanmıyor, kendi sunucunda da çalıştırılabiliyor.
- Barındırılan sürüm "makul kamu kullanımı" için ücretsiz.
- Olay sayıyor: `window.goatcounter.count({path: "son-y", title: "...", event: true})` ile. Olayın adı `path` alanıdır ve `/` ile başlayamaz (goatcounter.com/help/events).
- Hesap açmak gerekiyor.

### Cloudflare Web Analytics

- Ücretsiz, çerez ve parmak izi kullanmıyor.
- Özel olay (custom event) desteklemiyor: yalnızca sayfa görüntüleme ve performans. Bu yüzden "tamamlanma" ve "son dağılımı" ölçülemez.
- Cloudflare'in arkasında olmayan bir site için elle bir betik eklemek gerekiyor; reklam engelleyiciler engelleyebiliyor.
- Hesap açmak gerekiyor.

### Hiç analitik

- Bugünkü durum. Sıfır risk, sıfır bilgi.
- Kaba bir fikir için GitHub deposunun kendi trafik sayfası (Insights > Traffic) son 14 günün ziyaret sayısını gösterir; yalnızca depo sahibi görür.

## Öneri

Şimdilik analitik eklenmemeli. Ölçmek istenirse en uygun aday GoatCounter olur, çünkü olay sayabilir ve çerezsizdir.

Eklenecek olursa gönderilecekler yalnızca şunlar olmalı:

- `basla`: yeni bir gece başladı
- `son-y`, `son-h`, `son-d`, `son-k`: hangi sonla bitti
- `paylas-kart`, `paylas-baglanti`: paylaşım düğmesine basıldı

Gönderilmeyecekler: rota, seçimler, eşyalar, duvar yazısı, not, son cümle, defter içeriği, bağlantıdaki gece.

Analitik eklenirse "Hakkında ve gizlilik" sayfasındaki "istatistik toplamaz" cümlesi de aynı anda değiştirilmeli.
