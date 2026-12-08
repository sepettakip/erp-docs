# Stok Entegrasyonu (Remote Stock)

Sepettakip, şubelerde gerçekleşen satışların stok ve maliyet yazılımlarına anlık olarak aktarılması için bir entegrasyon altyapısı sunar. Bu sayede stok firması, satılan ürünleri reçetelerine göre stoktan düşebilir ve satış raporlarını oluşturabilir.

## Genel Entegrasyon Yapısı

Entegrasyon RESTful API mimarisine dayanır ve veri alışverişi JSON formatında gerçekleşir. İletişim güvenliği için tüm isteklerin HTTPS protokolü üzerinden yapılması zorunludur.

Veri akışı tek yönlüdür; Sepettakip, stok firmasının dışarıya açtığı servislere istek gönderir. Stok firması tarafından hazırlanması gereken servisler:

- **Ürün Kartı (Send Product)**: Şubenin Sepettakip'teki ürünlerinin stok firmasına aktarılmasını sağlar. Stok firması bu ürünleri kendi sistemindeki stok kartları / reçeteler ile eşleştirir.
- **Satış Bildirimi (Send Order)**: Şubede tamamlanan her satışın, satır ve ödeme detaylarıyla birlikte stok firmasına iletilmesini sağlar.

## Güvenlik ve Yetkilendirme (Headers)

Yön: **Sepettakip -> Stok Firması İstekleri**

Sepettakip tarafından stok firmasına gönderilen bütün HTTP isteklerinde aşağıdaki header bilgileri yer alır:

```json
{
  "Content-Type": "application/json",
  "Accept": "application/json",
  "X-Api-Key": "<SUBE_API_KEY>"
}
```

`SUBE_API_KEY`, stok firması tarafından **her şube için ayrı** üretilir ve şube tanımlanırken Sepettakip ekibine iletilir. Stok firması, isteğin hangi şubeye ait olduğunu bu anahtar üzerinden tespit eder.

**Not**: Aynı anahtar hem ürün kartı hem satış bildirimi servislerinde kullanılır; anahtarın her iki servis için de yetkili olduğundan emin olunuz.

## Entegrasyon Süreci

Stok Firması, API isteklerinin karşılanacağı Base URL bilgisini Sepettakip ekibine iletmelidir. Test ve Canlı (Production) ortamları için ayrıştırılmış URL yapıları kullanılması önerilir.

**Örnek Base URL Yapısı**:

- **Test Ortamı**: `https://api-test.stockcompany.com/v1`
- **Production Ortamı**: `https://api.stockcompany.com/v1`

Varsayılan endpoint'ler aşağıda belirtilmiştir. Stok firması farklı yol (path) isimleri talep edebilir; bu tanımlar Sepettakip ekibi tarafından entegrasyon ayarlarına girilir.

**Şube Tanımlama Adımları**:

1. Stok firması, şube için bir API anahtarı üretir ve Sepettakip ekibine iletir.
2. Sepettakip ekibi şubeyi stok firmasına bağlar ve şubenin mevcut tüm ürünlerini **Ürün Kartı** servisi ile gönderir.
3. Stok firması, gelen ürünleri kendi stok kartları / reçeteleri ile eşleştirir ve Sepettakip ekibine bilgi verir.
4. Sepettakip ekibi şube için satış aktarımını açar. Bu andan itibaren tamamlanan her satış **Satış Bildirimi** servisi ile iletilir.

### Ürün Kartı (Send Product)

**Endpoint**: `/products`  
**Method**: `POST`  
**Request Body**:

```json
{
  "event": "product",
  "product": {
    "code": "b6f1e0c2-7a4d-4c1e-9f3a-2d5e8c7b1a90",
    "name": "Adana Dürüm",
    "unit": "adet",
    "category": "Dürümler",
    "barcode": null,
    "price": 285.0,
    "is_active": true
  }
}
```

Alan                | Tip    | Açıklama
------------------- | ------ | ---------------------------------------------------------------------------------
`product.code`      | String | Ürünün Sepettakip tarafındaki benzersiz kodu. Satış satırlarında `product_code` olarak kullanılır.
`product.name`      | String | Ürün adı.
`product.unit`      | String | Ürün birimi: `adet`, `koli`, `ml`, `lt`, `gr`, `kg`, `ton`
`product.category`  | String | Ürünün bağlı olduğu menü başlığı.
`product.barcode`   | String | Ürün barkodu. `null` olabilir.
`product.price`     | Float  | Ürünün satış fiyatı.
`product.is_active` | Bool   | Ürünün satışta olup olmadığı.

Her istekte tek bir ürün gönderilir. Stok firması, aynı `code` ile gelen ürünü güncelleme (upsert) olarak işlemelidir.

**Not**: KDV bilgisi ürün bazında tutulmadığı için gönderilmez. Ürün opsiyonları (ekstra malzeme vb.) ayrı ürün olarak gönderilmez.

### Satış Bildirimi (Send Order)

**Endpoint**: `/send-order`  
**Method**: `POST`  
**Request Body**:

```json
{
  "sale_id": "TABLE-918273",
  "sale_date": "2026-11-25T13:42:10.512000+03:00",
  "channel": "masa",
  "status": "completed",
  "lines": [
    {
      "product_code": "b6f1e0c2-7a4d-4c1e-9f3a-2d5e8c7b1a90",
      "product_name": "Adana Dürüm",
      "quantity": 2,
      "unit_price": 285.0,
      "total": 570.0
    },
    {
      "product_code": "0c9d8e7f-1a2b-4c3d-8e9f-a1b2c3d4e5f6",
      "product_name": "Ayran",
      "quantity": 2,
      "unit_price": 45.0,
      "total": 90.0
    }
  ],
  "payments": [
    { "type": "cash", "name": "Nakit", "amount": 300.0 },
    { "type": "card", "name": "Kredi Kartı", "amount": 360.0 }
  ],
  "total": 660.0
}
```

Alan                   | Tip      | Açıklama
---------------------- | -------- | ------------------------------------------------------------------------------------
`sale_id`              | String   | Satışın benzersiz kodu. Önek satış tipini belirtir: `PLAT-` (paket servis), `TABLE-` (masa), `SELF-` (self servis).
`sale_date`            | DateTime | Satışın oluşturulma zamanı (ISO-8601, Türkiye saati).
`channel`              | String   | Satış kanalı (Bkz: Satış Kanalları).
`status`               | String   | Her zaman `completed`.
`lines[].product_code` | String   | Ürün kodu (`product.code`).
`lines[].product_name` | String   | Ürün adı.
`lines[].quantity`     | Number   | Satılan miktar. Ürün birimi cinsindendir (Bkz: Miktar Hesabı).
`lines[].unit_price`   | Float    | Birim fiyat (opsiyonlar dahil).
`lines[].total`        | Float    | Satır toplamı.
`payments[].type`      | String   | Ödeme tipi kodu (Bkz: Ödeme Tipleri).
`payments[].name`      | String   | Ödeme tipinin görünen adı.
`payments[].amount`    | Float    | Bu ödeme tipiyle alınan tutar.
`total`                | Float    | Satışın toplam tutarı.

**Satış Kanalları (`channel`)**:

- `masa`: Masa siparişi.
- `self_servis`: Self servis (kiosk / QR) siparişi.
- Paket servis siparişlerinde siparişin geldiği platformun adı küçük harfle gönderilir. Örn: `yemeksepeti`, `getir`, `trendyol`, `migros`, `gofody`, `sepetapp`, `callerid`, `whatsapp`. Platform bilgisi yoksa `telefon` gönderilir.

**Ödeme Tipleri (`payments[].type`)**:

- Şubede alınan ödemelerde ödeme tipi kodu gönderilir. Örn: `cash`, `card`, `multinet`, `sodexo`, `ticket`, `metropol`, `setcard`, `tokenflex`, `pos` vb.
- Platform üzerinden online ödenmiş paket siparişlerinde `type` olarak platform adı gönderilir (Örn: `yemeksepeti`).
- Cari hesaba (veresiye) yazılan tutarlar `debt` olarak gönderilir.
- Tipi belirlenemeyen ödemeler `other` olarak gönderilir.
- Masa siparişlerinde aynı tipteki ödemeler toplanarak tek satır halinde gönderilir. Paket servis siparişlerinde her zaman tek ödeme satırı bulunur.

**Miktar Hesabı**:

- Adet bazlı satışlarda `quantity` satılan adettir.
- Gramaj ile satılan ürünlerde (Örn: 250 gr satış, ürün birimi `kg`) miktar ürün birimine çevrilerek gönderilir (Örn: `0.25`). Bu durumda `quantity` en fazla 3 ondalık haneli olabilir.

#### **Satışların Gönderilme Zamanı**

Satış Tipi                   | Gönderim Anı
---------------------------- | -----------------------------------------------------------------------------------
Masa / Self servis (`TABLE-`, `SELF-`) | Siparişin ödemesi tamamen alındığında.
Paket servis (`PLAT-`)       | Sipariş teslim edildiğinde. Stok firmasının talebiyle bunun yerine sipariş onaylandığında gönderilecek şekilde ayarlanabilir.

**Not**: Satış iptalleri ve iadeler bildirilmez. Her satış yalnızca bir kez, `completed` durumuyla gönderilir.

### Yanıt Kuralları

Stok firmasının servisleri, isteği başarıyla işlediğinde `2xx` durum kodu dönmelidir. Yanıt gövdesi opsiyoneldir.

Durum Kodu | Durum İsmi  | Açıklama
---------- | ----------- | ---------------------------------------------------------
200 / 201  | OK          | Kayıt başarıyla alındı.
400        | Bad Request | İstek gövdesi geçersiz veya eşleştirilemeyen ürün var.
401        | Unauthorized | API anahtarı geçersiz.

Hata durumunda yanıt gövdesinde bir hata kodu dönülmesi önerilir. Bu kod Sepettakip tarafında loglanır ve sorun tespitinde kullanılır:

```json
{
  "error_code": "product_not_found",
  "message": "Ürün eşleştirmesi bulunamadı."
}
```

**Uyarı**: Satış bildirimleri **tekrar denenmez**. Hata dönen veya zaman aşımına uğrayan satışlar otomatik olarak yeniden iletilmez; bu satışlar için Sepettakip ekibi ile iletişime geçiniz. Bu nedenle stok firması, istekleri hızlı yanıtlamalı (5 saniyeden kısa sürede) ve aynı `sale_id` ile gelen tekrar bildirimleri **tekilleştirmelidir**.
