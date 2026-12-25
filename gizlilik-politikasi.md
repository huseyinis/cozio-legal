# Çözio Gizlilik Politikası

> Yürürlük tarihi: 26 Aralık 2026

Bu politika, Çözio: KPSS Hap Bilgi & Takip uygulamasının ("Çözio", "uygulama") hangi verileri topladığını, neden kullandığını ve nerede sakladığını anlatır.

## 1. Veri sorumlusu

- Veri sorumlusu: Hasan İŞ
- İletişim: [cozio.destek@gmail.com](mailto:cozio.destek@gmail.com)

## 2. Topladığımız veriler

### Hesap verileri

- E-posta adresin.
- E-postayla girişte şifre istemeyiz: her girişte e-posta adresine 10 dakika geçerli, 6 haneli bir giriş kodu göndeririz. E-postayla girişte ad istemeyiz.
- Hesabın daha önce şifreyle açıldıysa şifren. Şifren bize açık hâliyle ulaşmaz; giriş hizmeti onu yalnızca geri çözülemeyen bir özet (hash) olarak saklar.
- Google ile giriş yaparsan Google'ın paylaştığı bilgiler: adın, e-posta adresin ve e-postanın doğrulanmış olduğu bilgisi, Google hesap kimliğin (Google'ın hesabına verdiği numara) ve profil fotoğrafının bağlantısı. Adını selamlamada ve Profil ekranında (adın ve baş harfi) gösteririz. Adın yoksa Profil ekranında e-posta adresinin @ işaretinden önceki kısmı ve onun baş harfi görünür. Profil fotoğrafını indirmez ve göstermeyiz, yalnızca bağlantısı giriş hizmetinin kaydında durur.

### Giriş ve güvenlik kayıtları

Giriş hizmeti, hesabını korumak ve kötüye kullanımı önlemek için giriş yaptığında, oturum yenilendiğinde ve hesapta önemli bir işlem olduğunda bir kayıt tutar: IP adresin, cihaz ve uygulama bilgisi (user agent), işlemin zamanı ve türü. Hesabın oluşturulma ve son giriş zamanları da saklanır.

### Giriş kodu e-postaları

Giriş kodunu e-postayla gönderebilmek için e-posta gönderim hizmetine (Brevo) e-posta adresin ve giriş kodunu içeren e-posta gider. Brevo, her e-posta için bir gönderim kaydı tutar: alıcı adresi, e-postanın konusu, gönderim zamanı ve teslim durumu. Brevo, e-postaların açılıp açılmadığını ölçmek için e-postaya görünmez bir görsel ekler. Açılma kaydında e-posta adresin yer almaz (anonimleştirilir). Ayrıntı: aşağıda "Kullandığımız hizmetler".

### Destek yazışmaları

Bize e-postayla yazarsan e-posta adresin, mesajın ve cevabımız destek e-posta kutumuzda (Gmail) tutulur.

### Uygulamayı kullanırken oluşan veriler

- Seçtiğin KPSS sınav tarihi.
- Konuları "öğrendim" olarak işaretlemen.
- Günlük çözdüğün soru sayıları.
- Deneme sınavı doğru/yanlış sayıların, netlerin ve tahmini puanların.
- Bilgi kartlarındaki ilerlemen ("biliyorum / bilmiyorum" cevapların ve tekrar tarihleri).
- Bilgi kartı çalışma özetin: her gün ve her konu için kaç yeni karta başladığın, kaçını öğrendiğin, tekrarda kaçını hatırlayıp kaçını unuttuğun ve toplam kaç cevap verdiğin. Tek tek cevapların değil, yalnız bu günlük sayılar tutulur.
- Günlük hedefin, fidanının durumu ve serin.
- Günlük hatırlatma ayarın (açık/kapalı ve saat).

### Reklam verileri

