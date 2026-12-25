# Çözio: Hesap ve Veri Silme

> Yürürlük tarihi: 26 Aralık 2026

Bu sayfa, **Çözio: KPSS Hap Bilgi & Takip** uygulamasındaki hesabını ve verilerini nasıl silebileceğini anlatır. Uygulamanın geliştiricisi ve veri sorumlusu: Hasan İŞ.

## Uygulamadan silme

1. Çözio'yu aç ve hesabına giriş yap.
2. Alttaki menüden **Profil**'e geç.
3. Sağ üstteki dişli simgesine dokunarak **Ayarlar**'ı aç.
4. Sayfanın altındaki **Hesabı sil** düğmesine dokun.
5. Açılan pencerede **Hesabımı kalıcı olarak sil**'e dokun.

Silme için internet bağlantısı gerekir. İşlem tamamlanınca giriş ekranına dönülür ve "Hesabın ve bütün verilerin silindi." yazısı görünür.

## Uygulamaya giremiyorsan

Hesabında kayıtlı e-posta adresinden [cozio.destek@gmail.com](mailto:cozio.destek@gmail.com) adresine "Hesabımı silmek istiyorum" konulu bir e-posta gönder. Hesabın en geç 30 gün içinde silinir ve sana e-postayla bilgi verilir. Hesabın sana ait olduğunu doğrulayabilmek için isteği, hesaptaki e-posta adresinden göndermen gerekir.

## Silinen veriler

Hesap silindiğinde şunlar kalıcı olarak silinir:

- Hesabın: e-posta adresin, hesabın şifreyle açıldıysa şifre özetin, oturumların; Google ile girdiysen adın, Google hesap kimliğin ve profil fotoğrafının bağlantısı.
- Profilin ve KPSS sınav tarihin.
- Konu durumların.
- Günlük soru kayıtların.
- Denemelerin, netlerin ve tahmini puanların.
- Bilgi kartı ilerlemen.
- Bilgi kartı çalışma özetin (hangi gün hangi konuda kaç kart çalıştığın ve kaçını bildiğin).
- Günlük hedefin, fidanın ve serin.
- Hatırlatma ayarın.

Uygulamadan sildiğinde telefonundaki kayıtlar da (kart ilerlemesi, kart çalışma özetin, günlük yeni kart sayımın, gönderilmeyi bekleyen kayıtlar, ekranların saklanan hâli, reklam tercihin) silinir ve kurulu hatırlatma iptal edilir.

## Saklanan veriler

Hesap silindikten sonra çalışma verilerini ve hesap bilgilerini saklamayız. Yalnızca şunlar kalabilir:

- **Silinen hesap kaydı:** yalnız hesabının kimlik numarası (rastgele bir numara) ve silinme tarihi, yedekten dönülürse hesabını yeniden silebilmek için **en fazla 35 gün** tutulur, sonra silinir. Adın ve e-posta adresin bu kayıtta yoktur.
- **Destek yazışmaları:** bize e-postayla yazdıysan (silme isteği dahil) bu yazışma Gmail'de (Google) tutulur ve **en fazla 1 yıl** saklanır, sonra silinir. Silme isteği yazışması, isteğin yerine getirildiğini gösterebilmek için saklanır.
- **Giriş hizmetinin güvenlik kayıtları:** giriş hizmeti (Supabase) girişlerde IP adresi, cihaz bilgisi ve işlem zamanını içeren güvenlik kayıtları tutar. Bu kayıtlar sağlayıcının kendi saklama süresi boyunca kalabilir ve sonra silinir.
- **Giriş kodu e-postalarının gönderim kayıtları:** giriş kodunu gönderen e-posta hizmeti (Brevo), her e-posta için alıcı adresini, e-postanın konusunu, gönderim zamanını ve teslim durumunu kaydeder. Hesap silinince bu kayıtlar hemen silinmez; en fazla 1 ay daha kalır ve sonra kendiliğinden silinir.
- **Telefondaki küçük kayıtlar:** geçiş reklamlarının sayacı (bugün kaç kez ve en son ne zaman gösterildiği) bütün telefon için tek kayıttır, hesap ya da kimlik bilgisi içermez ve telefonda kalır. Silinen hesabın o günkü ek yeni kart hakkı kaydı da telefonda kalabilir; ertesi gün geçersiz olur ve telefona bir sonraki ek hak yazılırken silinir. Bazı cihaz ayarları da telefonda kalır: kart oturumu uzunluğu, bildirim izninin ve hatırlatmanın sorulup sorulmadığı, reklam ayarlarının kopyası (ör. günlük yeni kart sınırı; sana ait bilgi içermez) ve gösterildiyse Google'ın onay formuna verdiğin cevap. Hepsi uygulama kaldırılınca silinir.
- **Hata kayıtları:** uygulamada bir hata olduğunda hata takip hizmetine (Sentry) giden kayıtlar hesap kimliğini (rastgele bir numara) içerir; adın ve e-posta adresin bu kayıtlarda yoktur. Hesap silinince bu kayıtlar hemen silinmez; oluşturuldukları günden en fazla 90 gün sonra kendiliğinden silinir.
- **Reklam verileri:** reklam gösterilirken Google'a giden veriler (reklam kimliği, IP adresi, cihaz bilgileri) bizde değil, Google'dadır ve Google'ın kendi saklama kurallarına tabidir. Telefonunun reklam kimliğini Android ayarlarından sıfırlayabilir veya silebilirsin.
- **Yedekler:** veritabanının yedeğini düzenli olarak alırız. Silinen veriler bu yedeklerde **en fazla 35 gün** daha kalabilir; süresi dolan yedekleri sileriz. Yedekler geliştiricide, erişimi sınırlı biçimde tutulur ve yalnız bir arıza hâlinde sistemi kurtarmak için kullanılır. Yedekten dönülürse silinmiş hesaplar, silinen hesap kaydına göre yeniden silinir. Veritabanı tamamen kaybolursa son yedekten sonra silinen hesaplar bu kayıtta olmayabilir; hesabının geri geldiğini görürsen bize yaz, yeniden sileriz.

## İletişim

[cozio.destek@gmail.com](mailto:cozio.destek@gmail.com)
