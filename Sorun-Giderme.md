# Sorun giderme

## Uygulama iki kez açılmıyor

Uygulama tek örnek çalışır. İkinci açılış, çalışan pencereyi öne getirir.

## İndirme yarıda kaldı

Uygulamayı kapatıp açtığınızda yarım kalan indirmeler kaldığı yerden devam eder. Sunucu Range isteklerini desteklemiyorsa indirme baştan başlar.

İndirme iptal edilirse yarım dosya silinir.

## İndirilen dosya bozuk görünüyor

Araçlar sayfasında **SHA-256 hesapla** ile dosyanın özetini alın ve yayımcının verdiği değerle karşılaştırın. Eşleşmiyorsa dosyayı yeniden indirin.

## ISO oluşturulamadı

ISO üretimi Windows ADK içindeki `oscdimg` aracını gerektirir. ADK'yı kurun; `oscdimg` standart ADK klasöründe veya PATH üzerinde bulunabilmelidir. ADK kurulu değilse hazırlık klasörünü alıp ISO'yu başka bir araçla oluşturabilirsiniz.

## Office kurulu görünmüyor

- Lisanslar sayfasında **Yenile** düğmesine basın.
- Office, standart kurulum klasörlerinde değilse `ospp.vbs` bulunamaz. Bu durumda kurulum bilgisi okunamaz; Office'i Ayarlar > Uygulamalar listesinden kontrol edin.

## Winget ile kurulum başarısız

- `winget` komutunun PowerShell'de çalıştığını doğrulayın.
- Program listesindeki winget kimliği güncel olmayabilir; **Program ekle** ile kendi kaydınızı ekleyebilirsiniz.

## Uzak katalog güncellenmiyor

Ayarlar sayfasındaki adres bir JSON dosyasına işaret etmelidir. Adresin erişilebilir olduğunu tarayıcıda kontrol edin.

## Güncelleme denetimi başarısız

- İnternet bağlantısını ve GitHub'a erişimi kontrol edin.
- Proxy kullanıyorsanız **Ayarlar > İndirme ayarları > Proxy** alanına girin; boş bırakılırsa sistem proxy'si kullanılır.
- Elle denetlemek için **Ayarlar > Güncellemeler > Güncellemeleri kontrol et** düğmesini kullanın.

## İndirme çok yavaş

- **Ayarlar > İndirme ayarları** bölümündeki **Hız sınırı** değerini kontrol edin; gerekiyorsa Sınırsız yapın.
- Birden çok dosya indiriyorsanız **Eşzamanlı indirme** sayısını artırmayı deneyin.

## Hata raporu

Sorun devam ederse [GitHub sorun sayfasında](https://github.com/pars-sistem-yonetici/pars-ofis-araclari/issues) yeni bir kayıt açın. Hangi sayfada, hangi adımda hata aldığınızı ve sürüm numarasını (kenar çubuğunun altı) yazın.
