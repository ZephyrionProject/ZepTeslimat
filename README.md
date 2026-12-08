# ZepTeslimat

![Minecraft](https://img.shields.io/badge/Minecraft-1.21%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Spigot%20%2F%20Paper-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Oyuncuların belirli kategorilerde eşya teslim ederek sezonluk sıralamaya girdiği teslimat (delivery) eklentisi. Sezon yönetimi, liderlik tablosu GUI'si, Farmer entegrasyonu ve Discord webhook bildirimleri içerir.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Sezonluk Teslimat Sistemi:** Belirli aralıklarla sıfırlanan teslimat sezonları ve dönem sonunda sıralamaya göre ödül dağıtımı.
- **Kategori ve Liderlik Menüleri:** Ana teslimat menüsü, alt teslimat kategorileri ve en çok teslimat yapan oyuncuların listelendiği GUI.
- **Farmer Entegrasyonu:** Oyuncuların Farmer deposundaki ürünleri kolayca teslim edebilmesi için doğrudan entegrasyon.
- **Discord Webhook ve PlaceholderAPI:** Sezon sonuçları ve önemli teslimat olayları için Discord webhook bildirimleri; skor tablosu için PlaceholderAPI desteği.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Spigot / Paper 1.21+ | Zorunlu |
| Java 21+ | Zorunlu |
| PlaceholderAPI | Opsiyonel (sıralama ve istatistik değişkenleri) |
| Farmer | Opsiyonel (çiftçi deposu entegrasyonu) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/teslimat` | `/teslim`, `/delivery` | Teslimat ana menüsünü açar | `teslimat.use` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `teslimat.use` | Teslimat menüsünü kullanma | Herkes |
| `teslimat.admin` | Sezon ve yapılandırma yönetimi | OP |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
