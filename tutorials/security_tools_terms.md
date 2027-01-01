# SECURITY TOOL TERMS

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

## 📌 Identity Management Tool terminolojisi

Aşağıdaki bilgiler `Gartner`'a göre yazılmıştır.

### 📌📌 IAM (⟷ Identity and Access Management ⟷ Kimlik ve Erişim Yönetimi)

`authentication` ve/veya `authorization` sağlayan server yazılımlarıdır.

şunlar için servis sağlayabilir:
- Workforce `IAM` (Çalışanlar, İç Kullanıcılar)
- `Customer IAM (⟷ CIAM)` (Müşteriler, Dış Kullanıcılar)

bazı ürünler:

- `keycloak`

- `IBM`'in ürünü:

  Ürün ismi çok değişti. O sebeple `eski isim -> yeni isim` olarak yazdım.

  `IBM`'in kendi sunucularında manage ettiği ürün:
  
  `IBM Cloud Identity` -> `IBM Security Verify` -> `IBM Verify`
  
  on-prem ürün:

  `IBM Security Access Manager (⟷ ISAM)` (version 9) -> `IBM Security Verify Access` (version 10) -> `IBM Verify Identity Access` (version 11)

  Yuakrıdkai 2 ürün aynı servisleri sunuyor. Ama arkaplanda atammen aynı binary mi onun hakkında resmi bir döküman bulamadım.

### 📌📌 PAM (⟷ Privileged Access Management ⟷ Ayrıcalıklı Erişim Yönetimi)

zorunlu özellikler:

- vault for passwords
- Session Recording
- JIT (Just-In-Time) Access (1 defalık session izni verme)
- aşağıdkailerden en az birine hizmet etmek zorunda:
  - Makineler (Machine / Non-interactive)
    
    sadece bunu destekleyen yazılımlara `Secrets Manager` denir.
    
    bazı yazılımlar:
    - `HashiCorp` `Vault`
    - `conjur secrets manager enterprise`

  - İnsanlar (Human / Interactive)
  
    örnek yazılımlar:
    - ürün adı: `CyberArk PAM`. firmanın adı `CyberArk`. ürünün eski adı: `PAS (⟷ Privileged Access Security)`. Bulut hizmetinin ismi: `CyberArk Privilege Cloud`

### 📌📌 IGA (⟷ Identity Governance & Administration)

- Kullanıcı Yaşam Döngüsü (Lifecycle / Provisioning) (işten çıkarılan kişinin yetkilerinin 3üncü parti bulut ve on-prem sistemlerden silinmesi için aksiyon alabilir)
- Yetki Gözden Geçirme (belirli periyotlarda yetkileri yöneticilere raporlama)
- Görevler Ayrılığı (Segregation of Duties - SoD) Kontrolü (Bir kullanıcı hem "Fatura Oluşturan" hem de "Ödeme Onaylayan" rolünde olursa suistimal yapabilir. bunları engeller.)

bazı yazılımlar:
- `Okta Identity Governance (⟷ OIG)`
- `Microsoft Entra ID Governance`

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 SIEM (⟷ Security Information & Event Management)

Farklı yazılımlardan:
- standart formattaki log'ları dosyalardan okur,
- `OTEL` veya `Syslog` gibi protocol'lerden bilgi toplar

bunların hepsini analiz eder, saldırıları tespit eder, alarm'lar üretir.

Bazı ürünler:
- `Microsoft Sentinel`
- `Splunk Enterprise Security`

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •
