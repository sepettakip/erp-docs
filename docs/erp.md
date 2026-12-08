# ERP Entegrasyonu

Sepettakip, zincir işletmelerin merkez depo / merkez mutfak süreçlerini ERP yazılımlarıyla senkronize etmek için bir entegrasyon altyapısı sunar. Bu doküman, ERP firmalarının Sepettakip ekosistemine dahil olabilmesi için gerekli teknik standartları, API uç noktalarını (endpoints) ve veri akış senaryolarını detaylandırır.

## Genel Entegrasyon Yapısı

Sepettakip ile ERP Firması arasındaki entegrasyon RESTful API mimarisine dayanır ve veri alışverişi JSON formatında gerçekleşir. İletişim güvenliği için tüm isteklerin HTTPS protokolü üzerinden yapılması zorunludur.

Veri akışı iki yönlüdür:

### 1\. ERP Firması Tarafından Hazırlanacak Servisler (Inbound)

Sepettakip sunucularının, olayları bildirmek için istek (request) göndereceği servistir. Tüm olaylar tek bir uç noktaya gönderilir ve `event` alanı ile ayrıştırılır:

- **Ürün Kartı (`chain.product`)**: Zincirin ürün kataloğunda bir ürün oluşturulduğunda, güncellendiğinde veya silindiğinde (pasife alındığında) gönderilir.
- **Zincir Siparişi (`chain.order`)**: Bir şube, merkeze sipariş verdiğinde gönderilir.

### 2\. Sepettakip Tarafına Yapılacak Bildirimler (Outbound / Webhook)

ERP sisteminde gerçekleşen durum değişikliklerinin Sepettakip'e bildirilmesidir:

- **Sipariş Durum Güncellemesi (`chain.order_status`)**: Zincir siparişi hazırlandığında veya sevk edildiğinde bu bilginin Sepettakip'e iletilmesini sağlayan servistir. Sevkiyat bildirimi ile birlikte gönderilen miktarlar şubenin stoğuna işlenir.

## Güvenlik ve Yetkilendirme (Headers)

Yön: **Sepettakip -> ERP Firması İstekleri**

Sepettakip tarafından ERP firmasına gönderilen bütün HTTP isteklerinde aşağıdaki header bilgileri yer alır:

```json
{
  "Content-Type": "application/json",
  "Accept": "application/json",
  "X-Api-Key": "<ERP_API_KEY>"
}
```

`ERP_API_KEY` değeri ERP firması tarafından üretilip Sepettakip ekibine iletilir. İki farklı kullanım desteklenir:

- **Zincir geneli anahtar**: Tüm istekler tek bir anahtar ile gönderilir.
- **Şube bazlı anahtar**: Zincir siparişleri, siparişi veren şubeye ait anahtar ile gönderilir; ürün kartları zincir geneli anahtar ile gönderilir. Bu modelde ERP firması, şubeyi anahtar üzerinden tespit edebilir. Anahtarı tanımlanmamış şubelerin siparişleri ERP firmasına iletilmez.

**Not**: Header adı (`X-Api-Key`) ERP firmasının ihtiyacına göre değiştirilebilir.

Yön: **ERP Firması -> Sepettakip İstekleri (Webhook)**

ERP firması tarafından Sepettakip'e gönderilen bütün bildirimlerde aşağıdaki header bilgileri yer almalıdır:

```json
{
  "ERP-Provider": "<ERP_PROVIDER_CODE>",
  "Api-Key": "<SEPETTAKIP_API_KEY>"
}
```

**Not**: Test ve Production ortamlarında kullanılacak `ERP_PROVIDER_CODE` ve `SEPETTAKIP_API_KEY` bilgileri e-posta aracılığı ile temin edilecektir.

## Entegrasyon Süreci

Entegrasyonun sağlıklı yürütülebilmesi için ERP Firması, API isteklerinin karşılanacağı Base URL bilgisini Sepettakip ekibine iletmelidir. Test ve Canlı (Production) ortamları için ayrıştırılmış URL yapıları kullanılması önerilir.

