# Office dağıtımı

**Microsoft Office** kategorisindeki sayfalar Office Deployment Tool (ODT) üzerine kuruludur. Uygulama kurulum dosyalarını Microsoft'un resmi `setup.exe` aracıyla indirir ve kurar; Office'in kendisini yeniden paketlemez.

## Dağıtım oluştur

Ürün, uygulamalar, mimari, güncelleme kanalı ve dil seçilir. Sayfa, seçimlere göre bir `configuration.xml` üretir.

- **Ürün ve uygulamalar:** Microsoft 365 Kurumsal, Office 2024/2021 ve benzeri sürümler; Word, Excel, PowerPoint, Outlook, OneNote, Access, Publisher, Teams.
- **Mimari:** 64-bit önerilir. 32-bit yalnızca eski eklentileriniz buna ihtiyaç duyuyorsa seçin.
- **Güncelleme kanalı:** Güncel Kanal veya kurumsal kanallar.
- **Seçenekler:** Önceki Office sürümlerini kaldırma, paylaşımlı bilgisayar etkinleştirmesi, otomatik güncellemeleri kapatma.

### XML içe ve dışa aktarma

- **Dışa aktar** ile hazırlanan yapılandırmayı `.xml` dosyası olarak kaydedin.
- **İçe aktar** ile daha önce kaydettiğiniz dosyayı yükleyin; seçimler otomatik doldurulur.

### Profiller

Sık kullandığınız yapılandırmayı profil olarak kaydedin ve listeden tekrar yükleyin.

## Dağıtımı indirme ve kurma

- **İndirme kuyruğuna ekle:** ODT ile kurulum dosyaları indirilir. Bu işlem birkaç GB yer kaplar ve uzun sürebilir; indirme duraklatılıp sürdürülebilir.
- **Kur:** İndirilen dosyalar `configuration.xml` ile kurulur.

## ISO oluşturma

**ISO indir** sayfası, seçilen Office sürümünün kurulum dosyalarını indirip bir ISO görüntüsü üretir.

- ISO üretimi Windows ADK (Assessment and Deployment Kit) içindeki `oscdimg` aracını gerektirir. ADK kurulu değilse uygulama ISO adımını atlar ve hazırlık klasörünü bırakır.
- **ISO hazırlık klasörü** düğmesi, `configuration.xml` ve kurulum dosyalarını içeren klasörü açar; ISO'yu istediğiniz araçla da oluşturabilirsiniz.

## Kurulu Office sürümü

Lisanslar sayfası, Windows kayıt defterinden kurulu Office bileşenlerini ve ClickToRun güncelleme kanalını okur. Bu bilgi salt okunurdur.

> Microsoft 365 ürünleri bir abonelik ürünüdür. Bu uygulama yalnızca kurulum paketini indirme akışını kolaylaştırır; lisans Microsoft hesabınızdan yönetilir.