Uygulamadaki reklamları Google AdMob gösterir. Reklam gösterilirken uygulamaya eklenen Google Mobile Ads SDK şu verileri toplar ve Google'a gönderir: telefonunun reklam kimliği (Android advertising ID) ve uygulama kümesi kimliği (app set ID), IP adresin, cihaz ve uygulama bilgileri, reklamlarla etkileşimin (reklamın gösterilmesi, dokunma, video izleme) ve uygulamanın ve reklam aracının çalışmasıyla ilgili tanılama bilgileri (ör. çökme kayıtları). Bu verileri biz görmeyiz ve kendi sunucularımızda saklamayız. Ayrıntı: aşağıda "Reklamlar".

### Hata kayıtları

Uygulamada bir hata olduğunda ya da uygulama çöktüğünde, hatayı bulup düzeltebilmek için bir hata kaydı oluşur ve hata takip hizmetine (Sentry) gönderilir. Kayıtta şunlar bulunur:

- Hatanın türü, mesajı ve uygulama kodunun neresinde oluştuğu.
- Hatadan hemen önceki son adımlar: dokunulan öğelerin uygulamadaki bileşen adı (öğenin üzerindeki yazı ya da etiketi değil), sunucuya yapılan isteklerin adresi (arama ve filtre kısmı olmadan) ve sonucu, uygulamanın öne ya da arka plana geçmesi gibi telefon olayları.
- Telefon ve uygulama bilgileri: telefon modeli, Android sürümü, uygulama sürümü, ekran, bellek ve pil gibi teknik bilgiler, dil ve saat dilimi.
- Uygulamanın ne zaman açılıp kapandığı ve kullanımın bir çökmeyle bitip bitmediği.
- Hesap kimliğin: hesabına verilen rastgele bir numara. Adın ve e-posta adresin gönderilmez.

Kayıt gönderilmeden önce telefonda e-posta adresleri, giriş anahtarları ve isteklerin içerikleri silinir. IP adresin hata takip hizmetinde saklanmaz. Çalışma kayıtların (kartların, soru sayıların, denemelerin) hata kaydına bilerek eklenmez; hata mesajında yalnız hatayı anlamaya yetecek teknik bilgi bulunur.

### Telefonunda kalan veriler

Uygulama internetsiz de çalışabilsin diye bazı veriler telefonunda saklanır: bilgi kartlarının içeriği ve kart ilerlemen, henüz sunucuya gönderilemeyen kayıtlar ve ekranların son hâli. Kart oturumu uzunluğu ve bildirim izni sorulup sorulmadığı gibi cihaz ayarları da telefonda kalır. Günlük yeni kart sayımın (hangi yeni kartlara hangi gün başladığın), kart çalışma özetin (sunucuya gönderilene kadar ve sonrasında da), reklam tercihin (kişiselleştirilmiş reklama izin verip vermediğin ve ne zaman), o günkü ek yeni kart hakların ve geçiş reklamlarının sayacı (bugün kaç kez ve en son ne zaman gösterildiği; hesap ya da kimlik bilgisi içermez, bütün telefon için tek kayıttır) de telefonunda tutulur.

### Toplamadıklarımız

Konum iznini, rehberini, fotoğraflarını, mikrofonunu veya kameranı kullanmayız. Konum izni istemesek de Google, reklam için IP adresinden kaba (şehir düzeyinde) konumunu tahmin edebilir. Uygulamada ödeme alınmaz.

## 3. Verileri neden kullanıyoruz

- Hesabını oluşturmak, giriş kodunu e-postana göndermek ve seni tanıyarak giriş yapmanı sağlamak.
- Çalışma kayıtlarını saklamak, telefon değiştirsen de geri getirmek.
- İlerlemeni, netlerini, tahmini puanını, seri ve fidan durumunu göstermek.
- Bilgi kartlarını aralıklı tekrar düzenine göre sana sunmak.
- Kart çalışma özetinle sana ileride çalışma istatistikleri, zayıf konuların ve çalışma önerileri göstermek. Bu özet şimdilik uygulamada gösterilmez; yalnız birikir.
- İstersen günde en fazla bir yerel hatırlatma göstermek. Hatırlatma telefonunda kurulur; bunun için sunucudan bildirim göndermeyiz.
- Hataları bulup düzeltmek ve uygulamanın güvenliğini sağlamak.
- Uygulamanın giderlerini karşılamak için reklam göstermek (ayrıntı: aşağıda "Reklamlar").

