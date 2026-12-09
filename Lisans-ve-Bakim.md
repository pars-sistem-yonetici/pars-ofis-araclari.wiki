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

## Office onarımı

Office açılmıyor veya normal yolla kaldırılamıyorsa Microsoft'un **SaRA** (Destek ve Kurtarma Yardımcısı) aracını kullanın. Uygulama bu aracın resmi sayfasını açar; aracı kendisi çalıştırmaz.

## Belge dönüştürme

Araçlar sayfasında Word, Excel ve PowerPoint dosyalarını PDF'e çevirebilirsiniz.

1. **Dosya seç** ile belgeyi seçin.
2. **Çıktı klasörü** ile hedefi belirleyin (varsayılan: indirme klasörü).
3. **PDF'e dönüştür** düğmesine basın.

Bu özellik, bilgisayarınızda kurulu Office'i kullanır. Office kurulu değilse dönüştürme başarısız olur.

## Dosya doğrulama (SHA-256)

Araçlar sayfasında bir kurulum dosyasını seçip **SHA-256 hesapla** düğmesine basın. Sonucu, dosyayı yayımlayan kişinin verdiği özetle karşılaştırın; eşleşmezse dosyayı kullanmayın.