**Örnek Base URL Yapısı**:

- **Test Ortamı**: `https://api-test.erpcompany.com/v1`
- **Production Ortamı**: `https://api.erpcompany.com/v1`

Varsayılan olarak tüm olaylar `<BASE_URL>/events` adresine gönderilir. ERP firması isterse her olay için ayrı bir endpoint (Örn: ürünler için `/products`, siparişler için `/orders`) ve farklı olay isimleri talep edebilir; bu tanımlar Sepettakip ekibi tarafından entegrasyon ayarlarına girilir.

### Ortak Alanlar

Sepettakip'ten gönderilen her olayın gövdesinde aşağıdaki ortak alanlar bulunur:

Alan             | Tip     | Açıklama
---------------- | ------- | -----------------------------------------------------------------------------------------
`event`          | String  | Olay tipi (`chain.product`, `chain.order`).
`integration_id` | Integer | Sepettakip tarafındaki anlaşmanın benzersiz ID'si. Webhook isteklerinde geri gönderilmesi önerilir.
`chain_id`       | Integer | Zincirin Sepettakip ID'si. (Anlaşma zincir bazlıysa gönderilir.)

### Ürün Kartı (chain.product)

Zincirin ürün kataloğunda bir ürün oluşturulduğunda, güncellendiğinde veya silindiğinde gönderilir. Entegrasyon başlatılırken zincirin mevcut tüm ürünleri de bu olay ile toplu olarak gönderilir.

**Endpoint**: `/events`  
**Method**: `POST`  
**Request Body**:

```json
{
  "event": "chain.product",
  "integration_id": 12,
  "chain_id": 63065,
  "product": {
    "code": "4821",
    "name": "Dana Kıyma",
    "unit": "kg",
    "category": "Et Ürünleri",
    "kdv": "included",
    "is_active": true
  }
}
```

Alan                | Tip    | Açıklama
------------------- | ------ | -----------------------------------------------------------------------------------------------
`product.code`      | String | Ürünün Sepettakip tarafındaki benzersiz kodu. Sipariş satırlarında `product_code` olarak kullanılır.
`product.name`      | String | Ürün adı.
`product.unit`      | String | Ürün birimi (Bkz: Birimler).
`product.category`  | String | Ürünün bağlı olduğu kategori adı.
`product.kdv`       | String | KDV gösterim tipi: `included` (KDV Dahil), `excluding` (KDV Hariç), `not_show` (Gösterme). `null` olabilir.
`product.is_active` | Bool   | `false` ise ürün pasife alınmış veya silinmiştir.

**Birimler**: `adet`, `koli`, `ml`, `lt`, `gr`, `kg`, `ton`

**Not**: Ürün silindiğinde ayrı bir silme olayı gönderilmez; ürün `is_active: false` ile tekrar gönderilir. ERP firması aynı `code` ile gelen ürünü güncelleme (upsert) olarak işlemelidir.

### Zincir Siparişi (chain.order)

Bir şube, merkez depoya / merkez mutfağa sipariş verdiğinde gönderilir.

**Endpoint**: `/events`  
**Method**: `POST`  
**Request Body**:

```json
{
  "event": "chain.order",
  "integration_id": 12,
  "chain_id": 63065,
  "order_number": "3f1c2a9e-8b7d-4e21-9a5f-1d2c3b4a5e6f",
  "created_at": "2026-11-20T09:15:42.120000+03:00",
  "branch": {
    "code": "59372",
    "name": "Örnek Şube Kadıköy"
  },
  "lines": [
    {
      "product_code": "4821",
      "product_name": "Dana Kıyma",
      "quantity": "12.50",
      "unit": "kg"
    },
    {
      "product_code": "4830",
      "product_name": "Lavaş",
      "quantity": "4.00",
      "unit": "koli"
    }
  ]
}
```

