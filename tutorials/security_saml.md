# SECURITY SAML

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

## 📌 saml version history

`OASIS` Standards:

- `SAML` `1.0` - year 2002
- `SAML` `1.1` - year 2003 - minor changes.
- `SAML` `2.0` - year 2005 - incompatible with older versions.

`The Liberty Alliance` contributed its `Identity Federation Framework (⟷ ID-FF)`, a fork of `OASIS`:

- `ID-FF` `1.1` - year 2003
- `ID-FF` `1.2` - year 2003 (`SAML` `2.0` is based on this, but they have critical changes and they are incompatible.)

## 📌 saml 2.0

`saml` `2.0` standartları şunlardan oluşuyor:

- `Assertions`

  `XML` formatı.

- `protocols`

  request response mesaj tipleri ve kuralları.

- `bindings`

  `XML`'in `HTTP` üzerinde nasıl taşınacağı. örnek: `HTTP` `POST` olmalı, `SOAP` olmalı gibi.

- `Profiles`

  yukarıdaki tüm standartların birleştirilip bir akış halinde sunulması. Birçok farklı `profile` var. bunlardan birini seçmek zorundayız. en sık kullanılan `profil` adı: `Web browser SSO profile`

`saml` sadece `Authentication` protocol'üdür. `Authentication` yapıldığında, imzalı bir token dönülür. Bu token içinde role (permission) yazabilir. fakat bu alanlar tamamen developer'ın custom alanlarıdır. standartta bunlardan hiç bahsedilmez. bu sebeple `saml` `2.0`, resmi olarak `authorization` protocol'ü değildir.