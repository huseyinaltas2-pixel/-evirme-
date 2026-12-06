LINGUACARDS — iPhone için kişisel flashcard uygulaması

ÖZELLİKLER
- Almanca ve İngilizce kelime kartları
- Almanca kelimelerde artikel ve çoğul alanları
- İngilizce/Türkçe anlamlar ve üç dilde örnek cümle
- Deyim kartları
- Gramer not defteri
- Tekrar et / Zorlandım / Biliyorum / Çok kolay seçenekleri
- Cihazda IndexedDB ile yerel kayıt
- JSON yedekleme ve geri yükleme
- Service worker ile çevrimdışı çalışma

IPHONE'A KURULUM
Bu klasörü HTTPS destekleyen bir statik web barındırıcısına yüklemen gerekir.
Ücretsiz seçeneklerden biri GitHub Pages'tir:
1. GitHub'da yeni, herkese açık bir repository oluştur.
2. Bu klasördeki dosyaları repository'nin ana dizinine yükle.
3. Repository Settings > Pages bölümünde Deploy from a branch seç.
4. main ve /(root) seçip kaydet. GitHub sana https://...github.io/... biçiminde bir adres verir.
5. Bu adresi iPhone Safari'de aç.
6. Paylaş düğmesine bas > Ana Ekrana Ekle > Ekle.

ÖNEMLİ GİZLİLİK / YEDEK
- Kart içeriği sunucuya gönderilmez; tarayıcının yerel IndexedDB alanında tutulur.
- Uygulamanın dosyaları barındırma hizmetinde bulunur ama kişisel kartların oraya yüklenmez.
- Safari web sitesi verilerini temizlemek veya cihazı değiştirmek yerel verileri silebilir.
- Ayarlar bölümünden düzenli JSON yedeği indir. Yeni telefonda uygulamayı açıp yedeği geri yükle.
- Bu ilk sürümde cihazlar arasında otomatik senkronizasyon yoktur.
