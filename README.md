# ORIGIN GAME ENGINE — v0.3.0 | Ajan Akışı + 3D Editör + Sürüm Geçmişi

Derleme: Gradle 8.7, AGP 8.5.2, Kotlin 1.9.24, Compose BOM 2024.06.00, JDK 17.
Sürüm: 0.3.0 (versionCode 5) — yerel proje sürüm geçmişi ve güvenli geri yükleme.
Çıktı: debug APK (app-debug.apk). minSdk 26, hedef Android 12 uyumlu.

## Ajan sistemi (v0.2)
İş akışı: ChatGPT planlama → Kimi tasarım → Claude kod geliştirme → DeepSeek analiz/optimizasyon → ChatGPT son kontrol. Her adımın görevi panoya kopyalanır; AI yanıtı kullanıcı tarafından uygulamadan kopyalanıp ilgili alana yapıştırılır. Çıktı yerel proje klasörüne kaydedilir. Kullanıcı onaylamadan sonraki ajana geçilmez. Bu sürüm otomatik API bağlantısı veya uygulamalar arası gizli mesaj okuma yapmaz.

## Önemli
Bu kod bu ortamda DERLENEMEDİ (Android SDK/Maven erişimi yok). İlk GitHub Actions
çalışması derleme hatası verebilir. Hata günlüğünü Claude'a yapıştır, düzeltilir.

## Telefondan GitHub Actions ile APK üretme
1. Bu ZIP'i açıp içindeki `origin_upgrade` klasörünün **içeriğini** (özellikle `app/`, `build.gradle.kts`, `settings.gradle.kts` ve `.github/`) Android projesinin GitHub deposunun köküne yükle.
2. Commit işleminden sonra `.github/workflows/build-apk.yml` otomatik derleme başlatır. Elle başlatmak için GitHub → Actions → **Build ORIGIN GAME ENGINE APK** → Run workflow.
3. İşlem başarılı olunca ilgili çalıştırmayı aç; **Artifacts** bölümündeki `ORIGIN-GAME-ENGINE-v0.3.0-debug` dosyasını indirip ZIP'ten `app-debug.apk` dosyasını çıkar.
4. Bu bir debug APK'dır. İlk kurulumda Android'in uygulama yükleme izni istemesi normaldir.

Not: ZIP dosyasını depoya yalnızca tek bir arşiv dosyası olarak yüklersen Android projesi kök dizinde açılmış olmaz ve bu iş akışı derleme yapamaz. Arşivin içindeki proje dosyaları depo köküne yerleştirilmelidir.

## Paket adları
AiTeam.kt ve AndroidManifest.xml (<queries>) içindeki paket adları doğrulanmadı;
bir uygulama "Kurulu değil" görünüyorsa telefondaki gerçek paket adını iki yerde de güncelle.

## 3D Editör (v0.2 eklentisi)
İki mod: (1) ORIGIN sahne editörü — assets/editor/index.html, PlayCanvas motoruyla; nesne ekle/sil/taşı/döndür/ölçekle,
kamera-ışık-materyal düzenleme, kaydet/yeniden aç (projects/<id>/scenes/main.json). (2) PlayCanvas Editor — playcanvas.com/editor
WebView'da açılır; giriş sitenin kendi ekranında yapılır, uygulamada köprü yoktur, kimlik bilgileri okunmaz.
Motor dosyası: https://github.com/playcanvas/engine sürümünden `playcanvas.min.js` dosyasını app/src/main/assets/editor/ içine koy (çevrimdışı çalışır).
Dosya yoksa HTML sabit sürümlü jsDelivr adresini dener (internet gerekir); ikisi de yoksa uygulama hata gösterir.
DURUM: Bu kod derlenmedi ve çalıştırılmadı (bkz. docs/PLAN.md).


## Paylaşımdan Ekle + ORIGIN CLOUD (v0.2.1)
- Android ACTION_SEND / text/* alıcısı eklendi. Başka uygulamada Paylaş menüsünden ORIGIN GAME ENGINE seçilebilir.
- İçerik önce düzenlenebilir önizlemeye gelir; kullanıcı onaylamadan kaydedilmez.
- Yerel gelen kutusu uygulamanın özel alanında shared_inbox.json dosyasında tutulur.
- Supabase e-posta/şifre giriş ve kayıt, yenileme belirteci ve şifreli oturum depolama eklendi.
- Oturum açıldığında içerik origin-cloud-api /inbox uç noktasına aktarılabilir; çevrimdışı içerik cihazda bekler.
- APK'da yalnızca Supabase publishable anahtarı bulunur; service_role veya AI sağlayıcı anahtarları bulunmaz.
- Android SDK bu çalışma ortamında bulunmadığından APK derlemesi ve cihaz testi yapılamadı. GitHub Actions ile derlenip cihazda test edilmelidir.


## ORIGIN GAME ENGINE 0.2.2

### Bu sürümde
- Ana ekran yenilendi: ORIGIN başlık alanı, üretim/başlangıç kartı, özet sayaçları, araç kartları ve proje listesi.
- Ana ekrandan ORIGIN CLOUD'a tek dokunuşla misafir oturumu açma eklendi.
- Paylaşımdan Ekle ekranına e-posta gerektirmeyen misafir bağlantısı eklendi.
- Misafir oturumu EncryptedSharedPreferences içinde cihazda şifreli olarak saklanır ve Access/Refresh token ile yenilenebilir.
- Misafir oturumunun cihazla sınırlı olduğu ve çıkışta erişimin kaybolabileceği kullanıcıya açıklanır.

### Önemli
Misafir hesaplar kalıcı kimlik doğrulama değildir. Android uygulamasının verileri temizlenirse veya oturum kapatılırsa bu hesaba erişim kaybedilebilir. Kalıcı hesap bağlantısı/hesaba dönüştürme bu sürümün kapsamı dışındadır.

### Derleme
Android Studio / GitHub Actions üzerinde `gradle assembleDebug` ile derlenebilir. Bu teslim ortamında Android SDK bulunmadığından APK derlemesi ve gerçek cihaz testi yapılmamıştır.


## ORIGIN GAME ENGINE 0.3.0

### Yeni özellikler
- Proje kartından **Yedekler** ekranı açılır.
- `project.json`, `agent_workflow.json`, `scenes/` ve `scripts/` dosyaları tek yerel sürüm yedeğinde saklanır.
- Yedek açıklaması eklenebilir; en fazla 10 sürüm tutulur. Tek bir yedeğin boyutu 25 MB ile sınırlandırılmıştır.
- Geri yüklemeden önce mevcut durum otomatik güvenlik yedeğine alınır.
- Sürüm geçmişi internet gerektirmez ve şu an ORIGIN CLOUD'a yüklenmez. Uygulama verileri silinirse yerel yedekler de silinir.
- ORIGIN CLOUD token yenilemesinde geçici ağ/sunucu hataları artık kayıtlı oturumu otomatik silmez.

### Sürüm numarası
- `versionCode`: 5
- `versionName`: 0.3.0

### Derleme / test durumu
Bu kaynak paketi burada Android SDK bulunmadığı için APK olarak derlenemedi ve gerçek cihazda doğrulanamadı. Pakete, GitHub Actions üzerinde Gradle 8.7 / JDK 17 ile debug APK üreten bir iş akışı eklendi. APK üretildikten sonra yedek oluşturma, geri yükleme ve bulut oturumu akışı cihazda test edilmelidir.
