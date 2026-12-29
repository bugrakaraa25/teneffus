# Teneffüs kurulumu

Toplam 5 adım. Hepsi bilgisayardan yapılır, ücretsizdir.

## 1. Firebase projesi aç
1. console.firebase.google.com adresine gir, **Proje oluştur** de, adına `teneffus` yaz.
2. Google Analytics sorarsa kapatabilirsin.

## 2. Üye girişini aç
1. Sol menüden **Authentication** bölümüne gir, **Başlayın** de.
2. **E-posta/Şifre** seçeneğini aç ve kaydet. (Oyuncular e-posta ve şifre görmez, sadece kullanıcı adı yazar; Firebase için bu seçenek yine de açık olmalı.)

## 3. Puan veri tabanını aç
1. Sol menüden **Firestore Database** bölümüne gir, **Veritabanı oluştur** de.
2. Konum olarak Avrupa'dan birini seç (`eur3`). **Üretim modu** ile başlat.
3. Açılınca üstteki **Kurallar** sekmesine geç. Oradaki yazıların hepsini sil.
4. `firestore.rules` dosyasının içindekilerin tamamını yapıştır, **Yayınla** de.

6 saat kuralı ve puan sınırı burada korunur; bu adımı atlama.

## 4. Oyunu Firebase'e bağla
1. Sol üstteki dişliden **Proje ayarları**na gir.
2. Aşağıda **Uygulamalarınız** bölümünde `</>` (Web) simgesine bas, ad ver, kaydet.
3. Ekranda çıkan `apiKey`, `authDomain`, `projectId`... satırlarını `ayar.js` dosyasındaki boş yerlere yapıştır.

Bu bilgiler gizli değildir, GitHub'da durmasında sakınca yoktur. Koruma 3. adımdaki kurallardadır.

## 5. GitHub'a yükle
1. Yeni bir depo aç (**Public**).
2. **uploading an existing file** bağlantısına bas; zip'in içindeki dosyaların hepsini sürükle, **Commit changes** de.
3. Depoda **Settings > Pages** bölümünde Branch olarak `main` seç, **Save** de.
4. Bir iki dakika sonra oyunun adresi aynı sayfada çıkar.

Telefonda adresi açıp **Ana Ekrana Ekle** dersen uygulama gibi açılır.

## Kontrol et
Bir kullanıcı adıyla gir, bir oyun bitir, sayfayı yenile. Puan duruyor ve oyunda "Zile 5 sa 59 dk" gibi bir süre görünüyorsa her şey çalışıyor. Sarı "Deneme modu" yazısı hâlâ çıkıyorsa `ayar.js` doldurulmamıştır.

## Bilmen gerekenler
- Şifre yoktur: bir adı yazan herkes o hesaba girip onun adına oynayabilir.
- Yeni kelime ve soru eklemek için `kelimeler.js` dosyasını düzenle.
- Oyunun adını `ayar.js` içinden, telefondaki simge adını `manifest.json` içinden değiştir.
