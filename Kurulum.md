# Kurulum

Pars Ofis Araçları iki biçimde dağıtılır. Her ikisi de [son sürüm](https://github.com/pars-sistem-yonetici/pars-ofis-araclari/releases/latest) sayfasında bulunur.

| Paket | Dosya | Ne zaman |
|---|---|---|
| Setup | `Pars-Ofis-Araclari-Setup-1.5.2.exe` | Başlat menüsü kısayolu ve kaldırma kaydı istiyorsanız |
| Portable | `Pars-Ofis-Araclari-Portable-1.5.2.zip` | Kurulum yapmadan çalıştırmak veya bir bellekte taşımak istiyorsanız |

## Setup ile kurulum

1. Setup dosyasını çalıştırın.
2. Dili seçin (Türkçe veya English).
3. Lisans metnini okuyup kabul edin.
4. Kurulum klasörünü onaylayın. Varsayılan klasör kullanıcı profilinizdedir, yönetici izni gerekmez.
5. Kurulum bittiğinde uygulamayı hemen açabilirsiniz.

Kaldırmak için Windows Ayarlar > Uygulamalar listesini kullanın.

## Portable kullanım

1. Zip dosyasını istediğiniz bir klasöre çıkarın.
2. `ParsOfisAraclari.exe` dosyasını çalıştırın.

Ayarlar Windows kullanıcı profilinde (kayıt defteri) saklanır. Portable klasörünü başka bir bilgisayara taşıdığınızda ayarlar ve indirme geçmişi taşınmaz.

## Sessiz kurulum

Program ayrıntı panelinde **İndir** düğmesinin yanındaki **Sessiz kur** kutusunu işaretlerseniz, indirme tamamlandığında kurulum dosyası penceresiz çalıştırılır. Seçim uygulamada saklanır.

- Kurulum türü dosyadan tanınır: MSI, Inno Setup, NSIS, InstallShield, WiX Burn, Squirrel.
- Tür tanınamazsa ve programın winget kimliği varsa `winget install --silent` kullanılır.
- Yönetici izni gereken kurulumlarda Windows UAC onayı isteyebilir.
- Kurulum bitince "Kuruldu · Yüklü" bilgisi, tepsi bildirimi ve katalogda **Yüklü** rozeti gösterilir. Kurulum başarısızsa çıkış kodu bildirilir.

## Dil

Arayüz dili **Ayarlar > Dil** bölümünden değiştirilir. Dil değişince pencere uygulama kapanmadan yeniden kurulur.

## İndirme klasörü

Varsayılan indirme klasörü Windows'un `Downloads` klasörüdür. **Ayarlar > İndirme klasörü** bölümünden değiştirilebilir.

## Güncelleme

Uygulama yeni sürümleri kendisi denetler: açılışta ve **Ayarlar > Güncellemeler** bölümünde seçilen aralıkta (her 6, 12 veya 24 saatte bir; istenirse kapatılabilir). Hemen denetlemek için aynı bölümdeki **Güncellemeleri kontrol et** düğmesini kullanın.

- **Setup ile kurulu kopya:** Onay verdiğinizde yeni Setup paketi indirilir ve SHA-256 özeti doğrulanır; uygulama kapanır, kurulum sessizce çalışır ve uygulama yeniden açılır.
- **Portable kopya:** Taşınabilir paket program içinden indirilir (ilerleme, duraklat/sürdür). İndirme bitince zip'i açıp mevcut klasörün üzerine kopyalayın.

## İndirme ayarları

**Ayarlar > İndirme ayarları** bölümünden:

- **Eşzamanlı indirme:** Aynı anda kaç indirmenin çalışacağı (1-6). Fazlası sıraya alınır.
- **Hız sınırı:** Tüm indirmeler için ortak üst sınır (sınırsız veya 512 KB/s - 10 MB/s).
- **Proxy:** `http://host:port`, `socks5://host:port` veya `kullanici:sifre@host:port`. Boş bırakılırsa sistem proxy'si kullanılır.

İndirilen dosyaların listesi **İndirilenler > İndirme geçmişi** sayfasında durur: kayıtları tekrar indirebilir veya klasörlerini açabilirsiniz.

## Görünüm

**Ayarlar > Görünüm** bölümünde açık/koyu tema ve renk paleti (Sıcak kâğıt, Gece mavisi, Adaçayı) seçilir.
