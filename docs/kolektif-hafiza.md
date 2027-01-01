# Kolektif hafıza: Başkasının Gecesi ve Duvarda Kalanlar

Bu belge tasarımdır. Şu anda yalnızca 1. seçenek (bağlantıyla paylaşılan durağan gece) uygulandı. Sunucu, hesap, gönderi toplama ya da herkese açık duvar yoktur; bunlar Fırat'ın onayını bekler.

## Başkasının Gecesi

Bir oyuncunun gecesini başka birine göstermek.

### Seçenekler (şartnamedeki öncelik sırasıyla)

1. **Bağlantıyla durağan rapor. Uygulandı.** Gecenin rotası, sonu, izleri, cebindekiler ve varsa hazır duvar cümlesi adresin içine yazılır (`?gece=` + base64url JSON). Sunucu yoktur, hiçbir şey saklanmaz. Açan kişinin sayfası veriyi sıkı doğrular.
   - Artısı: ücretsiz, moderasyon gerektirmez, serbest metin taşımaz, silinecek bir şey yoktur.
   - Eksisi: gönderilen bağlantı geri alınamaz (önizlemede açıkça söyleniyor); kimse "rastgele bir yabancının gecesini" göremez.
2. **İndirilebilir metin/JSON dosyası.** Gece Defteri'nin dışa aktarımı bu işi zaten görüyor. Ayrı bir paylaşım dosyası gerekirse aynı kayıttan, not ve son cümle çıkarılarak üretilebilir.
3. **Ücretsiz bir arka uç** (örnek: Supabase ücretsiz katmanı). Rastgele bir yabancının gecesini göstermek için gerekir.
4. **Yönetilen bir hizmet** (form ya da yorum hizmetleri). Kontrol ve gizlilik açısından en zayıf seçenek; önerilmez.

### 3. seçenek seçilirse tasarım

- **Ne gönderilir:** yalnızca bağlantıdaki alanlar (rota, son, izler, cep, hazır cümle, tarih). Not, son cümle, ad, konum, cihaz bilgisi gönderilmez.
- **Anonimlik:** hesap yok. Sunucu IP adresini kayda yazmaz; kötüye kullanım sınırı için IP'nin tuzlu özeti kısa süre tutulur ve silinir.
- **Serbest metin yok:** gönderiler yalnızca bilinen seçeneklerden oluştuğu için hakaret, kişisel bilgi ya da reklam taşıyamaz. Bu, moderasyon yükünü neredeyse sıfıra indirir.
- **Önizleme:** gönderilmeden önce neyin gideceği gösterilir (şimdiki bağlantı önizlemesi gibi).
- **Geri alma:** gönderen cihazda rastgele bir silme anahtarı tutulur; bununla kendi gecesini kaldırabilir.
- **Spam:** IP özeti başına günde birkaç gönderi; aynı içerik tekrarında ret.
- **Güvenlik:** Supabase'te satır düzeyi güvenlik (RLS) ile yalnızca ekleme ve okuma; güncelleme ve silme yalnız sunucu işleviyle ve silme anahtarıyla. Ön yüzde yalnızca herkese açık anahtar durur, gizli anahtar asla.

**Öneri:** 1. seçenek şimdilik yeterli. Arka uç, oyunun gerçekten paylaşıldığı görülürse kurulmalı.

## Duvarda Kalanlar

Oyuncuların kısa cümlelerini herkesin göreceği ortak bir duvar. Bu, serbest metin toplamak demektir; en riskli parça budur.

### Tasarım

- **Cümle sınırı:** en fazla 80 karakter, tek satır, bağlantı, e-posta, telefon numarası ve @ etiketi reddedilir.
- **Ön moderasyon:** hiçbir cümle onaylanmadan görünmez. Onay kuyruğunu yalnızca yönetici görür (bkz. `yonetim-paneli.md`).
- **Otomatik ön eleme:** küfür ve nefret söylemi listesi, kişi adı gibi görünen özel isimler, tekrarlar. Elenen cümle silinmez, kuyrukta işaretli bekler.
- **Kişiler hakkında:** gerçek bir kişiyi hedef alan, ölüm nedeni ya da İrfan Alış'ın ağzından yazılmış gibi duran cümleler onaylanmaz. İrfan Alış adına konuşan bir ses bu oyunun ilkesine aykırıdır.
- **Kaldırma:** her cümlenin altında "kaldırılmasını iste" düğmesi; istek gelince cümle otomatik gizlenir, yönetici karar verir. Yazan kişi silme anahtarıyla kendisi kaldırabilir.
- **Anonimlik:** yazanın adı yok. IP özeti yalnızca kötüye kullanım sınırı için, kısa süre.
- **Saklama süresi:** onaylanmayan cümleler 30 gün sonra silinir.
- **Hukuk:** KVKK açısından kişisel veri toplanmaması hedeflenir; yine de aydınlatma metni ve iletişim adresi gerekir.

**Öneri:** Duvar, yönetim paneli ve moderasyon için zaman ayrılana kadar kurulmamalı. Bu sürümde arşivdeki "Anılar" bölümü yalnızca bunun hazırlandığını söylüyor ve hiçbir şey toplamıyor.
