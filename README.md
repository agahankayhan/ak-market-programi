# AK Market Programı

Windows bilgisayarlarda yerel olarak çalışan, market satış ve ürün takibi için hazırlanmış masaüstü kasa uygulaması. Uygulama kendi penceresinde açılır; satış ve ürün verileri bilgisayardaki SQLite veritabanında saklanır.

## Özellikler

- Hızlı satış ekranı; kategori ve ürün kartları, metin veya barkodla arama
- Sepet yönetimi, miktar düzenleme ve yüzde indirim
- Nakit veya kart ödeme seçimi; nakit tahsilatında paraüstü hesabı
- Ürün ekleme, güncelleme, stok takibi ve ürün pasifleştirme
- Satış geçmişi, fiş tekrar yazdırma ve stokları geri yükleyen satış iptali
- Ara rapor ve satış gününü kapatan dahili Z raporu
- İşletme bilgileri, para birimi, fiş alt mesajı ve mağaza logosu ayarları
- Fiş ve barkod yazıcısı seçimi; Code 128 ürün etiketi basımı
- Yerel SQLite veri saklama ve makine koduna bağlı lisans etkinleştirme

## Kurulum ve başlatma

1. Windows bilgisayara Python 3.10 veya üzerini kurun.
2. Proje klasöründeki `Kurulum.bat` dosyasını bir kez çalıştırın. Gerekli Python paketleri kurulur.
3. `Baslat.bat` dosyasını çalıştırın. Uygulama masaüstü penceresinde açılır; Windows WebView2 gerekir.
4. İlk açılışta örnek ürünler ve `data/marketkasa.sqlite3` veritabanı oluşturulur.

## Barkod ve yazıcılar

- USB veya Bluetooth barkod okuyucuyu klavye (HID) modunda kullanabilirsiniz. Barkodun sonunda Enter gönderen okuyucu ürünü okutunca sepete ekler.
- Fiş ve etiket yazıcılarını Windows'a kurduktan sonra **Ayarlar > Yazdırma** bölümünden seçin.
- Uygulama fişleri ESC/POS uyumlu seçili yazıcıya gönderebilir. Fiş genişliği 58/80 mm için ayarlanabilir.
- Ürünler ekranından Code 128 barkodlu ve fiyat bilgili etiket basılabilir. Etiket ölçüsü ve yazıcı sürücüsü ayarları eşleşmelidir.

## Veriler ve lisans

Uygulama verileri `data/marketkasa.sqlite3` dosyasında tutulur. Bu dosyanın düzenli yedeğini alın. İlk kurulum 14 günlük deneme süresi başlatır. Deneme sonrasında lisans etkinleştirilene kadar yeni satış işlemleri kısıtlanır; kayıtlı veriler korunur. Lisans, uygulamanın Ayarlar ekranında gösterilen bilgisayar koduna bağlıdır.

## Önemli kapsam notu

Uygulamadaki satış özeti ve Z raporu dahili işletme raporlarıdır. Program mali cihaz, e-belge veya yasal mali Z raporu entegrasyonu sağlamaz. Mali belgeler için yetkili mali cihaz veya ilgili entegrasyon gerekir. Program ayrıca çevrimiçi lisans paneli, çoklu kasa eşitleme ve kullanıcı/rol yönetimi içermez.

## Teknolojiler

Python, Flask, SQLite, PyWebView ve HTML/CSS/JavaScript.

## Lisans

Depoda bulunan `LICENSE` dosyasına bakın.
