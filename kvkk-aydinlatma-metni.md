# Çözio KVKK Aydınlatma Metni

> Yürürlük tarihi: 26 Aralık 2026

Bu metin, 6698 sayılı Kişisel Verilerin Korunması Kanunu'nun ("KVKK") 10. maddesi uyarınca, Çözio: KPSS Hap Bilgi & Takip uygulamasını ("Çözio") kullananları bilgilendirmek için hazırlanmıştır.

## 1. Veri sorumlusu

- Veri sorumlusu: Hasan İŞ
- İletişim: [cozio.destek@gmail.com](mailto:cozio.destek@gmail.com)

## 2. İşlenen kişisel veriler

| Kategori | Veriler |
|---|---|
| Kimlik | Ad, Google hesap kimliği ve profil fotoğrafının bağlantısı (yalnız Google ile girişte; fotoğrafın kendisi alınmaz) |
| İletişim | E-posta adresi ve doğrulanmış olduğu bilgisi; e-postayla yazılırsa destek yazışmaları (e-posta adresi, mesaj ve cevap) |
| İşlem güvenliği | Giriş kodunu içeren e-posta ve gönderim kaydı (alıcı adresi, e-postanın konusu, gönderim zamanı, teslim durumu); hesap şifreyle açıldıysa şifrenin geri çözülemeyen özeti (hash); oturum bilgileri; giriş ve güvenlik kayıtlarında IP adresi, cihaz ve uygulama bilgisi (user agent), işlemin zamanı ve türü; hesabın oluşturulma ve son giriş zamanları |
| Uygulama kullanımı | KPSS sınav tarihi, konu durumları, günlük soru sayıları, deneme sonuçları ve tahmini puanlar, bilgi kartı ilerlemesi ve günlük kart çalışma özeti, günlük hedef, fidan ve seri durumu, hatırlatma ayarı |
| Hata kayıtları | Hatanın türü, mesajı ve koddaki yeri; hatadan önceki son adımlar (dokunulan öğelerin bileşen adı, sunucu isteklerinin sorgusuz adresi ve sonucu, uygulamanın öne ya da arka plana geçmesi gibi telefon olayları); telefon modeli, Android ve uygulama sürümü, teknik cihaz bilgileri, dil ve saat dilimi; uygulamanın açılıp kapanma ve çökme bilgisi; hesap kimliği (rastgele numara). Ad, e-posta ve IP adresi saklanmaz |
| Reklam | Reklam kimliği (Android advertising ID) ve uygulama kümesi kimliği (app set ID), IP adresi ve buna dayalı kaba (şehir düzeyinde) konum, cihaz ve uygulama bilgileri, reklam etkileşimleri (gösterim, dokunma, video izleme), tanılama bilgileri; telefonda tutulan reklam tercihi (izin verildi/verilmedi ve zamanı) |

Özel nitelikli kişisel veri (sağlık, din, biyometrik vb.) işlenmez.

## 3. İşleme amaçları

- Hesabın oluşturulması, giriş kodunun e-postayla gönderilmesi ve girişin sağlanması.
- Çalışma kayıtlarının saklanması ve farklı cihazlarda gösterilmesi.
- İlerleme, net, tahmini puan, seri ve fidan hesaplarının yapılması; günlük kart çalışma özetinden çalışma istatistikleri ve önerileri hazırlanması.
- Kullanıcının isteğiyle günlük hatırlatma gösterilmesi.
- Uygulamanın güvenliğinin sağlanması ve hataların giderilmesi.
- Uygulamanın ücretsiz sunulabilmesi için reklam gösterilmesi; izin verilirse kişiselleştirilmiş reklam gösterilmesi; reklam sıklığının sınırlanması, toplu reklam raporlaması, geçersiz trafiğin ve dolandırıcılığın önlenmesi.
- Başvuru ve isteklerin cevaplanması.

## 4. Hukuki sebepler

- **KVKK m.5/2-c:** Bir sözleşmenin kurulması veya ifasıyla doğrudan ilgili olması (uygulamanın sunulması, hesap ve çalışma kayıtları).
- **KVKK m.5/2-f:** Veri sorumlusunun meşru menfaati (güvenlik, hata giderme).
- **KVKK m.5/2-ç:** Hukuki yükümlülüğün yerine getirilmesi (gerektiğinde yetkili kurumlara bilgi verilmesi).
- **KVKK m.5/1 — açık rıza:** kişiselleştirilmiş reklam (reklam kimliğinin ilgi alanlarına göre reklam seçmek için kullanılması). Rıza, reklam onay sayfasında "İzin ver" ile verilir ve istenildiği an geri alınabilir (bölüm 10).
- **KVKK m.5/2-f — meşru menfaat:** kişiselleştirilmemiş reklam (uygulamanın ücretsiz sunulabilmesi için giderlerinin reklamla karşılanması; sıklık sınırı, toplu reklam raporlaması, geçersiz trafiğin ve dolandırıcılığın önlenmesi).

