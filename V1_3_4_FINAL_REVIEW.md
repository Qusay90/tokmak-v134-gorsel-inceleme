# Tokmak İnşaat V1.3.4 teslim raporu

**1 Aralık 2026 · Sentetik ürün incelemesi**

[İnceleme merkezi](https://tokmak-v133-review.onrender.com/inceleme) · [Ekran görüntüleri ve karşılaştırma](https://github.com/Qusay90/tokmak-v134-gorsel-inceleme)

## Tamamlanan değişiklikler

- Müşteri menüsü masaüstü, tablet ve mobilde kaydırma boyunca üstte sabit. Açılıştaki şeffaf kapsülün üst boşluğu ve genişliği korundu. Kaydırınca yüzey daha opak görünür. Mobil menü dışarı tıklayınca, bağlantı seçilince veya Escape ile kapanır. Proje içi bölüm bağlantılarında menü yüksekliği hesaba katılır.
- Onaylı transparan logo dosyaları, başlık, slogan, hero kompozisyonu, renkler ve footer korundu.
- Üç sentetik projeye ayrı kapak verildi. Özel ev, açık arsa, iç mekân ve malzeme için ayrı görseller kullanıldı. Sentetik şantiye görseli ve ilerleme kaydı açıkça temsili olarak işaretlendi. Daire alanları ve doğrulama bağlamı sentetik olarak etiketlendi. Kapalı başvuru ekranlarında kişisel alanlar gösterilmez ve takip anahtarı girilemez.
- Sentetik bina GLB’sinde doğal taş ve ahşap yüzeyler, cam ve korkuluk, çatı, giriş, yaya yolu ve peyzaj ayrıntıları yer alıyor. Sahne bütün bina görünümüyle açılır. Model üzerinde daire ve kat seçimi, satış katmanı, döndürme, yakınlaştırma ve geniş ekran çalışır. Seçilen kat kotunu korur, alt katlar %60 opaklığa iner, üst katlar ve çatı gizlenir. Kat ayırma ayrı araçtır.
- Sentetik 2+1 dairede salon, iki yatak odası, mutfak, banyo, hol, antre, çamaşır/depo ve balkon seçilebilir. Döşeme, halı, perde, dolap, yatak, mutfak ve banyo donatıları modelde geometrik ayrıntıyla işlendi. 2B şema ve 3B seçim eşleşiyor.
- Yönetim genel bakışı kompakt hale getirildi. Başvuru hareketi, proje kartı ve takvim masaüstünde birlikte okunabiliyor. Mobilde temel göstergeler daha yukarı alındı. 18 modül ve mevcut yetki kontrolleri korundu.

## Referanslarla görsel karşılaştırma

| Hedef | Son görünüm ve sınır |
| --- | --- |
| [Tavora](https://tavoraresidences.com/) | Onaylı mimari açılış ve saydam menü korundu. Menü uzun sayfa boyunca gezinmeyi sürdürüyor. |
| [Avada Media](https://avada-media.com/demo-apps/apartment-configurator/) | Büyük sahne, sağ seçim paneli, kat filtresi ve sahne içi bilgi etiketleri aynı ekranda. Sentetik cephede ayrıntı arttı. Fotogerçekçi çevre kalitesi referansın altında. |
| [Ma Sélection Immo](https://www.maselectionimmo.fr/) | İzometrik kesit iki yatak odası ve yardımcı alanları kapsıyor. Mobilya ve malzeme detayları görünür. Kesit, profesyonel render referansının fotogerçekçilik seviyesine ulaşmıyor. |
| [Listify](https://dribbble.com/shots/26161404-Listify-CRM-Real-Estate-Dashboard) | Özet, grafik, proje ve takvim daha kompakt yerleşiyor. Metrikler veritabanı sorgularından geliyor ve Tokmak panel yapısı kullanılıyor. |

## Doğrulama

- V1 derlemesi ve kaynak kontrolü geçti. V1 temel regresyonlarında 63 sunucu testi geçti.
- Menü 13 müşteri rotasında 1440, 768, 390 ve 320 pikselde kontrol edildi. Gerçek tarayıcı tekerlek hareketi ve mobil dokunma kaydırması, yukarı dönüş, Escape ve bölüm bağlantısı kontrol edildi.
- Yeni model için 9 seçilebilir alan, tüm kat görüntüsü ve kat kotları 0 / 3,1 / 6,2 / 9,3 / 12,4 m doğrulandı. Bunlar sentetik model koordinatlarıdır.
- Yönetim modülleri beş genişlikte toplam 90 görünümde kontrol edildi. Ayrı, değişiklik yapılabilen yerel sentetik veritabanında kayıt, medya yükleme, toplu stok, rol, randevu, rezervasyon ve CSV akışları geçti.
- Render hesabı yalnız sentetik örnekleri görüntüler. Sunucu oturum açma/kapama haricindeki yazma isteklerini engeller. Yeni inceleme parolası önceki paroladan bağımsız üretildi. Dağıtım paketine yalnız salt ve scrypt doğrulama özeti girdi. Parolanın kendisi yerel erişim dosyasında tutulur.
- Ekran görüntüsü paketi yalnız sentetik inceleme oturumundan alınan ekranları içerir. Gerçek firma arşivi, müşteri verisi, özel çizimler ve yerel erişim dosyaları dağıtım paketinde bulunmaz.

## Açık noktalar

- Yeni bina ve iç mekân inceleme ortamındadır. Gerçek kaynaklı üç kesitin geometrisi ve 27 mekân verisi değişmedi. Firma onaylı ölçülü 3B kaynaklar ve gerçek stok verileri ayrı onay bekliyor.
- Facebook içeriğine erişim kısıtlı kaldı. Mevcut doğrulanmış kaynaklar ve CMS taslakları korundu. [Firma kaynağı](https://www.facebook.com/profile.php?id=100057607054361)
- Gerçek üretim yayını ve ücretli hizmet alımı yapılmadı. Önceki açık sunum ayrı projesinde kaldı.

## İnceleme bağlantıları

[Güncel ana sayfa](https://tokmak-v133-review.onrender.com/) · [Portföy](https://tokmak-v133-review.onrender.com/projeler) · [Örnek proje](https://tokmak-v133-review.onrender.com/proje/inceleme-koruluk)

[Etkileşimli 3B bina](https://tokmak-v133-review.onrender.com/#/kesif/inceleme-koruluk?view=3d) · [Mobilyalı 3B daire](https://tokmak-v133-review.onrender.com/daire/inceleme-mobilyali-daire?view=3d) · [Özel ev](https://tokmak-v133-review.onrender.com/kendi-evinizi-yaptirin) · [Arsa](https://tokmak-v133-review.onrender.com/arsanizi-degerlendirin)

[Yönetim](https://tokmak-v133-review.onrender.com/#/yonetim) · [CRM](https://tokmak-v133-review.onrender.com/#/yonetim/crm) · [Stok](https://tokmak-v133-review.onrender.com/#/yonetim/stock) · [CMS](https://tokmak-v133-review.onrender.com/#/yonetim/settings) · [Takvim](https://tokmak-v133-review.onrender.com/#/yonetim/appointments)

Yönetim inceleme kullanıcı adı `inceleme@tokmak.example.invalid`. Parola yalnız yerel `.runtime/v134-review-access.json` dosyasında yer alır.

