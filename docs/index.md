# ERP ve Stok Entegrasyonu

Bu doküman, Sepettakip ile ERP ve stok yönetimi yazılımları arasında gerçekleştirilecek entegrasyonların teknik altyapısını açıklamaktadır. Sepettakip bu alanda iki ayrı entegrasyon modeli sunar:

- **ERP Entegrasyonu**: Zincir (çok şubeli) işletmelerin merkez depo / merkez mutfak süreçleri içindir. Zincirin ürün kartları ve şubelerin merkeze verdiği siparişler ERP firmasına iletilir; ERP firması siparişin hazırlanma ve sevkiyat durumunu Sepettakip'e geri bildirir. Veri akışı **iki yönlüdür**.
- **Stok Entegrasyonu (Remote Stock)**: Tekil bir şubenin (restoranın) gerçekleştirdiği satışların, stok/maliyet yazılımına anlık olarak aktarılmasıdır. Şubenin ürün kartları ve tamamlanan her satış stok firmasına iletilir. Veri akışı **tek yönlüdür** (Sepettakip → Stok Firması).

Hangi modelin kullanılacağı, entegrasyonun kapsamına göre Sepettakip ekibi ile birlikte belirlenir. Bir firma her iki entegrasyonu da ayrı ayrı sağlayabilir.

## Terimler Sözlüğü

Dokümanda yer alan bazı terimler aşağıda açıklanmıştır.

- **Entegrasyon**: Sepettakip ile ERP / Stok Firması arasındaki veri alışverişini sağlayan teknik bağlantıyı ve bu bağlantının yasal/teknik çerçevesini ifade eder.
- **Zincir**: Sepettakip üzerinde tek bir merkez altında toplanan, birden fazla şubeye sahip işletmeyi ifade eder.
- **Şube**: Sepettakip üzerindeki tekil restoranı ifade eder. Her şubenin Sepettakip tarafında benzersiz bir ID numarası bulunur.
- **Anlaşma**: ERP / Stok firması ile bir zincir veya şube arasındaki ticari ilişkiyi ve bu ilişkinin Sepettakip üzerindeki dijital tanımlamasını ifade eder. ERP entegrasyonunda her anlaşmanın benzersiz bir `integration_id` değeri vardır.
- **Erişim Belirteci**: Sepettakip'in firmaya istek gönderebilmesi için gereken API Anahtarı (API Key) bilgisidir. Zincir geneli için tek bir anahtar veya şube bazlı ayrı anahtarlar kullanılabilir.
- **Zincir Siparişi**: Bir şubenin, zincirin merkez deposuna / merkez mutfağına verdiği mal talebini ifade eder. Müşteri siparişi değildir.
- **Satış**: Şubede tamamlanan bir müşteri siparişini (paket servis, masa veya self servis) ifade eder.
- **Olay (Event)**: Sepettakip'te gerçekleşen ve karşı tarafa bildirilen değişikliği (ürün güncellendi, sipariş oluşturuldu vb.) ifade eder.