Verilerini satmayız ve senin hakkında reklam profili çıkarmayız. Kişiselleştirilmiş reklama izin verirsen, ilgi alanlarına göre reklam seçmek için reklam kimliğini Google kullanır; bu Google'ın kendi işlemesidir.

## 4. Kullandığımız hizmetler

- **Supabase:** veritabanı, giriş ve sunucu fonksiyonları. Veriler Supabase'in AB'deki (İrlanda, `eu-west-1`) sunucularında tutulur. Giriş ve güvenlik kayıtlarını (IP adresi, cihaz bilgisi) da Supabase'in giriş hizmeti tutar.
- **Giriş kodu e-postaları (Brevo):** Giriş kodunu içeren e-postalar Brevo (Brevo SAS; Paris, Fransa) üzerinden gönderilir. Brevo bu verileri bizim adımıza ve talimatımızla işler. Brevo verileri OVH'nin Fransa'daki ve Google Cloud'un Belçika'daki sunucularında barındırır. Brevo'nun hizmet sağlayıcısı Cloudflare (ABD şirketi) verileri ABD'deki ya da AB'deki sunucularında işleyebilir; Brevo'nun Hindistan ve ABD'deki grup şirketleri de destek ve bakım için Fransa ve Belçika'daki sunuculardaki verileri işleyebilir. Gönderim kayıtları Brevo'da **en fazla 1 ay** saklanır, sonra kendiliğinden silinir. E-postanın içeriğinin bir kopyası (önizleme) Brevo'da saklanmaz.
- **Google ile giriş:** bu yolu seçersen Google; adını, e-posta adresini, Google hesap kimliğini ve profil fotoğrafının bağlantısını bizimle paylaşır. Google'ın kendi gizlilik politikası geçerlidir.
- **Destek yazışmaları (Gmail):** Destek e-posta kutumuz Google'ın e-posta hizmeti Gmail'dedir; bize yazdığın e-postalar ve cevaplarımız orada tutulur.
- **Hata takibi (Sentry):** Hata kayıtları (yukarıda "Hata kayıtları") Sentry'ye (Functional Software, Inc.; ABD merkezli) gönderilir ve Sentry'nin AB'deki (Almanya, Frankfurt) veri bölgesinde tutulur. Kayıtlar yalnız hataları bulup düzeltmek için kullanılır ve **en fazla 90 gün** saklanır, sonra kendiliğinden silinir.
- **Reklamlar (Google AdMob):** Uygulamada Google AdMob reklamları gösterilir: küçük bir şerit (banner; ekranların altında, kart oturumunda ise cevap verirken ekranın üstünde), kart oturumunun özetinde Bitir'e bastığında ve bir denemeyi kaydettikten sonra tam ekran reklam (geçiş reklamı) ve yalnız sen seçersen izlediğin, karşılığında ek yeni kart hakkı veren reklam (ödüllü reklam). Kart çalışırken ve deneme girerken kendiliğinden **tam ekran** reklam açılmaz; ödüllü reklam da tam ekrandır ve yalnız sen seçersen gösterilir. Google'ın "PG" (ebeveyn rehberliği) düzeyini aşan reklamlar gösterilmez.
  - **İzin versen de vermesen de** Google, reklam gösterebilmek için IP adresini ve cihaz bilgilerini işler: kaba (şehir düzeyinde) konuma göre reklam seçmek, geçersiz trafiği ve dolandırıcılığı önlemek için. Reklam aracının topladığı veriler reklam, analiz ve dolandırıcılığı önleme amacıyla Google'a gönderilir. Yani izin vermemek, Google'a hiç veri gitmeyeceği anlamına gelmez.
  - **İzin verirsen** Google, telefonunun reklam kimliğini kullanarak ilgi alanlarına göre seçilmiş reklamlar (kişiselleştirilmiş reklam) gösterebilir.
  - **İzin vermezsen** reklamlar yine gösterilir ama kişiselleştirilmez: reklam kimliği sana özel reklam seçmek için kullanılmaz; sıklık sınırı (bir reklamın kaç kez gösterileceği) ve toplu reklam raporları için kullanılır. Reklam, o an baktığın uygulama ve kaba konum gibi bilgilere göre seçilir.
  - Tercih, KPSS sınav tarihini seçtikten sonra bir kez sorulur ve isteğe bağlıdır; vermemen uygulamanın hiçbir özelliğini kısıtlamaz. Tercihini istediğin an **Profil › Ayarlar › Reklam** bölümünden değiştirebilirsin. Google gerekli gördüğünde kendi onay formu da gösterilebilir; bu durumda aynı bölümde **Gizlilik seçenekleri** satırı görünür.
  - Telefonunun reklam kimliğini Android ayarlarından (Google › Reklamlar ya da Gizlilik › Reklamlar; telefona göre değişir) sıfırlayabilir veya silebilirsin.
  - Google'ın verileri nasıl kullandığı: [Google Gizlilik Politikası](https://policies.google.com/privacy) ve [Google reklam teknolojileri](https://policies.google.com/technologies/ads).

