# Otomasyon

`--install-profile` seçeneği, uygulamayı arayüz açmadan çalıştırır. RMM araçlarından, PowerShell betiklerinden veya zamanlanmış görevlerden kullanılabilir:

```powershell
ParsOfisAraclari.exe --install-profile C:\config\kurulum.json
```

Çıkış kodu **0** ise tüm adımlar başarılı, **1** ise en az bir adım başarısız oldu demektir. Günlük varsayılan olarak `<profil>.log` dosyasına UTF-8 yazılır; konsol yoksa bile hata ayıklayabilirsiniz.

## Profil biçimi

JSON veya INI (`anahtar = değer`) kullanılabilir.

```json
{
  "download": ["Notepad++", "break"],
  "winget": ["Microsoft.PowerToys", "7zip.7zip"],
  "office_xml": "C:\\config\\configuration.xml",
  "dry_run": false,
  "continue_on_error": false,
  "log": "C:\\logs\\kurulum.log"
}
```

```ini
download = Notepad++, break
winget = Microsoft.PowerToys, 7zip.7zip
office_xml = configuration.xml
dry_run = false
continue_on_error = true
```

| Anahtar | Anlamı |
|---|---|
| `download` | Katalogdaki program kimlikleri veya adları (virgülle) |
| `winget` | winget paket kimlikleri; sessiz kurulum yapılır |
| `office_xml` | Office `configuration.xml` yolu; ODT ile indirilip kurulur |
| `dry_run` | `true` ise hiçbir şey çalıştırılmaz, yalnızca komutlar günlüğe yazılır |
| `continue_on_error` | `true` ise bir adım başarısız olsa da devam edilir |
| `log` | Günlük dosyası yolu |

## Adımlar

1. `download` girdileri katalogdan bulunur ve doğrudan indirme bağlantısı olanlar indirilir. İndirilen dosyalar `İndirilenler\Pars Ofis Araçları` klasörüne kaydedilir.
2. `winget` girdileri `winget install --id <kimlik> -e --silent` ile kurulur.
3. `office_xml` verilmişse Office Deployment Tool indirilir, yapılandırma `/download` ve `/configure` ile uygulanır.

## Öneriler

- Önce `dry_run = true` ile profili deneyin: üretilen komutları ve çözümlenen program adlarını günlükte görürsünüz.
- Kurulum paketlerinin doğrulanması: ODT paketinin ve `setup.exe` dosyasının Microsoft imzası uygulama tarafından kontrol edilir. Uygulama güncellemeleri ise GitHub'ın yayımladığı SHA-256 özetiyle doğrulanır.
- Taşınabilir sürümde de çalışır; ayarları Windows kullanıcı profilinde tutar.