## 5. Toplama yöntemi

Veriler, uygulamaya girdiğin bilgilerden ve uygulamayı kullanırken otomatik olarak, elektronik ortamda toplanır. Google ile girişte ad, e-posta, Google hesap kimliği ve profil fotoğrafının bağlantısı Google'dan alınır. Giriş ve güvenlik kayıtlarını giriş hizmeti (Supabase) otomatik olarak tutar. Giriş kodu e-postaları e-posta gönderim hizmeti Brevo üzerinden gönderilir; gönderim kayıtlarını (alıcı adresi, e-postanın konusu, gönderim zamanı ve teslim durumu) Brevo otomatik olarak tutar. Brevo, e-postaların açılıp açılmadığını ölçmek için e-postaya görünmez bir görsel ekler. Açılma kaydında e-posta adresi yer almaz (anonimleştirilir). Destek yazışmaları, veri sorumlusuna e-postayla yazdığında alınır. Hata kayıtları, uygulamada bir hata olduğunda ya da uygulama çöktüğünde otomatik olarak oluşur; e-posta adresleri, giriş anahtarları ve istek içerikleri telefonda silindikten sonra hata takip hizmetine (Sentry) gönderilir. Reklam verileri, uygulamaya eklenen Google Mobile Ads SDK ile reklam gösterilirken otomatik olarak toplanır ve doğrudan Google'a gönderilir; veri sorumlusunun sunucularına gelmez.

## 6. Aktarım ve yurt dışına aktarım

- Veriler Supabase hizmetinin AB'deki (İrlanda, `eu-west-1`) sunucularında barındırılır. Bu, KVKK m.9 kapsamında yurt dışına aktarımdır ve barındırma hizmetinin sunulması için yapılır.
- Giriş kodu e-postaları: E-posta adresi, giriş kodunu içeren e-posta ve gönderim kayıtları, e-postanın gönderilmesi için Brevo'ya (Brevo SAS; Paris, Fransa) aktarılır. Brevo bu verileri veri sorumlusu adına, veri işleyen olarak işler ve OVH'nin Fransa'daki ve Google Cloud'un Belçika'daki sunucularında barındırır. Brevo'nun hizmet sağlayıcısı Cloudflare (ABD şirketi) verileri ABD'deki ya da AB'deki sunucularında işleyebilir; Brevo'nun Hindistan ve ABD'deki grup şirketleri de destek ve bakım için Fransa ve Belçika'daki sunuculardaki verileri işleyebilir. Bu, KVKK m.9 kapsamında yurt dışına aktarımdır.
- Google ile giriş seçilirse giriş işlemi için Google ile veri alışverişi olur.
- Destek yazışmaları: E-postayla yapılan yazışmalar Google'ın e-posta hizmeti Gmail'de tutulur.
- Hata takibi: Hata kayıtları (bölüm 2), hataların giderilmesi için Sentry'ye (Functional Software, Inc.; ABD merkezli) aktarılır ve Sentry'nin AB'deki (Almanya, Frankfurt) veri bölgesinde barındırılır. Bu, KVKK m.9 kapsamında yurt dışına aktarımdır.
- Reklamlar: Reklamları Google AdMob (Google) gösterir. Reklam verileri (bölüm 2) Google'a ve onun yurt dışındaki sunucularına aktarılır. **Kişiselleştirilmiş reklama izin verilse de verilmese de** Google, reklam gösterebilmek için IP adresini ve cihaz bilgilerini işler: kaba konuma göre reklam seçmek, geçersiz trafiği ve dolandırıcılığı önlemek için. İzin verilmezse reklam kimliği, kişiye özel reklam seçmek için kullanılmaz; sıklık sınırı ve toplu reklam raporları için kullanılır. İzin verilirse Google reklam kimliğini ilgi alanlarına göre reklam seçmek için de kullanabilir. Google'ın kendi işlemesi için Google'ın gizlilik politikası geçerlidir: [policies.google.com/privacy](https://policies.google.com/privacy).
- Bunların dışında kişisel veriler üçüncü kişilere satılmaz veya aktarılmaz; yalnız kanunen yetkili kurumların talebi hâlinde paylaşılabilir.

## 7. Saklama süresi

