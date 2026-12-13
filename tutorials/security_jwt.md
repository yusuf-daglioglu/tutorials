# SECURITY JWT

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

## 📌 JSON Web Token (⟷ JWT)

alternative pronunciation: `jot`. `kaynak: https://pepa.holla.cz/wp-content/uploads/2017/06/jwt-handbook.pdf "The JWT Handbook", "Sebastian E. Peyrott", "Auth0 Inc.", Version 0.11.0, 2016-2017, title: "Chapter 1", sub-title: "Introduction".`

Session yönetimlerinde giden token'ın (kullanıcı authentication konusuyla ilgili giden gelen tüm bilgilerin) formatı ile ilgili özel bir standarttır. içinde ne gideceği ve nasıl doğrulanacağı hakkında standart içermez.

`JWT`, iki standarttan birini implemente ederek kullanılmak zorundadır: `kaynak: RFC 7519 title: "7.2. Validating a JWT", madde 7.`

- `JSON Web Signature (⟷ JWS)`
- `JSON Web Encryption (⟷ JWE)`

## 📌 JWS vs JWE

Aşağıdaki tüm açıklamalar için kaynak: `kaynak: https://pepa.holla.cz/wp-content/uploads/2017/06/jwt-handbook.pdf "The JWT Handbook", "Sebastián E. Peyrott", "Auth0 Inc.", Version 0.11.0, 2016-2017, title: "Chapter 5", sub-title: "JSON Web Encryption (JWE)", 1-4th paragraph.`

`JWS`, token'ın data kısmını şifrelemez. `JWE` şifreler.

`JWS` ve `JWE`, kendi içinde 2 farklı scheme ile yetki yönetimini sağlıyor. Bu 2 yöntemden sadece bir tanesi seçilmek zorunda.

### 📌📌 shared secret scheme

tüm sistemde sadece tek bir secret key var.

- `JWS`

| sahip olunan key | token generate (token sign) | token decrypt          | token validate |
|------------------|-----------------------------|------------------------|----------------|
| key              | true                        | true (zaten body açık) | true           |
| no key           | false                       | true (zaten body açık) | false          |

- `JWE`

| sahip olunan key | token generate (token encrypt) | token decrypt | read token data | token validate |
|------------------|--------------------------------|---------------|-----------------|----------------|
| key              | true                           | true          | true            | true           |
| no key           | false                          | false         | false           | false          |

### 📌📌 public private key scheme

- `JWS`

| sahip olunan key | token generate (token sign) | token decrypt          | token validate |
|------------------|-----------------------------|------------------------|----------------|
| `private key`    | true                        | true (zaten body açık) | true           |
| `public key`     | false                       | true (zaten body açık) | true           |
| no key           | false                       | true (zaten body açık) | false          |

- `JWE`

| sahip olunan key | token generate (token encrypt) | token decrypt | read token data | token validate |
|------------------|--------------------------------|---------------|-----------------|----------------|
| `private key`    | true                           | true          | true            | true           |
| `public key`     | true                           | false         | false           | false          |
| no key           | false                          | false         | false           | false          |

## 📌 JWE

İki şekilde serialize edilebilir: `kaynak: RFC 7516 title: "7. Serializations", all subtitles`.

- `JWE` Compact Serialization

  ```text
  BASE64URL(UTF8(JWE Protected Header)) || '.' ||
  BASE64URL(JWE Encrypted Key) || '.' ||
  BASE64URL(JWE Initialization Vector) || '.' ||
  BASE64URL(JWE Ciphertext) || '.' ||
  BASE64URL(JWE Authentication Tag)
  ```

- `JWE` JSON Serialization

  ```json
  {
  "protected":"<integrity-protected shared header contents>",
  "unprotected": "<non-integrity-protected shared header contents>",
  "recipients":[
    {"header":"<per-recipient unprotected header 1 contents>",
    "encrypted_key":"<encrypted key 1 contents>"},
    {"header":"<per-recipient unprotected header N contents>",
    "encrypted_key":"<encrypted key N contents>"}],
  "aad":"<additional authenticated data contents>",
  "iv":"<initialization vector contents>",
  "ciphertext":"<ciphertext contents>",
  "tag":"<authentication tag contents>"
  }
  ```

## 📌 Unsecured JWT

algoritması `none` olan bir `JWT` token'ıdır. Aynı zamanda algoritması `none` olan bir `JWS`'tir.

## 📌 JS Object Signing and Encryption (⟷ JOSE)

`JOSE` sadece `JSON` imzalama ve şifreleme framework'üdür. `JWT`'den bağımsız bir framework'tür.

`JWT`, `JOSE` kullanır.

## 📌 JWT yapısı

`JWT` üç temel kısımdan oluşur:

