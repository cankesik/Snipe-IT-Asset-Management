# Snipe-IT | BT Demirbaş ve Envanter Yönetimi

Snipe-IT kullanılarak örnek bir kurum için hazırlanmış **BT demirbaş ve envanter yönetimi** uygulama projesi. Çalışmada lokasyon ve departman yapısı oluşturulmuş; donanım, ağ cihazları, çevre birimleri, sarf malzemeleri ve yazılım lisansları sisteme kaydedilmiş; örnek kullanıcılar tanımlanarak cihaz ve lisans zimmetleme işlemleri gerçekleştirilmiştir.

> **Proje türü:** Kişisel uygulama / test ortamı  
> **Platform:** Snipe-IT  
> **Dil:** Türkçe

## Projenin amacı

BT envanterinin merkezi bir sistem üzerinden takip edilmesini uygulamalı olarak deneyimlemek. Varlıkların kategorilere ayrılması, kullanıcı ve departmanlarla ilişkilendirilmesi ve zimmet durumlarının kayıt altına alınması hedeflenmiştir.

## Kapsam

- Merkez ofis lokasyonunun tanımlanması
- Kurumsal departman yapısının oluşturulması
- Envanter kategorileri ve varlık modellerinin düzenlenmesi
- Bilgisayar, monitör, yazıcı ve aksesuarların kaydedilmesi
- Firewall, switch, router, modem ve kablosuz erişim noktalarının envantere eklenmesi
- Bileşen ve sarf malzemesi kayıtlarının oluşturulması
- Yazılım lisanslarının tanımlanması
- Departmanlara göre örnek kullanıcı hesaplarının oluşturulması
- Donanım ve lisansların kullanıcılara atanması (zimmet)
- Kayıtların liste ve detay ekranlarından kontrol edilmesi

## Uygulama aşamaları

### 1. Lokasyon ve departman yapısı

İlk olarak envanterin fiziksel konumunu göstermek amacıyla **Merkez Ofis İstanbul** lokasyonu tanımlandı. Ardından Yönetim, İnsan Kaynakları, Muhasebe ve Finans, Depo, Operasyon, Müşteri Hizmetleri, Satış ve Pazarlama ve Bilgi İşlem gibi departmanlar oluşturuldu.

| Lokasyon | Departman yapısı |
|---|---|
| Merkez Ofis İstanbul | Yönetim, İnsan Kaynakları, Muhasebe ve Finans, Depo, Operasyon, Müşteri Hizmetleri, Satış ve Pazarlama, Bilgi İşlem |

![Lokasyon](screenshots/01-organization/location.png)
*Merkez Ofis İstanbul lokasyon kaydı.*

![Departmanlar](screenshots/01-organization/departments.png)
*Oluşturulan departmanların listesi.*

### 2. Kategoriler ve varlık modelleri

Envanterin düzenli tutulabilmesi için kategoriler ve cihaz modelleri tanımlandı. Böylece farklı türdeki varlıkların kendi sınıfları altında tutulması ve daha kolay filtrelenmesi amaçlandı.

![Kategoriler](screenshots/02-inventory/categories.png)
*Envanter kategorileri.*

![Varlık modelleri](screenshots/02-inventory/asset-models.png)
*Tanımlanan varlık modelleri.*

### 3. Donanım ve ağ cihazları

Örnek kurumda kullanılabilecek BT ekipmanları envantere eklendi. Ağ altyapısı kapsamında firewall, switch ve router kayıtları; ofis ekipmanları kapsamında yazıcı ve aksesuar kayıtları oluşturuldu. Bileşen ve sarf malzemeleri de envanter yapısına dahil edildi.

| Varlık türü | Örnek kayıt |
|---|---|
| Ağ güvenliği | Firewall |
| Ağ altyapısı | Switch, router, modem, kablosuz erişim noktası |
| Ofis ekipmanı | Yazıcı |
| Kullanıcı ekipmanı | Klavye, mouse, kulaklık, adaptör, docking station |
| Diğer envanter | Bileşenler ve sarf malzemeleri |

![Firewall](screenshots/03-assets/firewall.png)
*Firewall varlık kaydı.*

![Switch](screenshots/03-assets/network-switch.png)
*Switch varlık kaydı.*

![Router](screenshots/03-assets/router.png)
*Router varlık kaydı.*

![Yazıcı](screenshots/03-assets/printer.png)
*Yazıcı varlık kaydı.*

![Aksesuarlar](screenshots/03-assets/accessories.png)
*Aksesuar listesi.*

![Bileşenler](screenshots/03-assets/components.png)
*Bileşen kayıtları.*

![Sarf malzemeleri](screenshots/03-assets/consumables.png)
*Sarf malzemesi kayıtları.*

### 4. Yazılım lisansları

Snipe-IT'in lisans yönetimi alanında Windows, Microsoft Office, Kaspersky, VMware/vSphere ve SQL Server gibi örnek yazılım/lisans kayıtları oluşturuldu. Lisansların donanım envanterinden ayrı takip edilebilmesi hedeflendi.

![Lisanslar](screenshots/04-licenses/licenses.png)
*Yazılım lisanslarının listesi.*

### 5. Kullanıcı hesapları

Oluşturulan departmanlara uygun örnek personel hesapları sisteme eklendi. Bu kullanıcı kayıtları, cihaz ve lisansların ilgili çalışanlarla ilişkilendirilmesi için kullanıldı.

![Bilgi İşlem kullanıcısı](screenshots/05-users/it-user.png)
*Bilgi İşlem departmanından örnek kullanıcı.*

![Depo kullanıcısı](screenshots/05-users/warehouse-user.png)
*Depo departmanından örnek kullanıcı.*

![Yönetim kullanıcısı](screenshots/05-users/management-user.png)
*Yönetim departmanından örnek kullanıcı.*

### 6. Donanım zimmetleme

Varlık ve kullanıcı kayıtları tamamlandıktan sonra örnek cihazlar ilgili kullanıcılara atandı. Bilgi İşlem, Muhasebe ve Finans gibi departmanlarda masaüstü bilgisayar ve monitör; yönetim ekibinde dizüstü bilgisayar zimmetleme örnekleri oluşturuldu.

![Bilgi İşlem zimmeti](screenshots/06-assignments/it-desktop-assignment.png)
*Bilgi İşlem kullanıcısına masaüstü bilgisayar ataması.*

![Muhasebe zimmeti](screenshots/06-assignments/finance-desktop-assignment.png)
*Muhasebe ve Finans departmanından örnek cihaz ataması.*

![Yönetim dizüstü bilgisayar zimmeti](screenshots/06-assignments/management-laptop-assignment.png)
*Yönetim kullanıcısına dizüstü bilgisayar ataması.*

### 7. Lisans atamaları

Tanımlanan yazılım lisansları için de kullanıcı bazlı atama örnekleri gerçekleştirildi. Böylece yalnızca fiziksel cihazların değil, yazılım lisanslarının da kullanıcılarla ilişkilendirilebildiği gösterildi.

![Office 365 lisans ataması](screenshots/07-license-assignments/office365-assignment.png)
*Office 365 lisans atamasından örnek ekran.*

## Kullanılan Snipe-IT işlevleri

- Locations
- Departments
- Categories
- Asset Models
- Assets
- Accessories
- Components
- Consumables
- Licenses
- Users
- Checkout / Assignment

## Proje çıktısı ve kazanımlar

Bu uygulama ile örnek bir kurumun BT envanter yapısı Snipe-IT üzerinde modellenmiştir. Çalışma sırasında envanter kategorilendirme, varlık kaydı oluşturma, kullanıcı ve departman yönetimi, donanım zimmetleme ve lisans atama adımları uygulamalı olarak deneyimlenmiştir.

## Dokümantasyon

Ayrıntılı aşama açıklamaları ve ek ekran görüntüleri için:

- [Word Proje Dokümantasyonu](docs/Snipe-IT-Proje-Dokumantasyonu.docx)

## Depo yapısı

```text
Snipe-IT-Asset-Management/
├── README.md
├── docs/
│   └── Snipe-IT-Proje-Dokumantasyonu.docx
└── screenshots/
    ├── 01-organization/
    ├── 02-inventory/
    ├── 03-assets/
    ├── 04-licenses/
    ├── 05-users/
    ├── 06-assignments/
    └── 07-license-assignments/
```

## Not

Bu depo, öğrenme ve uygulama amacıyla hazırlanmış örnek bir test projesidir. Ekran görüntülerinde yer alan kullanıcılar ve envanter kayıtları demo/test verileridir. Gerçek ortama ait parola, erişim anahtarı, lisans anahtarı veya kişisel veri paylaşılmamalıdır.
