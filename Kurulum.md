# Kurulum

Pars Ofis Araçları iki biçimde dağıtılır. Her ikisi de [son sürüm](https://github.com/pars-sistem-yonetici/pars-ofis-araclari/releases/latest) sayfasında bulunur.

| Paket | Dosya | Ne zaman |
|---|---|---|
| Setup | `Pars-Ofis-Araclari-Setup-1.3.1.exe` | Başlat menüsü kısayolu ve kaldırma kaydı istiyorsanız |
| Portable | `Pars-Ofis-Araclari-Portable-1.3.1.zip` | Kurulum yapmadan çalıştırmak veya bir bellekte taşımak istiyorsanız |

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