### 📌📌 JWT header

header'da aşağıdaki iki kısım standart'tır. ekstra isteğe bağlı field'lar eklenebilir.

```json
{
    "alg": "HS256",
    "typ": "JWT" ,

    "other custom fields can be put here": "other values..."
}
```

Bazı header property'leri önceden belirlenmiş durumda. listesi burada: `rfc 7515 title: "4.1. Registered Header Parameter Names" all subtitles`. Bunlardan bazıları kısaca:

Bazı header alanları:

#### 📌📌📌 typ (type)

sabit bir değerdir. farklı bir `JSON` objesi olup olmadığını ayır edebilmek için bu şekilde verilmiştir.

#### 📌📌📌 alg (algorithm)

`JWS` based `JWT`'lerde content'i şifrelemek için kullanılan algoritmanın adını içerir.

`JWE` based `JWT`'lerde ise; content'i şifrelemek için kullanılacak key'i (`Content Encryption Key (⟷ CEK)`) şifrelemek için kullanılacak algoritmanın adını tutar. `kaynak: https://pepa.holla.cz/wp-content/uploads/2017/06/jwt-handbook.pdf "The JWT Handbook", "Sebastian E. Peyrott", "Auth0 Inc.", Version 0.11.0, 2016-2017, title: "5.1.3 The Header"`

#### 📌📌📌 enc (Encryption Algorithm)

