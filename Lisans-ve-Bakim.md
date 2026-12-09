# Lisans ve bakım

Bu sayfadaki araçlar Office'in durumunu **okur**; lisans etkinleştirmez, değiştirmez veya kaldırmaz.

## Lisans durumu

Lisanslar sayfası, Office'in kendi `ospp.vbs` betiğini salt okunur çalıştırarak şunları gösterir:

- Lisanslı ürün adı ve kanalı (ör. RETAIL, VOLUME)
- Ürün anahtarının son beş karakteri (tam anahtar gösterilmez)
- Bildirim durumu

`ospp.vbs` bulunamazsa Office kurulu değildir ya da standart klasörlerde yoktur.

## KMS sunucu bağlantı testi

Kurumsal (toplu lisanslı) Office, bir KMS sunucusunun **1688** portundan etkinleştirme alır. Test, bu porta bağlantının açık olup olmadığını kontrol eder.

- Test sonucu "açık" ise ağ tarafında sorun yok demektir; etkinleştirme yine de sunucu tarafındaki ayarlara bağlıdır.
- Test "kapalı" ise güvenlik duvarı veya ağ yolunu kontrol edin.

## Office onarımı ve güncelleme kanalı

Lisanslar sayfasındaki kart, kurulu Office'i Microsoft'un Office Deployment Tool (ODT) ile yerinde onarır. İşlem sırasında ODT paketinin ve içinden çıkan `setup.exe` dosyasının Microsoft imzası doğrulanır.

- **Office'ı onar:** Kurulu ürün kimliği, mimari ve dille bir yapılandırma üretip `setup.exe /configure` çalıştırır. Office dosyaları onarılır; lisanslarınız değişmez.
- **Kanalı değiştir:** Yalnızca Microsoft 365 abonelik ürünlerinde etkinleşir. Microsoft'un önerdiği `<Updates Channel="..."/>` yapılandırmasını uygular. Kanal değişikliği, yeni kanaldan bir sürüm kurulduktan sonra arayüzde görünür.
- İşlem çıktısı kartın içindeki günlükte gösterilir; **İptal** ile durdurulabilir.
- Yönetici izni istenebilir.

Office açılmıyor ve onarım da yetmiyorsa Microsoft'un SaRA aracını kullanın: https://aka.ms/SaRA-officeUninstallFromPC

## Belge dönüştürme

Araçlar sayfasında Word, Excel ve PowerPoint dosyalarını PDF'e çevirebilirsiniz.

1. **Dosya seç** ile belgeyi seçin.
2. **Çıktı klasörü** ile hedefi belirleyin (varsayılan: indirme klasörü).
3. **PDF'e dönüştür** düğmesine basın.

Bu özellik, bilgisayarınızda kurulu Office'i kullanır. Office kurulu değilse dönüştürme başarısız olur.

## Dosya doğrulama (SHA-256)

Araçlar sayfasında bir kurulum dosyasını seçip **SHA-256 hesapla** düğmesine basın. Sonucu, dosyayı yayımlayan kişinin verdiği özetle karşılaştırın; eşleşmezse dosyayı kullanmayın.