## 5. Verilerin saklanması ve silinmesi

- Verilerin, hesabın açık olduğu sürece saklanır.
- Hata kayıtları en fazla 90 gün saklanır ve sonra kendiliğinden silinir (yukarıda "Hata takibi").
- Giriş kodu e-postalarının gönderim kayıtları Brevo'da en fazla 1 ay saklanır ve sonra kendiliğinden silinir (yukarıda "Giriş kodu e-postaları (Brevo)").
- Destek yazışmaları (silme istekleri dahil) en fazla 1 yıl saklanır, sonra silinir.
- Hesabını uygulamadan istediğin an silebilirsin: **Profil › Ayarlar › Hesabı sil.** Sunucudaki bütün verilerin ve hesabın silinir; telefonundaki kayıtlar da temizlenir.
- Uygulamaya giremiyorsan silme isteğini, hesabındaki e-posta adresinden [cozio.destek@gmail.com](mailto:cozio.destek@gmail.com) adresine yazabilirsin.
- Silinen veriler veritabanı yedeklerinde en fazla 35 gün daha kalabilir. Yedekler geliştiricide, erişimi sınırlı biçimde tutulur ve yalnız bir arıza hâlinde kullanılır; yedekten dönülürse silinmiş hesaplar yeniden silinir.
- Bunu yapabilmek için, hesabın silinince yalnız hesabının kimlik numarası (rastgele bir numara) ve silinme tarihi en fazla 35 gün tutulur, sonra silinir. Veritabanı tamamen kaybolursa son yedekten sonra silinen hesaplar bu kayıtta olmayabilir; hesabının geri geldiğini görürsen bize yaz, yeniden sileriz.
- Ayrıntılar: [Hesap silme](hesap-silme.md).

## 6. Güvenlik

Sunucuyla bütün bağlantılar şifrelidir (HTTPS). Veritabanında her kullanıcı yalnız kendi verisini görebilir. Sunucunun yönetici anahtarı uygulamanın içinde bulunmaz.

## 7. Çocuklar

Çözio 18 yaş ve üzeri kullanıcılar içindir.

## 8. Hakların

Kişisel verilerin hakkında bilgi isteme, düzeltme ve silme gibi hakların vardır. Ayrıntılar: [KVKK Aydınlatma Metni](kvkk-aydinlatma-metni.md).

## 9. Değişiklikler

Bu politika değişirse güncel hâli bu sayfada, yeni yürürlük tarihiyle yayınlanır. Önemli bir değişikliği uygun bir yolla duyururuz.

## 10. İletişim

Sorular ve istekler için: [cozio.destek@gmail.com](mailto:cozio.destek@gmail.com)
