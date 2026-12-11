# ORIGIN GAME ENGINE — Kibrit Protokolü Uygulama Görevi

## Amaç

ORIGIN GAME ENGINE içindeki AI TEAM ROOM'a **Kibrit Protokolü** ekle. Altı ajan tek bir ortak konuşma akışında sırayla çalışsın. Proje 0.5.0 altyapısındaki mevcut Kotlin/Jetpack Compose yapısını, TeamStore, TeamCloud, TeamRoomScreen ve ORIGIN CLOUD senkronizasyonunu koru. Var olan özellikleri bozma; baştan yazma.

## Kesin çalışma kuralı: dış anahtar gerektirmeyen tarayıcı aktarımı

Kullanıcıda ücretli model erişimi veya özel bağlantı anahtarları bulunmuyor. Bu nedenle:

- Herhangi bir ücretli model çağrısı, gizli anahtar, sunucu anahtarı veya yeni ücretli servis ekleme.
- Yapay zekâlardan gerçek cevap gelmiş gibi sahte mesaj üretme.
- AI sitelerinin sayfalarını otomatik kazıma, DOM üzerinden kontrol etme veya oturum bilgilerini okumaya çalışma.
- Bunun yerine **kullanıcı kontrollü tarayıcı aktarımı** kur: uygulama seçili ajana ait hazır istemi panoya kopyalasın ve ilgili AI web sayfasını Android'in varsayılan tarayıcısında açsın. Kullanıcı cevabı AI sitesinden alıp ORIGIN TEAM ROOM'a geri yapıştırsın. Kaydedilen cevap ortak sohbetin gerçek mesajı olsun.
- Ajan web sayfalarının adreslerini tek bir `AgentProvider` yapılandırmasında tut. URL'leri kodun birçok yerine dağıtma. Kullanıcı daha sonra ayarlardan adresleri değiştirebilsin.

Önerilen varsayılan adresler (kullanıcı değiştirebilir):
- GPT: `https://chatgpt.com/`
- Claude: `https://claude.ai/`
- Kimi: `https://kimi.com/`
- Qwen: `https://chat.qwen.ai/`
- DeepSeek: `https://chat.deepseek.com/`

Bu adresleri çalışır durumda varsayma; açılma hatasını kullanıcıya bildir ve URL'yi ayarlardan düzenleme seçeneği sun.

## Sabit ajan sırası

Her görevde sıra tam olarak şu şekilde olsun:

1. **GPT — Planlayıcı:** Görevi anla, kapsamı ve başarı ölçütlerini çıkar, ilk planı yaz.
2. **Claude — Mimar:** GPT planını incele, mimariyi ve uygulanabilir adımları geliştir.
3. **Kimi — Fikir üretici:** Alternatifleri, kullanıcı deneyimini ve gözden kaçan ihtiyaçları değerlendir.
4. **Qwen — Teknik mühendis:** Teknik uygulanabilirliği, veri akışını, dosyaları ve entegrasyonları denetle.
5. **DeepSeek — Kod denetçisi:** Hata, çakışma, güvenlik, performans ve test risklerini incele.
6. **GPT — Son birleştirici:** Önceki beş cevabı karşılaştır, çelişkileri çöz, tek bir nihai plan ve yapılacaklar listesi oluştur.

İlk ve son GPT aynı sağlayıcı sayfasını açabilir ama farklı rol istemi kullanmalıdır. Ekranda `GPT 1/6 — Planlayıcı` ve `GPT 6/6 — Son Birleştirici` şeklinde ayrı göster.

## Kullanıcı akışı

1. AI TEAM ROOM içinde **Kibrit Oturumu Başlat** düğmesi bulunur.
2. Kullanıcı görev metnini girer. Oturum benzersiz bir ID ile oluşturulur.
3. Ekranda mevcut ajan, sıra numarası, toplam ajan sayısı, ilerleme göstergesi ve ortak konuşma geçmişi görünür.
4. **İstemi Kopyala ve Ajanı Aç** düğmesi:
   - O ajanın rolünü,
   - kullanıcının ilk görevini,
   - bu oturumdaki önceki tüm ajan cevaplarının ilgili bağlam özetini,
   - önceki ajandan gelen açık soruları ve kararlaştırılan noktaları,
   - bu ajandan beklenen cevap biçimini
   içeren bir istem hazırlar.
   - Android ClipboardManager ile panoya kopyalar.
   - Intent.ACTION_VIEW ile o ajanın web sayfasını varsayılan tarayıcıda açar.
   - Açılan sayfada kullanıcı istemi kendisi yapıştırır ve gönderir.
5. Kullanıcı ORIGIN'e döndüğünde cevap alanına ajanın yanıtını yapıştırır.
6. **Cevabı Kaydet ve Kibriti Devret** düğmesi yanıtı doğrular, ortak sohbete ajan adı ve sıra numarasıyla kaydeder, sonra sıradaki ajana geçer.
7. Son GPT cevabı kaydedildiğinde oturum `COMPLETED` olur; özet ve görev listesi sabitlenir.

## İstem formatı

Her ajan için aynı görev bağlamını koru ama rol talimatını değiştir. İstem şu kuralları içersin:

- “Sen ORIGIN GAME ENGINE AI TEAM'in [ajan rolü] üyesisin.”
- “Aşağıdaki ortak konuşmanın tamamını dikkate al; önceki cevapları tekrarlamak yerine geliştir.”
- “Önceki ajanın iddialarında hata veya eksik görürsen açıkça belirt ve gerekçelendir.”
- “Henüz doğrulanmamış teknik varsayımları gerçekmiş gibi sunma.”
- “Kod değişikliği öneriyorsan dosya yolu, değişiklik özeti, risk ve test adımlarını yaz.”
- “Son ajan değilsen nihai kararı tek başına verme; sonraki ajana aktarılacak açık noktaları belirt.”
- Son GPT için: “Tüm görüşleri sentezle; fikir birliği, anlaşmazlık, riskler ve uygulanacak nihai planı ayrı başlıklarda ver.”

## Ortak sohbet ve kayıt

- Her oturumun bütün cevapları tek bir konuşma zaman çizelgesinde görünmeli.
- Her mesajda `sessionId`, `turnIndex`, `agentId`, `agentDisplayName`, `role`, `content`, `createdAt`, `status` alanları bulunmalı.
- Mesaj kaydı mevcut TeamStore/TeamCloud düzeni üzerinden yapılmalı. ORIGIN CLOUD bağlı değilse yerel kaydı sürdür ve senkronizasyon bekleyen durumunu belirt.
- Aynı yanıtın çift kaydedilmesini önlemek için her cevapta benzersiz `messageId`/`turnId` kullan; tekrar gönderimde idempotent davran.
- Oturum ve sıra durumu uygulama kapanıp açılsa da korunmalı.
- Aynı projeye bağlı diğer cihazlarda aynı ORIGIN CLOUD hesabı kullanıldığında oturum ve mesajlar senkronize olmalı.
- Oturum başına yalnızca bir aktif ajan sırası olsun. İki cihaz aynı anda cevap gönderirse çakışmayı tespit et; sessizce bir cevabı silme veya üstüne yazma.

## Durum makinesi

En az şu durumları tanımla:

- `READY`: ilk ajan başlamayı bekliyor.
- `WAITING_FOR_AGENT`: istem hazırlanabilir; ajan sırası bekleniyor.
- `WAITING_FOR_USER_REPLY`: tarayıcıya aktarım yapıldı, kullanıcının cevabı bekleniyor.
- `SAVING_REPLY`: cevap kaydediliyor.
- `PAUSED`: oturum geçici durduruldu.
- `COMPLETED`: altı ajan tamamlandı.
- `ERROR`: kurtarılabilir hata oluştu.

Kurallar:
- Boş cevap kaydedilemez.
- Cevap kaydedilmeden sıra ilerlemez.
- Kullanıcı isterse ajanı atlayabilir; atlama olayını ortak sohbete sistem mesajı olarak ekle.
- Oturum durdurulup devam ettirilebilir.
- Önceki ajanın cevabı düzenlenirse sonraki istemler güncel mesaj geçmişinden hazırlanmalı; düzenleme geçmişi kaybolmamalı.
- Aynı oturum yanlışlıkla iki kez başlatılırsa açık bir onay olmadan ikinci oturum oluşturma.

## Güvenlik ve veri kontrolü

- Proje dosyalarını, kodları veya özel bulut verilerini otomatik olarak dış AI sayfalarına gönderme.
- İsteme eklenecek dosya/metin bağlamı kullanıcı tarafından açıkça seçilsin ve gönderimden önce önizlensin.
- Varsayılan olarak sadece görev metni ve aynı oturumun ajan mesajlarını aktar.
- Clipboard içeriğine hassas kimlik bilgisi, oturum tokenı veya gizli yapılandırma ekleme.
- Kullanıcıya her aktarım öncesi hangi metnin kopyalanacağını göster.

## Arayüz

Mevcut koyu ORIGIN tasarımını ve turuncu vurgu dilini koru. Yeni alanlar:

- Üstte `KİBRİT PROTOKOLÜ` başlığı ve `n/6` ilerlemesi.
- Altı ajanın sırasını gösteren küçük yatay/dikey zaman çizelgesi.
- Aktif ajan için rol açıklaması.
- `İstemi Kopyala ve Ajanı Aç` düğmesi.
- Çok satırlı yanıt alanı.
- `Cevabı Kaydet ve Kibriti Devret`, `Ajanı Atla`, `Duraklat/Devam Et` kontrolleri.
- Ortak sohbet zaman çizelgesinde ajan mesajları ve tur numaraları.
- Tamamlanınca nihai GPT sentezini ve kopyalanabilir görev listesini göster.

Android küçük ekranlarında taşma olmamalı; tüm düğmeler dokunmatik kullanılabilmeli.

## Teknik uygulama kuralları

1. Önce mevcut kaynak kodu incele ve gerçek sınıf/adlandırmaları belirle.
2. TeamRoomScreen, TeamStore, TeamCloud ve mevcut sohbet modelleriyle uyumlu en küçük değişikliği yap.
3. Yeni kodu ayrı, test edilebilir bileşenlere ayır: örneğin `KibritOrchestrator`, `KibritSession`, `KibritTurn`, `AgentProvider`.
4. Android dış tarayıcı açma ve pano kopyalama işlerini UI katmanında güvenli şekilde uygula.
5. Mevcut AI entegrasyonlarını silme; ancak Kibrit'in varsayılan yolu tarayıcı aktarımı olsun ve herhangi bir gizli anahtar istemesin.
6. Yeni veritabanı değişikliği gerekiyorsa migration ekle; mevcut verileri silme veya tabloyu sıfırlama.
7. Hata mesajları Türkçe olsun.
8. Sürüm numarasını proje düzenine uygun şekilde `0.6.0` olarak güncelle ve README/PLAN/TEST_REPORT belgelerini güncelle.
9. Çalıştırılamayan testleri geçmiş gibi raporlama. Android SDK/Gradle yoksa bunu açıkça belirt.

## Zorunlu testler

- Sıra: GPT → Claude → Kimi → Qwen → DeepSeek → GPT.
- Her cevap kaydedilince tam bir sonraki ajana geçilmesi.
- Boş cevapta sıra ilerlememesi.
- Aynı yanıtın iki defa kaydedilmemesi.
- Uygulama kapanıp açılınca aktif sıra ve geçmişin korunması.
- Ajan atlama, duraklatma ve devam ettirme.
- Son GPT'den sonra oturumun tamamlanması; yedinci ajana geçilmemesi.
- Çevrimdışıyken yerel kayıt ve bulut geri geldiğinde senkronizasyon.
- Küçük ekran ve dokunmatik kullanım.

## Teslim raporu

İş bitince şunları bildir:

1. Değiştirilen/eklenen dosyalar.
2. Kibrit akışının nasıl çalıştığı.
3. Gerçekten çalıştırılan testler ve sonuçları.
4. Çalıştırılamayan testler ve nedenleri.
5. Kullanıcının Android telefonda nasıl deneyeceği.
6. Hiçbir ajan cevabının otomatikmiş gibi taklit edilmediğinin teyidi.

**Önemli:** Önce mevcut projeyi incele. Çalışan özellikleri koru. Sahte ajan cevapları, ücretli servis gereksinimi veya kullanıcıdan gizli veri aktarımı ekleme.