Alan                   | Tip      | Açıklama
---------------------- | -------- | ---------------------------------------------------------------------------
`order_number`         | String   | Siparişin benzersiz numarası (UUID). Durum bildirimlerinde bu değer kullanılır.
`created_at`           | DateTime | Siparişin oluşturulma zamanı (ISO-8601).
`branch.code`          | String   | Siparişi veren şubenin Sepettakip ID'si.
`branch.name`          | String   | Şube adı.
`lines[].product_code` | String   | Ürün kodu (`chain.product` olayındaki `product.code`).
`lines[].product_name` | String   | Ürün adı.
`lines[].quantity`     | String   | Talep edilen miktar (ondalıklı sayı, metin olarak; 2 hane).
`lines[].unit`         | String   | Birim (Bkz: Birimler).

### Yanıt ve Tekrar Deneme Kuralları

ERP firmasının servisleri, isteği başarıyla işlediğinde `2xx` durum kodu dönmelidir. Yanıt gövdesi opsiyoneldir; Sepettakip yalnızca HTTP durum koduna göre karar verir.

Durum Kodu | Sepettakip Davranışı
---------- | ------------------------------------------------------------------------------
2xx        | Başarılı kabul edilir.
4xx        | Kalıcı hata kabul edilir, istek **tekrar gönderilmez**. (429 hariç)
429        | Tekrar denenir.
5xx        | Tekrar denenir.
Zaman aşımı / bağlantı hatası | Tekrar denenir.

Tekrar denemeler artan aralıklarla (2, 4, 8, 16 ... dakika) en fazla 8 kez yapılır. Varsayılan istek zaman aşımı **10 saniyedir**.

**Uyarı**: Tekrar denemeler nedeniyle aynı olay birden fazla kez iletilebilir. ERP firması, ürünleri `product.code`, siparişleri `order_number` üzerinden **tekilleştirmeli** (idempotent işlemeli) ve tekrar gelen bir kayıt için hata dönmek yerine `2xx` dönmelidir.

### Sipariş Durum Güncellemesi (Status Webhook)

ERP firması, zincir siparişini hazırladığında ve sevk ettiğinde aşağıdaki webhook servisini çağırarak Sepettakip'e bildirmekle yükümlüdür.

**API Base URL**:

- Test: `https://test-api.sepettakip.com`
- Prod: `https://api.sepettakip.com`

**Endpoint**: `/erp/webhook`  
**Method**: `POST`  
**Headers**:

```json
{
  "Content-Type": "application/json",
  "ERP-Provider": "<ERP_PROVIDER_CODE>",
  "Api-Key": "<SEPETTAKIP_API_KEY>"
}
```

**Request Body**:

```json
{
  "event": "chain.order_status",
  "integration_id": 12,
  "order_number": "3f1c2a9e-8b7d-4e21-9a5f-1d2c3b4a5e6f",
  "status": "shipped",
  "lines": [
    {
      "product_code": "4821",
      "shipped_quantity": 12.5
    },
    {
      "product_code": "4830",
      "shipped_quantity": 3
    }
  ]
}
```

Alan                       | Tip     | Zorunlu                    | Açıklama
-------------------------- | ------- | -------------------------- | ------------------------------------------------------------------------------
`event`                    | String  | Evet                       | Sabit değer: `chain.order_status`.
`integration_id`           | Integer | Evet*                      | Sepettakip'in gönderdiği olaylardaki `integration_id` değeri.
`order_number`             | String  | Evet                       | Siparişin numarası (UUID).
`status`                   | Enum    | Evet                       | `prepared` · `shipped`
`lines`                    | Array   | `shipped` için önerilir    | Sevk edilen ürün satırları.
`lines[].product_code`     | String  | Evet                       | Ürün kodu.
`lines[].shipped_quantity` | Number  | Evet                       | Sevk edilen miktar. `0` veya pozitif olmalıdır.

