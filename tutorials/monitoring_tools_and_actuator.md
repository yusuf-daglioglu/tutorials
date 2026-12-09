# MONITORING TOOLS AND ACTUATORS

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII

## 📌 Log standartları

- `OpenTelemetry Protocol (⟷ OTLP)`

  SABİT ALANLAR: VAR

  OPSİYONEL ALANLAR: VAR

  NETWORK'TEN NASIL İLETİLECEĞİNE: KARIŞIR (`gRPC` veya `HTTP` zorunludur)

  PRINT FORMATINA: KARIŞMAZ

- `Extended Log File (⟷ ELF)`

  log dosyasının ilk satırında, her satırın ne anlama geldiği yazıyor.

  SABİT ALANLAR: VAR

  OPSİYONEL ALANLAR: VAR

  NETWORK'TEN NASIL İLETİLECEĞİNE: KARIŞMAZ

  PRINT FORMATINA: KARIŞIR

- `Common Log Format (⟷ CLF)`

  web server'ların access log'ları için uygundur.

  SABİT ALANLAR: VAR

  OPSİYONEL ALANLAR: YOK

  NETWORK'TEN NASIL İLETİLECEĞİNE: KARIŞMAZ

  PRINT FORMATINA: KARIŞIR

- `Combined Log Format`

  `CLF` ile aynı sadece ek olarak 2 field daha alıyor.

- `syslog`

  detayları başka başlıkta anlatıldı.

  network'ten nasıl yollanacağı ve format farklı `RFC`'lerde yayımlanmıştır.

Bazı log formatları: https://docs.lnav.org/en/v0.13.1/formats.html#log-formats

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 spring-boot Actuator

`Actuator` kelime anlamı: 1. işletici, çalıştırıcı 2. uyarıcı

`Spring`'e `dependency` olarak eklendiğinde, o `Spring` uygulaması içerisinde `REST` `endpoint`'leri açıyor ve bu `endpoint`'ler üzerinden `health check`, disk usage, heap dump gibi bilgiler dışarıya veriyor.

`http://localhost:8080/actuator` `URL`'si bize `Actuator`'ın açtığı tüm metric gruplarının `URL` listesini döner. Liste aşağıdaki gibidir. Her `URL`, kendi içerisinde istediği bilgileri dışarıya açabilir. Bazı temel örnekler:

- `http://localhost:8080/actuator/metrics`

  - current thread count
  - current memory usage
  - system update
  - all `Java` classes and package names

- `http://localhost:8080/actuator/beans`

  all `Spring beans`
  
