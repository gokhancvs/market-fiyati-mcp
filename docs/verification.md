# Doğrulama

**Kaynak depoda çalıştırın:**

```sh
MARKET_FIYATI_MODE=offline npm run check
```

**Başarılı:** Biçim, lint, tip kontrolü, derleme ve testler geçer.
`tests/no-network.mjs` gerçek ağı engeller; testler sentetik veri ve fake fetch kullanır.

## Hangi kontrol gerekli?

| Amaç                            | Komut / rehber                                                                                        |
| ------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Kod değişikliğini doğrula       | Yukarıdaki `npm run check`                                                                            |
| Bağımsız npm kurulumunu doğrula | `npm run test:consumer`                                                                               |
| İstemcide timeout/Stop dene     | [Sentetik kabul](https://github.com/gokhancvs/market-fiyati-mcp/blob/main/docs/offline-acceptance.md) |
| Gerçek fiyatlarla dene          | [Gerçek fiyatlarla sorgulama](live-testing.md)                                                        |

Bağımsız kurulum testi, paketi ayrı cache ve geçici dizinde yalnız üretim bağımlılıklarıyla kurar ve
gerçek npm binary'sini sınar. Kurulum sırasında npm'e bağlanılabilir. Ardından MCP sunucusu iki ayrı
süreçte, varsayılan live ve açık offline ayarıyla başlatılır; ikisinde de gerçek ağ engellidir.

## Neyi doğruluyoruz?

| Alan             | Kapsam                                                                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Konum            | Env üçlüsü, sınırlar, zorunlu yarıçap, çağrı önceliği, kısmi çiftin HTTP öncesi reddi; SDK payload'ları ve ayrı sunucu ayarları. |
| Sözleşme / fiyat | Girdi/yanıt şemaları, kesin ID'ler, TRY/kuruş hesabı, eksik sepet, şube kapsamı, null ve upstream ek alanları.                   |
| Ağ / kaynak      | Offline/deneysel kilitler, retry, timeout, iptal, FIFO, toplam bütçeler ve güvenli hatalar.                                      |
| Paket / yayın    | Paket dosyaları, sürüm, CLI/MCP açılışı; sahte registry ile tag, OIDC sırası, integrity ve latest kuralları.                     |
| Gizlilik / çıktı | Env koordinatlarının status/keşifte görünmemesi; outputSchema, text/structuredContent eşitliği ve sınırlı hata ayrıntıları.      |

## Neyi kanıtlamıyoruz?

- Sentetik başarı **live API, stok veya kasa fiyatı** kanıtı değildir.
- SDK iptal testi **masaüstü istemcinin Stop/timeout kabulü** değildir.
- Deneysel erişimin açık olması endpoint'in çalıştığını göstermez.
- Bir şubeden offer dönmemesi “stok yok” anlamına gelmez.
- Küçük bir live testin geçmesi kotanın güvenli olduğunu veya büyük yükün kaldırılacağını göstermez.
- Sahte registry testleri gerçek OIDC yetkisini veya npm/MCP Registry yayınını kanıtlamaz.

<details>
<summary>Teknik test kapsamı</summary>

### Sözleşme ve veri

Kesin ID aramasında beklenmeyen/tekrarlı ürünler, zincir anahtarı, sayfalama toplamı ve sınırlar
sınanır. Endpoint allowlist'i `toString` / `__proto__` gibi miras alınan anahtarları reddeder.
Seçilmemiş şubeler hesaba katılmaz; sıfır/kuruşa yuvarlanan offer'lar ham alanları ve bağlantılarıyla korunur.
Eşit fiyat sırası locale'den bağımsızdır; geçmişteki null gözlemler kaybolmaz.
Birim fiyat sıralaması yalnız aynı birim içinde ve seçilen şubelerde yapılır; geçmiş konumu kuruşla hesaplanır.
Kategori sorguları NFC/NFD eşdeğerliğini, Türkçe harf ayrımını ve ham ad/path korunmasını sınar.

### Kaynak ve hata sınırları

Girdi, ürün, offer ve uyarı bütçeleri sepet boyunca birikir; ham alanlar da sayılır.
Uyarı ve ürün sınırları metadata genişletilmeden denetlenir; offer'sız ürünler de sayılır.
JSON derinliği/değer sayısı/byte/Unicode/escape/sonluluk sınanır; ilk geçersiz alanda durulur.
Uzun facet anahtarları hataya kopyalanmaz. Büyük/geçersiz hatalar sabit, sınırlı MCP hatasına dönüşür.
Aşım kısmi başarı sayılmaz; kabul edilmiş ek alanlar ve uyarılar korunur.

### SDK ve ağ

Geçişte etkilenen MCP testleri yanıtları SDK ve uygulama çıktı şemalarıyla okur. Eksik `structuredContent`,
null başarı verisi, bozuk zorunlu alanlar ve geçersiz hata/istek ölçümleri, alanlar okunmadan reddedilir.
İzin verilen ek alanların korunması ve iptal sonrası zorunlu status yanıtının varlığı da sınanır.

Aktif ve aynı turda gelen iptal, iptal edilen çağrıya yanıt gönderilmemesi, kuyruktaki işin iptali ve
bağlantı kapanışında iptal sınanır. Bellek içi SDK ve stdio testleri vardır.
Çok şubeli/eşit fiyatlı büyüme testi alan erişimlerini sayar; süre eşiği veya live yük testi değildir.
Ağ koruması fetch, TCP, HTTP(S), TLS, HTTP/2, DNS sorgularını ve `dgram.createSocket` ile açılan UDP
soketlerini izole süreçte dener; tüm özel HTTP/2 sağlayıcılarını kapsadığı iddia edilmez.

### Dağıtım ve CI

Derleme testi, gerçek `tsc` komutunun TypeScript 7'yi çalıştırdığını ve lockfile'da TS6 derleyicisi veya
uyumluluk alias'ı kalmadığını doğrular. Native lint testleri JS/MJS/TS kapsamını, Node global'lerini,
kullanılmayan değişken ve catch parametrelerini, açık `any`'yi, `@ts-ignore`, boş tip, ölü atama ve güvensiz
optional chaining kontrollerini sınar. Parser testleri yinelenen parametreleri ve eski sekizlik sayı
yazımını reddeder; lint komutunun TS7 sözdizimi denetimi, import/export içermeyen `.js` dosyasında da
sınanır. Bu örnekler tüm linter davranışlarının eşdeğerliğini kanıtlamaz.

Paket arşivi açık dosya listesine göre sınanır; checkout bağımlılıklarıyla CLI ve offline MCP açılır.
Bağımsız kurulum testi boşluk içeren dizin, ayrı cache ve `--omit=dev --ignore-scripts` kullanır;
mod belirtilmeden live başlangıç, initialize, tool/resource/prompt keşfi, sürüm ve status doğrulanır;
açık offline süreçte ayrıca sıfır HTTP denemeli `NETWORK_DISABLED` sınanır. İki süreçte de ağ guard'ı
yüklüdür. Fake fetch kullanan MCP testi, varsayılan live akışında tek veri çağrısının bir HTTP denemesi
yaptığını ve deneysel erişimin ayrı kaldığını doğrular; live API başarısı iddia edilmez.
Yayın işi aynı arşivi kurar. Registry testleri yeni/tarihsel latest, geçici hatalar, Retry-After,
gövde okuma ve toplam deadline'ı sınar; yeniden publish yapılmaz.

CI: Ubuntu Node 22/24 ve macOS Node 24. Bağımsız kurulum testi: Ubuntu Node 22 / Windows Node 24.
Üretim bağımlılığı denetimi npm advisory servisine bağlanır. Lint kullanılmayan değişkenleri ve açık `any`'yi reddeder.

</details>

Bu belge test kapsamıdır; oturum sonucu değildir. Yanıtları yorumlamak için [API sözleşmesine](api.md) bakın.
Market listesine erişim garanti edilmez; hatası aramayı ve karşılaştırmayı engellemez.