Veriler hesap açık olduğu sürece saklanır. Hata kayıtları en fazla 90 gün saklanır ve sonra kendiliğinden silinir. Giriş kodu e-postalarının gönderim kayıtları Brevo'da en fazla 1 ay saklanır ve sonra kendiliğinden silinir; e-postanın içeriğinin bir kopyası (önizleme) saklanmaz. Google'ın reklam için işlediği verilerin saklama süresini Google belirler. Telefondaki reklam tercihi, hesabını silene ya da uygulamayı kaldırana kadar telefonda kalır. Hesap silindiğinde sunucudaki veriler ve hesap silinir. Silinen veriler veritabanı yedeklerinde en fazla 35 gün daha kalabilir; yedekler geliştiricide (veri sorumlusunda), erişimi sınırlı biçimde tutulur ve yalnız bir arıza hâlinde kullanılır; yedekten dönülürse silinmiş hesaplar yeniden silinir. Bunun için, hesap silindiğinde yalnız hesabın kimlik numarası (rastgele bir numara) ve silinme tarihi en fazla 35 gün tutulur, sonra silinir. Veritabanı tamamen kaybolursa son yedekten sonra silinen hesaplar bu kayıtta olmayabilir; hesabının geri geldiğini görürsen bize yaz, yeniden sileriz. Giriş hizmetinin güvenlik kayıtları sağlayıcının kendi saklama süresi boyunca kalabilir. Destek yazışmaları en fazla 1 yıl saklanır, sonra silinir; silme isteği yazışması, isteğin yerine getirildiğini gösterebilmek için saklanır. Ayrıntılar: [Hesap silme](hesap-silme.md).

## 8. KVKK m.11 kapsamındaki hakların

Veri sorumlusuna başvurarak:

- Kişisel verinin işlenip işlenmediğini öğrenme,
- İşlenmişse buna ilişkin bilgi isteme,
- İşlenme amacını ve amacına uygun kullanılıp kullanılmadığını öğrenme,
- Yurt içinde veya yurt dışında aktarıldığı üçüncü kişileri bilme,
- Eksik veya yanlış işlenmişse düzeltilmesini isteme,
- KVKK m.7'deki şartlar çerçevesinde silinmesini veya yok edilmesini isteme,
- Düzeltme ve silme işlemlerinin, verinin aktarıldığı üçüncü kişilere bildirilmesini isteme,
- İşlenen verilerin yalnız otomatik sistemlerle analiz edilmesi sonucu aleyhine bir sonuç çıkmasına itiraz etme,
- Kanuna aykırı işleme sebebiyle zarara uğrarsan zararın giderilmesini isteme

haklarına sahipsin.

## 9. Başvuru yolu

Başvurunu, hesabında kayıtlı e-posta adresinden [cozio.destek@gmail.com](mailto:cozio.destek@gmail.com) adresine yazarak yapabilirsin. Başvurunda adını, hesabındaki e-posta adresini ve isteğini açıkça belirt. Başvurular en geç 30 gün içinde ücretsiz olarak cevaplanır.

Hesabını ve bütün verilerini uygulamadan kendin de silebilirsin: **Profil › Ayarlar › Hesabı sil.**

## 10. Reklam onay metni

Uygulama, KPSS sınav tarihi seçildikten sonra ve uygulama açılmadan önce reklamlar için aşağıdaki onay metnini gösterir. Metnin sürümü değişirse tercih yeniden sorulur. Sayfa geri tuşuyla kapatılırsa izin verilmemiş sayılır.

> **Reklam tercihin**
>
> Çözio ücretsizdir; giderleri uygulamadaki reklamlarla karşılanır. Reklamları Google AdMob gösterir. Reklam gösterilirken reklam kimliği, IP adresi ve cihaz bilgileri gibi veriler Google'ın yurt dışındaki sunucularına aktarılır.
>
> **İzin verirsen** Google, telefonunun reklam kimliğini kullanarak sana ilgi alanlarına göre seçilmiş reklamlar (kişiselleştirilmiş reklam) gösterebilir.
>
> **İzin vermezsen** reklamlar yine gösterilir ama kişiselleştirilmez. Bu durumda reklam kimliği, sana özel reklam seçmek için kullanılmaz; sıklık sınırı (bir reklamın kaç kez gösterileceği) ve toplu reklam raporları gibi amaçlarla kullanılır.
>
> Bu izin isteğe bağlıdır; vermemen uygulamanın hiçbir özelliğini kısıtlamaz. Tercihini istediğin zaman **Profil › Ayarlar › Reklam** bölümünden değiştirebilirsin. Ayrıntılar: KVKK Aydınlatma Metni.
>
> *Onay metni sürüm 1 · 10 Aralık 2026*
>
> Düğmeler: **İzin ver** · **İzin verme**
