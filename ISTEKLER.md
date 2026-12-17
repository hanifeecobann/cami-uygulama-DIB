# Cami Bakım ve Arıza Talep Takibi — İstekler

## Amaç

İlçe müftülüğüne camilerden telefonla gelen bakım ve arıza talepleri (elektrik, su ve tesisat, ısıtma, ses sistemi, çatı ve yapı vb.) şu an kâğıda not ediliyor ve hangisinin yapıldığı takip edilemiyor. Bu uygulama, talepleri tek bir sayfada kaydetmeyi, acil olanları öne almayı ve hangi işin beklediğini, hangisinin tamamlandığını görmeyi sağlar.

## Kullanıcı hikâyeleri ve kabul ölçütleri

### Hikâye 1: Talep kaydı

**Müftülük personeli olarak**, telefonla gelen talebi cami adı, arıza türü, öncelik ve kısa açıklamayla kaydetmek istiyorum; **böylece** talepler kâğıtta kaybolmaz ve hepsi tek yerde toplanır.

- Cami adını elle yazıp arıza türünü (Elektrik, Su ve tesisat, Isıtma, Ses sistemi, Çatı ve yapı, Diğer) ve önceliği (Acil, Normal, Düşük) seçtikten sonra "Kaydet"e basınca talep listede görünmeli. Durumu "Bekliyor" olmalı, tarih ve saat otomatik yazılmalı.
- Cami adı, arıza türü ya da öncelik boşken "Kaydet"e basınca kayıt yapılmamalı. Eksik alanı belirten bir uyarı görünmeli.
- Formu ilk açınca öncelik alanında "Normal" seçili gelmeli.
- Açıklama alanına 300 karakterden fazlası yazılamamalı. Alanın altında "120 / 300" gibi bir sayaç görünmeli.
- Kayıttan sonra form boşalmalı ve imleç cami adı alanına dönmeli.
- Formda talebi giren kişinin ya da arayan kişinin adı ve telefonu için alan olmamalı. Açıklama alanının altında "Kişisel bilgi (ad, telefon) yazmayınız." notu görünmeli.

### Hikâye 2: Öncelik sırasına göre liste

**Müftülük personeli olarak**, acil talepleri listenin en üstünde görmek istiyorum; **böylece** önce acil işlerle ilgilenirim.

- Önce bir "Normal", sonra bir "Acil" talep girince "Acil" olan listede en üstte görünmeli.
- Liste her zaman Acil → Normal → Düşük sırasında olmalı. Aynı öncelikteki talepler arasında en yeni kayıt üstte olmalı.
- Acil talepler, örneğin kırmızı bir etiketle, diğerlerinden ayırt edilebilmeli.

### Hikâye 3: Durum güncelleme ve süzme

**Müftülük personeli olarak**, yapılan işi "Tamamlandı" diye işaretlemek ve listeyi duruma göre süzmek istiyorum; **böylece** hangi işin yapıldığını, hangisinin beklediğini hemen görürüm.

- "Bekliyor" durumundaki talepte "Tamamlandı olarak işaretle"ye basınca durum "Tamamlandı" olmalı ve tamamlanma tarihi görünmeli.
- Yanlışlıkla işaretlenen talepte "Geri Al"a basınca durum yeniden "Bekliyor" olmalı.
- Durum filtresinde "Bekliyor" seçilince yalnızca bekleyen talepler, "Tamamlandı" seçilince yalnızca tamamlananlar, "Tümü" seçilince hepsi listelenmeli.
- Süzülmüş listede de öncelik sırası (Acil en üstte) korunmalı.
- Filtreye uyan talep yoksa "Bu durumda talep bulunmuyor." yazmalı.

### Hikâye 4: Özet ve çıktı

**İlçe müftüsü olarak**, kaç talebin beklediğini ve kaçının tamamlandığını tek bakışta görüp listeyi yazdırmak istiyorum; **böylece** veri saklanmasa da iş takibi kâğıt üzerinde arşivlenebilir.

- Sayfanın üstünde "Bekliyor: X (Acil: Y) / Tamamlandı: Z" özeti görünmeli. Bir talep kaydedilince ya da durumu değişince sayılar anında güncellenmeli.
- "Yazdır"a basınca form ve düğmeler gizlenmeli. Yalnızca özet ve o anki (süzülmüş) liste yazdırılmalı.
- Listede talep varken sayfa yenilenmek ya da kapatılmak istenince "Sayfadan ayrılırsanız tüm talepler silinecek." uyarısı çıkmalı.