- `http://localhost:8080/actuator/env`

  all environment variables (her prop `app.yaml`, `bootstrap yaml`, `K8s`'ten mi gelip gelmediği detayı ile birlikte yazıyor)

- `http://localhost:8080/actuator/info`

  information about `spring-boot`

- `http://localhost:8080/actuator/trace`

  all `REST` `endpoints`

Örneğin; `K8s Java client`; `Pod` (`container`) name, `namespace` gibi bilgileri `/actuator/info` `path`'inden döndürüyor. `K8s` isterse farklı bir URL'den bunları sunabilirdi. ama "`K8s Java client`" geliştiricileri bu `URL`'den döndürecek şekilde geliştirme yapmış (standart olması açısından).

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Dynatrace

`APM` ve `profiling` sunuyor.

Server tarafında `Web UI`, `DB`, backend bir arada.

## 📌 Dynatrace OneAgent

her `OS` için ayrı binary sunuluyor. Bu yazılım `OS`'ten bilgileri toplayıp server'a yolluyor.

admin yetkisi ile çalışır. çünkü, örneğin, `Java` processlerini otomatik yakalar ve kendini startup'larında inject eder.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Grafana

- herhangi bir kaynaktan verileri çekerek, bunları kendisinin sunduğu web arayüzünden visualize eden bir yazılımdır. Topladığı data'ları anlık olarak gösterir. Anlık olarak data'ları çektiği için kendi `DB`'i yoktur.

- `Grafana` herhangi bir veriyi çekebilir. Verinin tipine (modeline, formatına bakmaz).

- `Grafana` sadece şu zamanlarda kaynaklardan data okur:
  - manuel query çalıştırdığımızda gider ve o `data source`'tan bilgiyi alır.
  - dashboard'lar arkada query çalıştırır. ne sıklıkla query'nin execute edileceği, yine dashboard'un config'inden ayarlanır.

- `Query Editor`, `Web UI`'daki `explore` sekmesindeki query oluşturmamıza yarayan, autocomplete seçenekleri sunan `HTML` component'lerdir.

  `Query editor` her `data source` için karşı tarafın kendi native dilini kullanır.

  Örneğin; `PostgreSQL`'den data çekmek için `SQL` kullanır.

  ```text
  SELECT hostname FROM host  WHERE region IN($region)
  ```

  Bu sebeple `query editor`, `data source` değiştirildiğinde (seçildiğinde) çok farklı bir component halini alabilir.

  `Garafa` karşıdan data çekmeyi kolaylaştırmak için şunları yapabilir:
  - Hangi dil olursa olsun (connector'den bağımsız) template variable'ları sunuyor.
  - Dil bazlı (connector spesifik) (örneğin sadece `PostgreSQL` için) macro (built-in helper) sunabilir.

  Bu sebeple bazı query'ler native görünmeyebilir.

- `Grafana` kendi configurasyon'larını (aşağıdaki liste) kaydetmek için `RDBMS` (default'ta `SQLite`) kullanır:
  - user list to login `Grafana` `Web UI`
  - `data source` connection info (like `ip`, `port`, username, password)
  - user generated dashboards

### 📌📌 Prometheus

data okur ve bu datayı başka yere yollar ve/veya kendi DB'sine kaydeder.

`Prometheus` her türlü data'yı çekebilir. Data'nın içeriğine karışmaz ama çekeceği data kendi belirlediği syntax'ta olmalıdır. Okuyacağu data kendi beklediği formatta değilse, `Prometheus` içindeki connector data'yı çektiğinde convert edebilir.

### 📌📌 Prometheus support formats

`Prometheus`'un pull edeceği data, aşağıdaki formatlardan biri olmalıdır.

- `Prometheus Text format (⟷ Prometheus Client Data Exposition Format)`

- `OpenMetrics`

  Hem `protobuf`, hemde saf `string` destekliyor.

  `Prometheus Text format`'a aşırı benziyor. fakat `OpenMetrics` daha modern ve gelişmiş.

- `Prometheus Protobuf Format`

### 📌📌 Prometheus Text format

```text
# HELP ABC description for ABC
# TYPE ABC counter
# any other comment here
metric_name_1{label_1="label_value_1",label_2="label_value_2"} value 123456789
```

- yukarıdaki formatta en sağdaki değer timestamp. bu opsiyoneldir. eğer bu değer yok ise, server bu değeri kendi set etmelidir.

- value değeri sayılsal olmalıdır.

- `HELP` ve `TYPE` ile başlayan yorum satırları standart.

- yukarıdaki formatta `counter`, `ABC` metric'inin tipidir. bazı alternatifler: `summary`, `histogram`.

örnek gerçek çıktı:

```text
# HELP http_requests_total stats for http requests
# TYPE http_requests_total counter
http_requests_total{status="200",env="prod"} 150
http_requests_total{status="500",env="prod"} 2
```

Örneğin; `string` kısımların içinde hiç boşluk olmamalı. Bu gibi kurallar da olduğundan, herhangi bir data'yı `Prometheus`'a yollayamayız.

Bu değerler topluca storage tarafında fiziksel olarak böyle tutuluyor:

- `object storage`

  - block. time range. örnek: 2 hours. (burası `S3`'te bir dizin)

    - `index.json` dosyası: `series` = `metric_name` + `labels`. örnek: `http_requests_total{status="200",env="prod"}`

    - chunks
      - chunk
        - timestamp + value
        - timestamp + value
      - chunk
        - timestamp + value
        - timestamp + value

`series`'ler tamamen index'leniyor. Diğer data index'lenmiyor.

`mimir` yazılımı, `OTel` `metric`'lerini `time series` `DB`'ye kaydederken, aşırı benzer şekilde kaydeder.

`OTel` `metric`'lerinin örneği `monitoring_tools_and_actuator_request_examples.md` dosyasında anlatılıyor.

| example real value                                 | `OTel`        | `Prometheus`                         | `mimir`                                  | `beyla`       |
|----------------------------------------------------|---------------|--------------------------------------|------------------------------------------|---------------|
| `http_requests_total`                              | `metric` name | `metric` name                        | `metric` name bir `label` olarak tutulur | `metric` name |
| `status`                                           | attribute     | `label`                              | `label`                                  | attribute     |
| `http_requests_total{status="200",env="prod"} 150` | `data point`  | sample                               | sample                                   | `data point`  |
| `http_requests_total{status="200",env="prod"}`     | `series`      | `metric_name` + `label` kombinasyonu | `series`                                 | `series`      |
| `job=user-service, instance=user-service-8`        | `resource`    | not-1                                | `target_info` özel serisinde saklanır.   | `resource`    |

not-1: `Prometheus` payload'ında resource alanı yok. Bu alan `Prometheus`'un ayarlarında manuel olarak admin tarafndan girilir. `target` olarak isimlendirlir. 2 `label` birlikte: job + instance.

### 📌📌 exemplar

bu sadece trace id sürecini için kullanılan bir terim. trace id normal `label` gibi tutulamaz çünkü her `label` değilişiminde, metric'ler ayrı bir seride tutulur. trace id sürekli değiştiği için her trace id için ayrı seri tutulursa seri tutmanın bir mantığı kalmaz.

bu sebeple özel bir alan ayazılır. `Prometheus Text format`'ta:

```text
# HELP http_requests_total stats for http requests
# TYPE http_requests_total counter
http_requests_total{status="200",env="prod"} 150 # {trace_id="abc123"} 1690000000
http_requests_total{status="500",env="prod"} 2 # {trace_id="def456"} 1690000001
```

`OpenMetrics`'te de aşırı benzer format var.

### 📌📌 exporter

`Prometheus` dünyasında `exporter`; okuduğu data'yı `Prometheus`'un anlayacağı formata çeviren yazılımdır.

## 📌 Comparison of monitoring tools

| name            | Metric | Trace | Log | `Web UI`        | `profiling` | `Web UI` `APM` | `DB`                              | supported protocols                                   |
|-----------------|--------|-------|-----|-----------------|-------------|----------------|-----------------------------------|-------------------------------------------------------|
| `Pyroscope`     | yes    | yes   | no  | advanced        | yes         | no             | yes. data is distributed.         | `OTLP`, it's own format                               |
| `Mimir`         | yes    | no    | no  | no              | no          | no             | yes. data is distributed.         | `OTLP`                                                |
| `Prometheus`    | yes    | no    | no  | yes but simple. | no          | no             | yes. data can not be distributed. | `OTLP`, `OpenMetrics`, `Prometheus Exposition Format` |
| `Grafana Tempo` | no     | yes   | no  | no              | no          | no             | yes.                              | `OTLP`, `Jaeger`, `Zipkin`                            |
| `Zipkin`        | no     | yes   | no  | yes but simple. | no          | no             | yes. any `DB`.                    | `Zipkin`                                              |
| `Dynatrace`     | yes    | yes   | yes | advanced        | yes         | yes            | yes.                              | `OTLP`, it's own proprietary                          |
| `Signoz`        | yes    | yes   | yes | advanced        | no          | yes            | yes.                              | `OTLP`, `Jaeger`, `Zipkin`                            |
| `Jaeger`        | no     | yes   | no  | yes             | no          | no             | yes.                              | `OTLP`, `Jaeger`, `Zipkin`                            |
| `Splunk`        | yes    | yes   | yes | yes             | yes         | yes            | yes.                              | `HTTP Event Collector (⟷ HEC)`                        |

on-prem kurulan `Dynatrace` (ismi `Dynatrace Managed`), `OTLP` desteklemiyor. Önüne ayrı bir binary olan `Dynatrace ActiveGate` kullanmak şart. Fakat `Dynatrace` kendi bulut serverlarında `OTLP`'yi direk destekliyor.

`Pyroscope`, has also UI plugin for `Grafana`.

`Signalfx`, monitoring yazılımı. `Splunk` firması tarafından satın alındı ve `Splunk`'ın monitorng sunan ürünün içine gömüldü.

## 📌 Pushgateway

tool'un özel ismidir.

`Prometheus` sadece pull mantığında çalışır. yani data'yı gidip bir `API`'den okur. Ama agent'ların push yapmsı zorunlu olan durumlarda (örneğin; sürekli çalışmayan batch uygulamaları gibi) araya `Pushgateway` isimli yazılım konulur. agent'lar `Pushgateway`'e data insert eder, `Prometheus` `Pushgateway`'den data'yı pull eder.

## 📌 Genel terminoloji

### 📌📌 Alert manager

`Alert manager` genelde alert bilgisini hazır alır ve email atan görevindeki modüldür. şunları da sunabilir:
- Deduplication: aynı alert'i tekrar tekrar göndermez
- Grouping: benzer alert'leri tek bildirimde birleştirir
- Routing: label'a göre doğru ekibe/kanala yönlendirir
- Silence: belirli alert'leri geçici olarak susturur
- Inhibition: üst seviye alert varken alt seviyedekileri bastırır
- Mute timings: belirli saatlerde bildirim göndermez
- Repeat interval: çözülmeyen alert'i belli aralıkla hatırlatır
- Templating: mesaj içeriğini şablonla biçimlendirir
- Entegrasyonlar: Mail, sending instant chat messages, Webhook gibi.
- high availability: cluster modunda yedekli çalışır

### 📌📌 rule manager

`Rule manager`, sürekli scheduler job (query) çalıştırır. eğer koşullara uyarsa `alert manager`'a mesaj atar.

`Rule manager`'lar, `alert manager`'a veya direk email atma özelliği sunabilirler. bu işleme `alerting` denir. `alerting` yapıldığı, `alert manager` gibi feature'ler sunduğu anlamına gelmez veya kısmen `alert manager`'ın özelliklerini de sunabilir.

## 📌 piyasadaki bazı rule manager ve Alert manager yazılımları

Aşağıdaki listede her binary ayrı parent'a sahip. Farklı satırda olan modüller, aynı binary altında olsalar dahi, kendi aralarında `API` ile haberleşiyorlar.

- `Grafana`
  - web `UI` with alert features
  - alert manager (`prometheus` `Alertmanager`'ın özel bir forkunu kullanıyorlar)
  - `Rule manager` (module name: `ruler`)

  Notlar:
  - `grafana` `alert manager` ve `grafana` `Rule manager` tamamen bağımsız modüller. `db`'de farklı tablolara yazıp okuyorlar. aralarında `API` ile haberleşiyorlar.
  - `grafana` web `UI`, `prometus` `api`'si ile uyumlu tüm `Rule manager`'ları read-only gösterebiliyor. çünkü `prometheus` `api`'si sadece `api`'den read seçeneği sunuyor.
  - `grafana` web `UI`, kendisinin `API` standartına uyan tüm `Rule manager`'ları editleyebilmemizi sağlıyor. bunlar:
    - `grafana` `Rule manager`
    - `mimir` `Rule manager`
    - `Loki` `Rule manager`

- `Mimir`
  - `mimir` `Rule manager` (module name: `ruler`)
  - `mimir` `alert manager` (`prometheus` `Alertmanager`'ın özel bir forkunu kullanıyorlar)

  Notlar:
  - Tüm `Grafana` firmasının `rule manager`'lı ürünleri (`Loki`, `Mimir`, `grafana`) ve `Prometheus` `rule manager`, `alert manager` olarak şu 2'sine gidebilir:
    - `mimir` `alert manager`
    - `Prometheus` `Alertmanager`
  - `Grafana` `alert manager` sadece kendi `Rule manager`'ı tarafından kullanılabilir. Ama `Grafana` `Rule manager` isterse, `mimir` `alert manager` veya `Prometheus` `Alertmanager`'a gidebilir.

- `Loki`
  - `Loki` `Rule manager` (module name: `ruler`)
  - `Loki` `alert manager` modülü barındırmıyor

- `Tempo`
  - `Rule manager` modülü barındırmıyor (module name: `ruler`)
  - `alert manager` modülü barındırmıyor

- `Prometheus`
  - `Rule manager`

- `Prometheus` `Alertmanager` (birleşik yazılıyor. özel isim.)

- `SCOM (⟷ System Center - Operations Manager)` (company: `Microsoft`)
  - `Rule manager` & `alert manager`

- `Dynatrace`
  - `Rule manager` & `alert manager`

- `Splunk Observability`
  - `Rule manager` & `alert manager`

- `Azure` `Monitor Alerts` (only cloud based service)
  - `Rule manager` & `alert manager`

- `AWS` `CloudWatch Alarms` (only cloud based service)
  - `Rule manager` & `alert manager`

- `Elasticsearch`
  - `watcher` (`Rule manager`)
  - `alert manager` modülü barındırmıyor

- `Kibana`
  - `Rule manager` & `alert manager`

- `Kibana`
  - `Rule manager` & `alert manager`

- `Operations Bridge Manager (⟷ OBM)` (company: `OpenText`)
  - `Rule manager` & `alert manager`

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 mimir ayaları

`mimir`'in server ayarlarında şu var:

```yaml
memberlist:
  advertise_addr: 192.168.1.13
  cluster_label: my_cluster
  join_members:
  - 192.168.1.10
  - 192.168.1.11
  - 192.168.1.12
```

`join_members` aynı cluster'daki diğer server'ların (node'ların) `IP`'leri.

her server node'u, aynı cluster'da olup olmadığını `cluster_label`'dan anlıyor. `cluster_label` sadece ekstra validation için koyulmuş bir field. olmasa da yine cluster yapsı çalışır. çünkü zaten sadece aynı cluster'dakiler `join_members`'da olmalı.

bir node diğer node'lara kendini tanıtırken `advertise_addr` yazna bilgiyi yollar. çünkü karşı node, gelen `TCP` request'indeki `IP`'ye bakamaz. Network ayarları gereği `TCP`'den görünen `IP`, bi aracının (örnek `load balancer`'ın) olabilir.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Micrometer

`JVM` uygulamaları için facade kütüphanesidir. Bu kütüphane `JVM` based uygulamamız dışarı `Spring-Actuator` gibi bilgi vermektedir. `Spring-Actuator` bilgileri dışarı açarken belli bir formatta (standartta) sunmaz. oysa `Micrometer` birçok `monitoring tool`'a destek verecek şekilde bunları dışarı açar.

`Micrometer`'ın support ettiği `monitoring tool`'lar:

- `Dynatrace` (Proprietary format)
- `OTLP`
- ve dahası

`Micrometer`, `JVM` uygulamalarında `Spring-Actuator` ile de entegreli çalışabilir. eğer istenirse `Spring-Actuator`'sız, saf `Java` projesinde de çalışabilir.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 application performance monitoring (⟷ APM)

uygulamanın dışarıdan performansı ve hata oranlarını görebilmemizi sağlar.

örnekler:

- payment-service son 5 dakikada %10 error rate
- DB timeout artmış

## 📌 profiling

uygulamanın içindeki her türlü detayları görebilmemizi sağlar. Nerdeyse debug seviyesindedir.

örnekler:

- fonksiyon ve sınıf bazında bellek ve `CPU` kullanımı
- thread beklemelerini görebilme
- `Java` `Garbage collector` çalışma zamanlarını

## 📌 3 pillars of observability (⟷ core observability pillars)

`monitoring` terimi, `IT` sektöründe `Observability` olarak kullanılıyor.

- `metric`

- `log`

  - `event`: özel bir `log` türevidir. parseable `log` diyebiliriz. template'ten oluşturulan `log`'dur.
  
    1 adet örnek bir `event`: 
  
    `LOG PAYMENT_FINISHED, 10$, SUCCESS`

    Bakıldığında `metric` ile çok benzerdir. fark şu: `metric` data'sının, istatistik tutma amaçlı olduğunu bilen server bunu ona göre handle edip index'leme gibi optimizasyonlar yapabiliyor. örnekler:
    - `metric`'in numeric olması bile zorunlu. ona göre `DB`'de otomatik optimize ediliyor.
    - `metric`'te sadece delta bilgisi yollanabiliyor.

- `trace`
  
  `span` terimi bu kategorinin altındadır.

  bu başlangıç ve bitişi olan bir event için kullanılır. örneğin `DB`'ye gitmesi ve response'un gelmesi için ayrı ayrı `span` atılır.

  `trace` ise, birden fazla `span` grubunun ortak ID'sidir.

`profiling` data'sını `DB`'de saklamak istersek, yukarıdaki 3 model ile alakası yoktur. `profiling` bambaşka bir data tipidir.

`APM` data'sını `DB`'de `metric` ve `trace` data'sını ilişkilendirerek tutabiliriz. Yani `UI` tarafının `metric` ve `trace` data'sını ilişkilendirerek araması ve gösterebilmesi yeterlidir.

## 📌 pprof

`profiling` bilgilerini tutan dosya formatıdır.

bu dosya `pprof` uzantısı ile diskte saklanır.

açık kaynaklıdır.

dosya içerisindeki bilgiler `protobuf` ile serialize edilir.

Bu format birçok programlama dilini destekliyor (dilden bağımsız).

## 📌 JFR (⟷ Java Flight Recorder)

`profiling` bilgilerini tutan dosya formatıdır.

sadece `Java` için geliştirilmiş format.

## 📌 OTEL profiling

henüz stable değil (yıl 2026).

aynı diğer `OTEL` `signal`'leri gibi, mesaj ile server tarafa client'tan yollanır. Giden mesajlar, yine `OTEL` standartları gibi `resource` ve `scope` gibi field'ları ile wrap edilerek yollanır.

Wrap edilen bu `profiling` data'sının modeli (`JSON`'daki field isimleri) `pprof` ile aşırı benzerdir.

## 📌 Bazı UI component'leri

### 📌📌 Flame graph

alev şeklindedir. her fonksiyonun ne kadar çalıştığı gösteriyor. alevlerin ucuna gittikte, `stack trace`'deki son çağrılan fonksiyonları görürürüz.

### 📌📌 Top N (hot paths)

belli aralıktaki en pahalı endpoint veya fonksiyon listesi.

### 📌📌 Waterfall (trace timeline)

sadece trace için kullanılır. Her span bir çubuktur. Bir sonraki span'a paralel'den yönlendiği zaman, ilgili çubuğun aşağısına başka çubuk gelir.

### 📌📌 Heatmap

1 `Heatmap`, sadece 1 fonksiyone, endpoint veya label ile gruplanmış endpoint'ler için hazırlanmış olabilir.

Tablodur. X ekseni zaman aralıklarını gösterir: 10:00, 10:15 gibi. Y ekseni ise, geçikme sürelerini gösteririr. Her hücre ise o zaman aralığında, ne kadar hızlı dönüş yapan request sayısı gösterir.

### 📌📌 SLI (⟷ Service Level Indicator)

Sistemin ölçülen performans metric'leridir. örnekler:

- error rate %2
- %90 istek 3 saniyenin altında hızlıca cevaplandı.

### 📌📌 KPI (⟷ Key Performance Indicator)

İş hedefleri başarı göstergeleri. Daha çok business hedeflerini temel alır. örnekler:

- müşteri memnuniyeti %90
- payment service uptime %99

### 📌📌 Abdex (⟷ Application Performance Index)

Kullanıcı deneyimini 0 ile 1 arasında bir skor ile göstermek.

bazı varyasyonları olsada asıl formülü:

```
Abdex = ( Satisfied + 0,5 * tolerating ) / total
```

örnek:

- 200 ms önceden şirket çinde belirlediğimiz memnuniyet treshold'u. bundan daha yavaş veren servislerin memnuniyetsizlik yarattığı kabul edilir.
- 100 adet istek örneği alınır:
  - 70 istek, 200ms'nin altında (Satisfied)
  - 20 istek, 200ms'nin biraz üstünde (tolerating)
  - 10 istek, 200ms'nin çok üstünde (frustrated)

```
Abdex = ( Satisfied + 0,5 * tolerating ) / total = ( 70 + 0,5 * 20 ) / 100 = 0.8
```

Sonuç 1 ise, mükemmel müşteri deneyimi anlamına gelir. Bu sayı düştükçe daha kötü deneyim olmuş olur.

## 📌 Percentile-based Monitoring (⟷ Yüzdelik Tabanlı İzleme)

Belli zaman aralığındaki tüm isteklerin reponse time'ı alınır.

UI'da şöyle bir şey okuyabiliriz:

- P50 = 60ms
- P95 = 200ms
- P99 = 400ms

Bu şu demek:

- client'ların %50'si 60ms'den aşağıda bir sürede cevap aldı.
- client'ların %95'i 200ms'den aşağıda bir sürede cevap aldı.
- client'ların %99'si 400ms'den aşağıda bir sürede cevap aldı.

## 📌 Synthetic monitoring

`Synthetic` kelime anlamı: `sentetik` (yapay).

otomasyon test user'ları ile yapılan testlerdeki `APM`'dir.

## 📌 RUM (⟷ Real User Monitoring)

Gerçek kullanıcıların uygulamanı tarayıcıda veya mobilde kullanırken yaşadığı deneyimi ölçer.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 eBPF (⟷ extended BPF)

`Linux`'un (`API` aracılığı ile kullanılabilen) sunduğu bir mekanizmadır.

`Linux`'ta run edilen yazılım user seviyesinde çalışıp `eBPF` `API`'lerini çağırabilir. Ama bu process'in ekstra yetki alması şarttır.

`Linux`'ta run edilen yazılım, `Linux` modülü olmak zorunda değildir.

`Linux`'ta run edilen yazılım, runtime'da `OS`'un event'lerine hook'lar ekler. Bu hook'lar `OS`'un event'lerinde devreye girer. Mesela, herhangi bir yazılım `TCP`'den bir şey okuduğunda veya attığında, hook'ta istediğimiz kodu çalıştırabilmemizi sağlar.

Bu inject edilen hook'lar, `API`'yi kullanan process kapatıldığında yok olurlar. Yani kalıcı hook'lar değildir. Böylece `kernel`'da kalıcı etki yaratmazlar ve fiziksel olarak `kernel` dosyalarında değişiklik olmaz.

## 📌 Beyla

`eBPF` `API`'sini kullanarak `OS`'tan bilgi toplayan yazılımdır. topladığı bilgileri `OTel` ile  monitoring tool'a yollar.

sadece metric ve trace bilgilerini toplar.

## 📌 Berkeley Packet Filter (⟷ BPF ⟷ BSD Packet Filter ⟷ classic BPF ⟷ cBPF)
Cross platform, (`API` aracılığı ile kullanılabilen) bir mekanizmadır.

`eBPF`'ye göre daha basit ve eskidir. `cBPF` sadece network event'leri için hook yapısı sunar.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 OpenTracing vs OpenCensus vs OpenTelemetry (⟷ OTel)

`OpenTracing` ve `OpenCensus` projeleri, `OpenTelemetry` isimli projede birleşti.

`OpenTelemetry` projesi tüm bunları içeriyor:

### 📌📌 OTLP

`IT` dünyasında bunlara genel olarak `export protocol (⟷ telemetry protocol)` deniyor.

aşağıdaki bilgilerinin monitoring tool'a nasıl yollanacağı (network protocol):

- `trace`

  `span` aslında buna denk geliyor.

- `log`

- `metric`

- `profile`

#### 📌📌📌 example request body JSON

https://github.com/open-telemetry/opentelemetry-proto/tree/main/examples

Example Log request from above link:

```json
{
  "resourceLogs": [
    {
      "resource": {
        "attributes": [
          {
            "key": "service.name",
            "value": {
              "stringValue": "my.service"
            }
          }
        ]
      },
      "scopeLogs": [
        {
          "scope": {
            "name": "my.library",
            "version": "1.0.0",
            "attributes": [
              {
                "key": "my.scope.attribute",
                "value": {
                  "stringValue": "some scope attribute"
                }
              }
            ]
          },
          "logRecords": [
            {
              "timeUnixNano": "1544712660300000000",
              "observedTimeUnixNano": "1544712660300000000",
              "severityNumber": 10,
              "severityText": "Information",
              "traceId": "5B8EFFF798038103D269B633813FC60C",
              "spanId": "EEE19B7EC3C1B174",
              "body": {
                "stringValue": "Example log record"
              },
              "attributes": [
                {
                  "key": "string.attribute",
                  "value": {
                    "stringValue": "some string"
                  }
                },
                {
                  "key": "map.attribute",
                  "value": {
                    "kvlistValue": {
                      "values": [
                        {
                          "key": "some.map.key",
                          "value": {
                            "stringValue": "some value"
                          }
                        }
                      ]
                    }
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

`JSON`'da görüldüğü gibi birden fazla log aynı request'te de yollanabiliyor. Bu tamamen client tarafa kalmış. Client isterse batch mantığında çalışabiliyor yani.

`JSON`'daki bazı field'lar zorunlu veya opsiyonel veya tamamen custom olabilir. her `OTel` mesajında şu şekilde bir `JSON` ağacı vardır:


- `Resource`. mesajın bilgisinin hangi kaynağa ait olduğu (`pod`, `user-service` `java` app)

  - `Scope`. mesajı oluşturan kaynak (enstümental library) (1 `resource` altında birden fazla `scope` olabilir. `Spring Web`, `JDBC` ayrı ayrı `scope` olabilir.)

    - `Signal`. aslında iletilmek istenen data'nın kendisi (`metric`, `log`, `trace`) (1 `resource` altında birdren fazla `signal` olabilir.)

### 📌📌 trace context propagation format (⟷ propagation format)

her servis sadece monitroing tool'una değil, aynı zamanda iş akışını devrettiği servise de mesaj atıyor. böylece `trace-id`'yi, `parent-id`'yi, işlemi devam ettirecek servis bilsin. buradaki mesajın formatıda bir standart olmalı. bu bilgiler her zaman header'da gider.

Piyasadaki `trace context propagation format` alternatifleri:

- `B3 propagation`

  `HTTP` `header`'da `X-B3-` ile başlayan `string`'lerdir.

  `Zipkin`, `Spring Cloud Sleuth`, bunu kullanır. Bu formatı ilk `Zipkin` ortaya attığı için `Zipkin B3` diye piyasada adlandırılabiliyor.

  `Spring Cloud Sleuth` daha sonrasında `W3C Trace Context`'e geçti.

- `W3C Trace Context`

  `OpenTelemetry` ve `Dynatrace` bunu kullanır.

- `jaeger propagation`

  `jaeger` isimli monitoring tool'u tarafından öneriliyor.

## 📌 OTel gloassary

`signal` aşağıdaki hepsine verilen genel bir isim:

- `trace`
- `log`
- `metric`
- `baggage`
  - tüm akışta tüm servisler arasında taşınan key value data. distributed context gibi düşünülebilir.
  - `HTTP` ve `GRPC` isteklerinde header'da `baggage` olarak yollanır.
  - bu bilgi monitoring tool'a export edilmek zorunda değildir (hatta default'ta export edilmez).

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Elastic Observability

`Elastic` firmasının sunduğu, `APM` için sunduğu tüm hizmetlere verilen genel isim:

- `ElasticSearch` data tiers (`ElasticSearch` core feature)

  Her tier ayrı fiziksel alanlarda tutulabilmesini sağlıyor. Örneğin sık kullanılan index'ler (hot tier) SSD'de, az kullanılanlar (cold tier) bulut sistemlerde depolanabilmesi ayarlanabiliyor.

- `ECS (⟷ Elastic Commons Schema)`

  `APM` datasını `DB`'de tutarkenki `DB` şema (tablo ve sutun isimleri, hangi sutun hangi bilgiyi tutuyor) standartı.

- `Kibana` `APM` datasını daha verimli şekilde sunabilmek için özel bir menüsü var (özel dashboard'lar içeriyor).

- `Kibana` Alerting (core feature of `Kibana`)

- `Fleet`, `Kibana`'nın bir core feature'sinin ismi. Bunun sayesinde `Kibana` arayüzünden `Elastic Agent`'ların configurasyonlarını uzaktan yönetebiliyor. `Elastic Agent`'lar `filebeat` alternatifidir ve tüm `beats`'lerin özelliklerini içerir ve bu sebeple binary boyutu daha büyüktür.

- ve dahası.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Zipkin

Her servisimizde `Zipkin` ile haberleşmesi için bir kütüphane olmalı. bu kütüphanelere `instrumentation library` deniliyor. her microservice'e `reporter` veya `instrumented app` deniliyor.

sadece microservice'ler değil, aynı zamanda isteği yapan frontend'ta bu sürecin içine dahil edilebilir. client tarafta isteği yolladığı anda bu bilgiyi `Zipkin` sunucusuna bildirebilir.

`Zipkin`, her microservice'ten bilgi alabilmek için onlara bir `API` sunar. Bu `API`'ye `collector` denir.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 Sleuth dependencies

`Spring cloud`'un `Sleuth` için dependency'leri:

- `Spring-cloud-starter-zipkin` -> `BOM`
- `Spring-cloud-sleuth-stream` -> deprecated oldu
- `Spring-cloud-sleuth-zipkin` -> `Zipkin` server'a bilgi yollayan kütüphane.
- `Spring-cloud-sleuth` -> `Zipkin`'e bilgi yollamaz. bir sonraki service bilgileri taşır. `kaynak: https://github.com/spring-cloud/spring-cloud-sleuth#only-sleuth-log-correlation`

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

## 📌 span

`Türkçe` kelime anlamı: karış.

bir iş akışı süreci birçok iş akışı parçacığından oluşabilir. bu parçacıkların ne olacağı tamamen bize kalmış.

Spring kütüphaneleri default'ta, her microservice arasındaki geçişler birer `span` olarak kabul eder.

## 📌 trace

trace-ID tüm istek için baştan sona tekildir.

### 📌 parent-ID

Buna `parent-span-id`'de denildiği olur.

isteğin hangi `span-ID`'den sonra yapıldığı bilgisidir.

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •

• • • • • • • • • • • • • • • • • • • • • • • •
