# AK Market Programı

Marketinizde ürün ve satış takibi için hazırlanan Windows masaüstü kasa programı.

## Başlangıç

1. Size verilen `AK Market.exe` dosyasını Windows bilgisayarınıza kaydedin.
2. Dosyaya çift tıklayarak programı açın. Ayrı bir kurulum yapmanız gerekmez.
3. İlk açılışta örnek ürünler görüntülenir. Gerçek satışa başlamadan önce ürün adlarını, barkodları, fiyatları ve stok bilgilerini kendi işletmenize göre düzenleyin.

## 14 günlük deneme ve lisans

Programı ilk açtığınız tarihten itibaren **14 gün boyunca deneme sürümü olarak kullanabilirsiniz**. Deneme süresi içinde programın satış özelliklerini deneyebilirsiniz.

Deneme süresi sona erdiğinde yeni satış işlemleri durur. Satışa devam edebilmek için lisans satın almanız ve lisans anahtarını etkinleştirmeniz gerekir. Kayıtlı ürün ve satış verileriniz lisans süresi dolduğunda silinmez.

### Lisans nasıl alınır ve etkinleştirilir?

1. Programda **Ayarlar > Lisans** bölümünü açın.
2. Ekranda görünen **Bilgisayar kodunu** lisans için programı size sağlayan satıcıya iletin.
3. Bilgisayar kodunuza özel lisans anahtarını aldıktan sonra aynı ekrandaki alana girip **Lisansı etkinleştir** düğmesine basın.

Lisans anahtarı bilgisayar kodunuza bağlıdır. Başka bir bilgisayara geçmeniz durumunda yeni bilgisayar için lisans konusunda satıcıyla iletişime geçin.

## Programda neler var?

- Barkod okuyarak veya ürün aramasıyla hızlı satış ve sepet oluşturma
- Ürün, fiyat ve stok bilgilerini düzenleme
- Nakit ve kart ödeme seçimi; nakit ödemede paraüstü hesabı
- Satış geçmişini görüntüleme, fişi tekrar yazdırma ve satış iptali
- Ara satış raporu ve gün sonu işletme raporu
- İşletme bilgilerini, para birimini ve fiş mesajını düzenleme
- Fiş ve barkod etiketi yazıcılarını seçme

## Ürün ve satış verileriniz

Ürünleriniz, ayarlarınız ve satış kayıtlarınız bu bilgisayarda saklanır. Uygulama veritabanı Windows kullanıcı hesabınızın yerel uygulama verileri klasöründedir: `%LOCALAPPDATA%\MarketKasa\data\marketkasa.sqlite3`.

Bilgisayarınızı değiştirmeden önce veritabanı dosyanızın yedeğini alın. Lisans anahtarı bilgisayara bağlı olduğu için veritabanı yedeğini taşımak tek başına yeni bilgisayarda lisansı etkinleştirmez.

## Yazıcı ve barkod okuyucu

Barkod okuyucunuz klavye (HID) modunda çalışıyorsa barkodu arama alanına okutabilirsiniz. Fiş veya etiket yazdırmak için yazıcıyı Windows'a kurduktan sonra programın **Ayarlar > Yazdırma** bölümünden seçin. Etiket yazıcısında, seçtiğiniz etiket ölçüsüne uygun kağıt tanımlı olmalıdır.

## Bilgilendirme

Programdaki satış özeti ve gün sonu raporu işletme içi takip içindir. Gün sonu raporu yasal mali Z raporu değildir; program mali cihaz veya e-belge entegrasyonu sağlamaz.