## Kısıtlar

- Tek sayfalık bir web uygulaması olacak (Vite + React).
- Kişisel veri alınmayacak: talebi giren ya da arayan kişinin adı, soyadı ve telefonu tutulmayacak.
- Veri hiçbir yere kaydedilmeyecek (sunucu ya da tarayıcı depolaması yok). Sayfa yenilenince silinecek. Kalıcı arşiv ihtiyacı yazdırarak karşılanacak.
- Ekrandaki tüm metinler Türkçe olacak.
- Cami adı serbest metin olarak elle girilecek; hazır cami listesi olmayacak.
- Arıza türleri: Elektrik, Su ve tesisat, Isıtma, Ses sistemi, Çatı ve yapı, Diğer.
- Öncelikler: Acil, Normal, Düşük.
- Durumlar yalnızca "Bekliyor" ve "Tamamlandı".
- Açıklama en fazla 300 karakter.
- Süzme yalnızca duruma göre yapılacak.

### Varsayımlar

- Uygulamayı müftülükteki personel tek bilgisayardan kullanacak; kullanıcı girişi olmayacak.
- Öncelik ve arıza türü kayıttan sonra değiştirilemeyecek.
- Tamamlanan talepler de öncelik sırasına göre listelenecek.

## Plan

### Bileşenler

| # | Bileşen | Görevi | Tuttuğu veri |
|---|---|---|---|
| 1 | **Uygulama** | Tüm bileşenleri bir araya getirir, talep ekleme ve durum değiştirme işlemlerini yönetir, sayfadan ayrılırken silinme uyarısını verir. | **`talepler`** dizisi ve **`durumFiltresi`** ("Tümü" / "Bekliyor" / "Tamamlandı"). Uygulamanın tek veri kaynağı. |
| 2 | **OzetPaneli** | Bekleyen, bekleyenler içindeki acil ve tamamlanan talep sayılarını gösterir. | Yok. Sayıları `talepler`den hesaplar. |
| 3 | **TalepFormu** | Cami adı, arıza türü, öncelik ve açıklamayı alır, zorunlu alanları denetler ve yeni talebi Uygulama'ya iletir. | Yalnızca formun anlık alan değerleri ve hata mesajı. |
| 4 | **KarakterSayaci** | Açıklama alanının altında "120 / 300" biçiminde kalan sınırı gösterir. | Yok. |
| 5 | **DurumFiltresi** | Listeyi Tümü / Bekliyor / Tamamlandı seçenekleriyle süzmeyi sağlar. | Yok. Seçimi Uygulama'ya bildirir. |
| 6 | **TalepListesi** | Talepleri duruma göre süzer, Acil → Normal → Düşük ve aynı öncelikte en yeni üstte olacak şekilde dizer, sonuç yoksa boş liste mesajını gösterir. | Yok. Listeyi `talepler` ve `durumFiltresi`nden türetir. |
| 7 | **TalepKarti** | Tek bir talebi öncelik etiketi ve tarihleriyle gösterir, "Tamamlandı olarak işaretle" / "Geri Al" düğmesini sunar. | Yok. |
| 8 | **YazdirDugmesi** | Form ve düğmeler gizlenmiş hâlde özeti ve o anki listeyi yazdırır. | Yok. Gizleme işini yazdırmaya özel stil kuralları yapar. |

### Veri akışı

- Kalıcı tek veri `Uygulama`da tutulur. Diğer bileşenler veriyi props ile alır, değişiklikleri `talepEkle`, `durumDegistir`, `filtreDegistir` işlevleriyle yukarı bildirir.
- Sıralama ve özet sayıları saklanmaz, her seferinde hesaplanır.
- Bir talebin alanları: `id`, `camiAdi`, `arizaTuru`, `oncelik`, `aciklama`, `durum`, `kayitTarihi`, `tamamlanmaTarihi`.
- Veri yalnızca bellekte durur; sayfa yenilenince silinir.

### Notlar

- Bileşen ve dosya adlarında Türkçe karakter kullanılmaz (OzetPaneli, TalepKarti); ekrandaki metinler tam Türkçedir.
- Arıza türleri, öncelikler ve öncelik sırası (Acil = 1, Normal = 2, Düşük = 3) ayrı bir sabitler dosyasında tutulur.