Bu `JWE` standardından geliyor. (`JWS`'de bu yok.)

content'i şifrelemek için kullanılan algoritmanın adını tutar. `kaynak: https://pepa.holla.cz/wp-content/uploads/2017/06/jwt-handbook.pdf "The JWT Handbook", "Sebastian E. Peyrott", "Auth0 Inc.", Version 0.11.0, 2016-2017, title: "5.1.3 The Header".`

`Ek not`: content, `CEK` ile şifrelenir. `kaynak: https://pepa.holla.cz/wp-content/uploads/2017/06/jwt-handbook.pdf "The JWT Handbook", "Sebastián E. Peyrott", "Auth0 Inc.", Version 0.11.0, 2016-2017, title: "5.1.3 The Header".`

#### 📌📌📌 Zip

compression algorithm

- `jku`
- `jwk` (`JSON Web Key`)
- `kid` (`Key ID`)
- `x5u` (`X.509` `URL`)
- `x5c` (`X.509` Certificate Chain)
- `x5t` (`X.509` Certificate `SHA-1` Thumbprint)
- `x5t#S256` (`X.509` Certificate `SHA-256` Thumbprint)
- `cty` (`Content Type`)
- `crit` (`Critical`)

### 📌📌 JWT payload (⟷ JWT claims)

`JWT` payload içerisindeki her field'a `claim` denir. `claim` terimi `iddia etmek` anlamına gelir. bu sebeple, bazen payload'a, onun çoğul hali olan `claims` terimi kullanılabilir.

```json
{
    "userId": "3344552266",
    "expire": 1486220816,
    "roles": ["admin", "user"]
}
```

payload içerisinde ne olacağına `JWT` karışmaz. fakat standart olması (çakışma olmaması açısından) amaçlı bazı önceden belirlenmiş property'ler vardır. bunların bazıları: `RFC 7519 "4.1.  Registered Claim Names"` başlığı.

Registered `claim`'lere `public claims` de deniliyor. bu durumda, kendi projemizde kullandığımız custom claim'ler `Private Claims` oluyor. `kaynak: https://pepa.holla.cz/wp-content/uploads/2017/06/jwt-handbook.pdf "The JWT Handbook", "Sebastián E. Peyrott", "Auth0 Inc.", Version 0.11.0, 2016-2017, title: "3.2.2 Public and Private Claims".`

| field | long name       | description                                                                 | example                 |
|-------|-----------------|-----------------------------------------------------------------------------|-------------------------|
| `iss` | Issuer          | principal generate the `JWT`                                                | `account.Google.com`    |
| `sub` | Subject         | subject                                                                     | `jack1321342@gmail.com` |
| `aud` | Audience        | this is an identifier of the service which which this token generated for   | `mail.Google.com`       |
| `exp` | Expiration Time | expire date-time of this `JWT` token                                        |                         |
| `nbf` | Not Before      | date-time on which the `JWT` will start to be accepted for processing.      |                         |
| `iat` | Issued at       | creation date-time of this `JWT`                                            |                         |
| `jti` | `JWT` ID        | Case sensitive unique identifier of the token even among different issuers. |                         |

### 📌📌 JWT imza

bu kısım bu algoritma ile oluşturulur:

```java
String signatureOfJtw = base64(toHMACSHA256(urlBase64(headerJson) + "." + urlBase64(payloadJson), SECRET_KEY_OF_SERVER));

String jwt = urlBase64(headerJson) + "."
           + urlBase64(payloadJson) + "."
           + signatureOfJtw;
```

Dikkat edilirse; her kısım arasında nokta işareti vardır. Giden token URL-base-64 encoded olduğundan yazılımcı bu token'ı URL'den de sunucuya atabilir. Dikkat edilirse veri bütünlüğü sağlandığı için sunucuda session ihtiyacı kalkar. Tüm bilgiler token içerisinde saklanabilir.

JWT token'ı URL-base-64 encoded olduğundan; içeriği (JSON'lar) okunabilir ve client tarafından da değiştirilebilir. Fakat imza kısmındaki secret olmadığından (sadece server'da olduğundan), veri bütünlüğünü sağlayamaz ve token geçersiz sayılır.

Standartlarda olmasa da genelde JWT HTTP request'inin header kısmına şu şekilde saklanır:

> Authorization: Bearer JWT_TOKEN_BURADA

Bearer kelime anlamı: taşıyıcı.

## 📌 JWT token types

- access token:
  - isteği yaptığımızda kontrol edilen JWT token'ı.

- refresh token:
  - kullanımı opsiyoneldir.
  - bunun formatı da JWT'dir.
  - claim'ler, access token'ın claim'leri ile aynı olmak zorunda değildir.
  - access token yaratacak tüm bilgiler refresh token'da olmalıdır. Bu sayede refresh token'dan access token üretebilmek için DB'ye gitmememiz bize hız kazandıracaktır.

## 📌 refresh token'ın avantajları

Ek not: refresh token'lar sunucu tarafta tutulmaktadır. Tabi farklı data center'lar arasında dahi bu DB sync olmalıdır. bu durum token-based'in mantığını bozmaktadır. 

refresh token'ın 2 avantajı var:

- access token çalınma durumunda ve refresh token'ın çalınmaması durumunda, hacker sadece access token'ın süresi boyunca işlem yapabilir.

- Refresh token çalınırsa, kullanıcı sunucuya bildirir. Kullanıcıyı DB'de disable etmek verimsizdir. tekrar enable edince, hacker aynı token'la gelebilir. Bunun yerine çalınan veya kullanıcının tüm refresh token'larını iptal edip kullanıcıyı yeniden login yaparak yeni token vermek en iyisidir. Böylece kullanıcıyı hiç disable etmeden eski oturumu kapatıp yenisini açarız.

## 📌 refresh token ve access token expire time

case'e göre süreler değişir.

`access token`'ı yenilemek için istek atıldığında `refresh token`'ın kendisi yenilenmez. aynı kalır.

`refresh token` süresi biterse, mutlaka yeniden login gerekir.

kullanıcı hiç işlem yapmaz ise, maximum ne kadar süre login istenmeyecek ise, `refresh token` süresi bu olmalıdır. 

`access token` için şu soruyu kendimize soralım:
- Kullanıcının banlanması veya rolünün değişmesisisteme ne kadar hızlı yansımalı?

## 📌 CSRF token with JWT

`CSRF` token sunucu tarafta bilgi tutmayı gerektiriyor. `JWT` ise sunucuda bilgi tutmamak için tercih ediliyor. bu sebeple bu 2sini aynı sistemde kullanmak mantıksız. ama istersek 2sini aynı sistemde kullanabiliriz.

## 📌 JWT dezavantajlar

`JWT` içi açılıp okunabilir token'dır. fakat bunun tersi `opaque` (kelime anlamı: ışık geçirmeyen) token'dır.

- login olmuş user'ın role veya permission bilgileri `JWT` token'da olduğu için, login olmuş kullanıcının rolü veya permission'u değiştirilirse direk aktif edilememektedir.
- servise `JWT` ile istek yaptık. serviste giden istek, diğer sistemimiz içinde dahili olan microservice'lere yönlenmektedir. 10 servise gitti ve her biri arasında 3'er saniye kaybetti. 30 saniye sürdü. eğer 20inci saniyede token expire olursa, bir sonraki microservice isteği geri atacak çünkü `JWT` token artık invalid olacaktır.

## 📌 JWT web browser'da nerede saklanmalı

Bu sorunun cevabı uygulamamızın business'ına göre değişir:

- sadece access token mı var? yoksa refresh token da var mı?
- yeni sekme açıldığında yeni istek attırtmayı kabul ediyor muyuz (bu durum biraz yavaşlık yaratabilir ama ek güvenlik sağlayabilir)

Öncelikle refresh ve access token farklı kaynaklarda saklanmalıdır ki ek güvenlik sağlayalım. var olan olası storage'lerimiz:

- cookie
- JS (başka sekmedeki JS, diğer sekmedeki JS değerini okuyamaz)
- local storage (otomatik silinmez)
- session storage (sekme bazlı silinir)

Bu konu için güzel bir kaynak: <https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html#token-storage-on-client-side>

### 📌📌 Access token nerde saklanmalı?

- Access token sadece ilgili sekmeden erişilmesi isteniyor ise:
  
  - session-storage
  
  veya
  
  - JS closures with private variable'da.

    ```java
    // this is pseudo code.

    class JWTUtil {

        // not accessible via other JS classes.
        private String token;

        public setToken(newToken){
          token = newToken;
        }

        public sendHttpRequest(payload){
          httpClient.post(token, payload);
        }
    }
    ```

- Access token tüm sekmelerden ve tarayıcı restart'ı sonrası erişilecek ise; local storage'de tutulmalı.

### 📌📌 Local storage ve session storage XSS açığının riski

XSS tarafında bir güvenlik açığı olursa, hacker Local ve session storage okuyabilir. Bundan korunmak için;

### 📌📌 Önlem 1 (Bearer prefix yöntemi)

Token'ları "Bearer" prefix'i ile header'da sunucuya yollarız. Böylece tarayıcı tarafından otomatik yollanan istek yaratılırsa, "Bearer" prefix'ini hiçbir web tarayıcısı otomatik eklemediği için, isteklerde token doğru gitmeyecektir.

### 📌📌 Önlem 2 (fingerprint)

"Random ID önlemi" başlığındaki çözüm uygulanmalıdır.

### 📌📌 refresh token nerede saklanmalı

en katı kurallarla (HTTPS secure only, HTTP Only, same site gibi) cookie'de saklanmalıdır. Cookie'nin path'i, refresh token'ın endpoint'i (örnek /resource-server) olmalıdır. Çünkü access token, her isteğe eklenecekken, refresh-token sadece refresh işleminde gerekmektedir.
  
refresh-token'dan access token üreten HTTP request'imiz sadece POST olmalı. çünkü:

temelde 2 şekilde CSRF atak olabilir. Her durumu inceleyelim:

- Eğer auto medya loading olursa:
  
  server'a GET isteği atılır.

  auth server API'si, POST beklediği için, hacker'ın GET isteği attırması bir şey ifade etmeyecek.

- Eğer user tıklayıp form submit ettirilmesi başarılırsa:
  
  server'a POST isteği atılır.

  submit işlemi sonrası JS tarafı (ilgili sekme) response'u okuyamaz. çünkü sekme artık farklı origin'de olacak.

## 📌 Random ID önlemi

Bazı makalelerde, bu yöntemde anlatılırken, üretilen random ID'ye "fingerprint" denildiği oluyor.

Opsiyonel olarak bu yöntemde kullanılabilir. Aşağıdaki komple yöntem hem refresh hem de access token için ayrı ayrı uygulanabilir.

authentication sırasında backend bir random UUID oluşturacak. bu UUID'nin SHA256-hash'sı alınıp JWT token'ın içine gömülecek.

Aynı zamanda front'e header'da (cookie olarak) açık şekilde şu özelliklerle FE'ye yollanacak:

- secure: true
- http-only: true
- same-site: strict veya lax
- max-age: jwt-token süresi kadar
- path: our_domain.com (access token ile istek yapacağımız tüm URL'lerin base'i)

Artık her backend'e gelen istekte cookie'den gelen bu değer ile JWT token'larda bu değerler karşılaştırılacak. eğer birbirinden farklı ise, kullanıcı hack'lenmiştir.

## 📌 Ek önlem (domain kontrolü)

Token oluştururken backend bu token ile hangi URL'lere istek atabileceğimizi de token içine yazabiliriz. Bu şekilde her web servisi JWT'yi açtığında bu servise yetkisi var mı diye kontrol edebilir.

## 📌 Ek önlem (JWT içindeki data)

token'daki expire-time gibi variable'ların hepsi validate edilmeli.

JWT refresh ve access içinde kullanmadığımız hiçbir veri tutulmamalı. ihtiyaca göre eklenmeli. olası bir hack'lenme durumunda karşı tarafa az bilgi alması daha iyi olacaktır.

### 📌📌 Genel öneriler

- access ve refresh token'ın sürelerini kısa tutmak.
- server şifrelenmiş token'ı açıp içindeki bilgileri her istekte kontrol etmek:
  - en son kullanma tarihi
  - isteğin yapıldığı domain
- `Content Security Policy (⟷ CSP)` ayarlarımızı en katı şekilde tutmak.
- CORS işlemlerinde en katı kuralları uygulamak.
- ve tabi, her zamanki gibi; tüm bu ve diğer süreçlerde genel güvenlik standartlarına uymak (SSL ile haberleşme gibi)