\* `integration_id` yerine `chain_id` de gönderilebilir. Anlaşma bu alanlardan biri ile bulunur; ikisi de yoksa istek reddedilir.

Durum      | Açıklama                 | Not
---------- | ------------------------ | ------------------------------------------------------------------------------------------------------------
`prepared` | Sipariş Hazırlandı       | Sipariş, Sepettakip'te "Onaylandı" durumuna geçer. `lines` gönderilmesine gerek yoktur. Sipariş zaten onaylanmışsa değişiklik yapılmaz.
`shipped`  | Sipariş Sevk Edildi      | Sipariş, Sepettakip'te "Tamamlandı" durumuna geçer ve sevk edilen miktarlar şubenin stoğuna işlenir.

**Sevk Edilen Miktarlar (`shipped`)**:

- `lines` içinde gönderilen her ürünün miktarı, sipariş satırının **nihai miktarı** olarak kabul edilir.
- `shipped_quantity` talep edilen miktardan farklıysa sipariş satırı gönderilen miktara göre güncellenir.
- `shipped_quantity: 0` gönderilen ürün siparişten çıkarılır (sevk edilemedi).
- `lines` içinde yer almayan ürünler, talep edilen miktar ile sevk edilmiş kabul edilir.
- Siparişte bulunmayan bir `product_code` gönderilirse istek reddedilir ve hiçbir değişiklik uygulanmaz.

#### **Webhook Response**

Başarılı isteklerde yanıt gövdesi boştur. Hatalı isteklerde yanıt gövdesinde hata mesajı döner:

```json
{
    "message": "Sipariş bulunamadı."
}
```

Kod | Açıklama
--- | ------------------------------------------------------------------------------------------
204 | Güncelleme başarılı. Sipariş zaten tamamlanmışsa da 204 döner (tekrar gönderim güvenlidir).
400 | Geçersiz istek. Hata mesajı yanıt gövdesinde yer alır (Bkz: Hata Mesajları).
403 | `ERP-Provider` veya `Api-Key` hatalı / eksik.
500 | Beklenmeyen sunucu hatası. Destek ile iletişime geçin.

**Hata Mesajları (400)**:

Mesaj                                   | Açıklama
--------------------------------------- | ------------------------------------------------------------------
`Entegrasyon bulunamadı.`               | `integration_id` / `chain_id` eksik, hatalı veya anlaşma pasif.
`Bilinmeyen event: ...`                 | `event` alanı tanınmadı.
`Geçersiz order_number.`                | `order_number` geçerli bir UUID değil.
`Geçersiz durum.`                       | `status` değeri `prepared` veya `shipped` değil.
`Geçersiz satır bilgisi.`               | `lines` içinde eksik alan veya negatif / sayısal olmayan miktar var.
`Sipariş bulunamadı.`                   | Sipariş bu zincire ait değil veya mevcut değil.
`Sipariş iptal edilmiş.`                | Sipariş Sepettakip tarafında iptal edilmiş; güncellenemez.
`Siparişte olmayan ürün kodları: ...`   | `lines` içinde siparişte bulunmayan ürün kodu var.

**Uyarı**: 400 hataları kalıcıdır; aynı istek tekrar gönderildiğinde aynı sonuç alınır. Yalnızca 5xx ve bağlantı hatalarında tekrar deneme yapılmalıdır.

#### **Request Example**

```bash
curl -sS --fail \
  -X POST 'https://test-api.sepettakip.com/erp/webhook' \
  -H 'Accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'ERP-Provider: <ERP_PROVIDER_CODE>' \
  -H 'Api-Key: <SEPETTAKIP_API_KEY>' \
  --data-raw '{
    "event": "chain.order_status",
    "integration_id": 12,
    "order_number": "3f1c2a9e-8b7d-4e21-9a5f-1d2c3b4a5e6f",
    "status": "prepared"
  }'
```
