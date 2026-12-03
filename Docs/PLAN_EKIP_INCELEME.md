# Plan — Ekip değişikliklerinin ve Efe'nin "Test Alanı"nın incelenmesi

Oluşturma: 2026-12-03 (kurallar 5). Her faz tek oturumda biter; faz bitince "Bitti" kontrolü işaretlenir ve log'a yazılır. Bir sonraki faza kullanıcı onayıyla geçilir.
Bağlam (kullanıcı, 2026-12-03): Efe için Claude çalışma hazırlığı yapıldı (Efe'nin Claude'u güncel dosyaları çeksin diye). Efe 2026-12-02'de yeni bir geliştirme paylaştı: feature'ları deneyip seçmek/elemek için bir "Test Alanı". **Oyunun akışını değiştirmemeli — çok önemli.** Kullanıcı içinden test edip "şu güzel, bu güzel" diye seçecek. Bugünkü hedef: o dokümanda neler var, onu görmek.
Değişmeyen kurallar: Efe'nin çalışması **yalnızca incelenir**, onaysız hiçbir şey yerel dala/versiyona eklenmez (`Docs\PROJE_HAFIZASI.md` §2). Push her seferinde ayrı onay.

## DURUM (2026-12-03 kapanış)
- **Bitti:** Faz 0 (yeni oturumda CLAUDE.md yüklenmesi doğrulanacak), Faz 1, Faz 1b, Faz T (ayrı test kopyası + feature özeti sayfası), **Faz 4 (feature seçimi)** — oynanmadan, özet sayfasından yapıldı: kullanıcı + yigityvz değerlendirmesi `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kararlar.md` 2026-12-03 22:12:50.
- **Gereksiz / ertelendi:** Faz 2 ve Faz 3 (Test Alanı ana oyuna girmiyor), Faz 2F (Efe'nin çözücüsünü uyarlama — feature'lar kendi algoritmamızla yeniden tasarlanacak).
- **Faz 5'in yerine:** feature'ları kullanıcıyla **tasarlama** oturumları (yakın tarihte, ayrı oturumlar). İlke: "yapmak için yapmayacaksın". Başlangıç: kalıcı hafıza `feature-direction.md`, `kararlar.md` 22:12:50, `Docs\V41_TASARIM.md`. Bu plan dosyası o iş için tarihçe olarak kalır.

## Faz 0 — Çerçevenin tam entegre olduğunun doğrulanması
- [x] Dosyalar yerinde: `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kurallar.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kararlar.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\`.
- [x] Bu dosyalardaki bütün yollar var (yol kontrolü, 2026-12-03).
- [x] Kapanış betiği: 76 test OK; her log kaydından sonra çalıştı, TEMİZ. Sonra kullanıcının sorusuyla saat kontrolü bütün dosyalara genişletildi: 85 test OK.
- [x] Saat hook'u kullanıcı ayarlarında; kural 18'deki araçların hepsi kurulu.
- [x] Eski çelişen kurallar güncellendi ("her oturum test" → yalnız gerektiğinde; log biçimi; oyun dili).
- [ ] `CLAUDE.md`'nin otomatik yüklendiği **yeni oturumda** görülecek (bu oturumda doğrulanamaz; dosya oturum ortasında oluşturuldu).
- [x] Bitti: kullanıcı kontrol listesini gördü ve sonraki faza geçti (2026-12-03 19:58).

## Faz 1 — yigityvz'in 2026-11-24 "team onboarding" belgelerini okuma ve özetleme (BUGÜNÜN HEDEFİ)
- Kullanıcı (19:58): "o doküman yiğitin eklediği/commitlediği yerdeki doküman; efenin paylaştığı farklı". Kaynak: commit `072606c` (`upstream/main`, `upstream/cloudora-bahadir`; 28 dosya: repoya `CLAUDE.md`, `Docs/EKIP_ONBOARDING.md`, `GUNCEL_DURUM.md`, `SONRAKI_ADIMLAR.md`, `DOSYA_OKUMA_HARITASI.md`, `DAL_KARSILASTIRMASI_*`, `REFERANS_TABAN.json`, `Tools/verify_reference_snapshot.py`, README, `PROJE_HAFIZASI.md` ve `IOS_*` ekleri).
- Yalnız okuma (`git show`, çalışma ağacı değişmez): kod değişmez, yerel dala bir şey alınmaz, build/test yok.
- Adımlar: (1) belgeleri baştan sona oku (büyük JSON'lar yapısıyla); (2) neler var: ekip düzeni, Efe için Claude hazırlığı, güncel durum, sonraki adımlar; (3) bizim çerçeveyle / yerel değişikliklerle çakışanlar (ör. repodaki `CLAUDE.md`, `PROJE_HAFIZASI.md` ekleri); (4) kullanıcıya özet.
- Bitti: kullanıcı özeti gördü; çakışmalar ve sorular §9'a yazıldı.
- [x] Okuma (2026-12-03 19:58–20:00): CLAUDE.md, GUNCEL_DURUM, SONRAKI_ADIMLAR, EKIP_ONBOARDING, DAL_KARSILASTIRMASI tamamı; verify aracı tamamı; README/PROJE_HAFIZASI/ClaudoraRelease/IOS_* farkları; DOSYA_OKUMA_HARITASI açıklama bölümleri tam, dosya listeleri yapı + örnek; JSON'lar yapı. Merge `189cb0d` içerik olarak `072606c` ile aynı.
- [x] Kullanıcı özeti gördü ve karar verdi (2026-12-03 20:07): ekip/Efe için hazırlanan dosyalar (repo `CLAUDE.md`, onboarding, hash aracı) bizim talimatımız değil — yerele alınmaz, okunmaz (sonra 20:29'da kullanıcının "güncelle" kararıyla dal `--ff-only` ile yerele alındı; dosyalar duruyor ama talimat sayılmıyor, repo `CLAUDE.md` 20:37'de silindi); yigityvz'in bilgisi bizim dosyalarımıza bizim biçimimizde eklendi (`Docs\PROJE_HAFIZASI.md` §2, §4, §9 konu 7); Efe için yapılanları almıyoruz, sadece öğreniyoruz. **Faz 1 bitti.**

## Faz 1b — Efe'nin paylaştığı Test Alanı'nı (dokümanı ve içeriği) okuma
- Efe'nin dalları `upstream/efe-test-alani` → `upstream/cloudora-efe` (PR #3, 2026-12-02). Yalnız okuma: feature listesi, nasıl açılıp kapanıyor, oyuna nereden giriliyor, oyun akışına dokunduğunu gösteren bir şey var mı, Efe'nin test sonuçları ve APK'sı.
- Bitti: kullanıcı özeti gördü; "akışı etkileyebilir" noktaları işaretlendi.
- Kullanıcı (2026-12-03): Efe'nin Claude'u için yapılan dosyalar/araçlar boş verilir; Efe'nin işi yalnız öğrenilir, alınmaz. **Efe projeden ayrıldı** — ona soru sorulamaz.
- **Kullanıcı (2026-12-03 20:25): Efe'nin planını kullanıcı ve yigityvz devralıyor; "seçmece" yapılacak.** Beğenilen feature'lar kullanıcının kendi versiyonunun üzerine, **kullanıcının tasarladığı aracı bozmadan, geliştirerek** eklenecek: her feature için araç ayrı bir yerde özelleştirilir (feature A → aracın A alt klasöründeki uyarlaması; feature B → B alt klasöründe revize). Yani aracın feature başına alt araç klasörleri olacak. Bunun **fizibilite araştırması** yapılacak (Faz 2F, aşağıda).

### Faz 1b sonucu (2026-12-03, yalnız okuma: `git log`/`git diff`/`git show`, çalışma ağacı değişmedi)
- [x] Okundu: `Docs/TEST_ALANI_PLANI.md` ve `EfeRelease.md` (tamamı), `SandboxCatalog.cs` anlatım cümleleri, ana oyun dosyalarındaki farklar (`PuzzleController`, `WeatherType`, `MainMenuController` satır satır; diğer ortak dosyalar satır sayısıyla).
- **Dal:** `upstream/efe-test-alani` = `072606c` (ekip main) + 8 commit (2026-11-25 → 12-02); `upstream/cloudora-efe` = aynısı + PR #3 birleştirmesi. 73 dosya, +5419 / −16. Commit kimliği yer tutucu ("Adın Soyadın").
- **İçerik:** (1) ses: 5 efekt + döngülü müzik, Ayarlar'da SES bölümü (Müzik / Ses Efektleri ayrı); (2) **Test Alanı**: ana menüde mor düğme, **31 bölge × 5 bölüm = 155 bölüm** (+ Canlı Hava'nın 20 varyantı), her bölgede animasyonlu anlatım, Geri Al, bedava Yeniden Dene; ilerleme ayrı (`PlayerPrefs cloudora.sandbox.*`); coin/can/reklam/analitik yok.
- **31 mekanik:** 1 Sıcak Buhar (hep üstte) · 2 Kara Bulut (alınır, konmaz) · 3 Kırağı (3 hamle dokunulmazsa donar, bir tüp tamamlanınca erir) · 4 Hortum (konunca/alınınca sabit desenle karışır) · 5 Çift Yönlü Rüzgâr / bağlı tüpler (biri dökünce öbürü de döker) · 6 Karma (en çok 3 mekanik birlikte) · 7 Kum (her yere konur, dibe çöker; yalnız kum kalınca alınır) · 8 Prizma (ilk değdiği rengi alır) · 9 Çisenti (damla rozetli tüpten tek tek alınır) · 10 Yağmur Kuyusu (konur, alınmaz) · 11 Mühürlü Bulut (kilit rengindeki tüp tamamlanınca açılır) · 12 İnce Bulut (2 kapasiteli park yeri, sonunda boş) · 13 Ayna (girince ters döner) · 14 Değirmen (dokununca alttaki üste çıkar) · 15 Fırtına Sayacı (hamle sınırı) · 16 Sağanak · 17 Birleşik Kaplar (borularla denge) · 18 Erime Tepkimesi · 19 Hava Durumu Bülteni (sıradaki havayı yerleştirme) · 20 Yankı (gecikmeli tekrar döküm) · 21 Termometre · 22 Gökkuşağı Doğumu (joker) · 23 Şimşek Zinciri (komşu engeli kaldırır) · 24 Nefes Alan Bulut (kapasite ±1, 2–6) · 25 Jet Akımı (içerik kayar) · 26 Eğ (telefonu ters çevirme, ivmeölçer) · 27 Gün Dönümü (gece/gündüz evresi) · 28 Mevsim Takvimi (renk sırası) · 29 Köylü Siparişleri (sepet, sıralı sipariş) · 30 Canlı Hava (aynı tahta 4 havaya göre dönüşür; `IWeatherSource`, elle seçim) · 31 Ortak Gök (2–4 oyuncu, 3'er hamle, birlikte kazanılır).
- **Kendi kural modeli ve çözücüsü:** `Scripts/Sandbox/SandboxRules.cs` (743 satır) + `Editor/Sandbox/SandboxLevelGenerator*.cs`; bölümler sabit tohumla üretilip `Sandbox*Generated.cs`'ye yazılmış. Ölçü: çözülebilirlik, en kısa çözüm, "mekanik kapatılınca çözüm bozulmalı/değişmeli". **Kullanıcının aracı (V41LevelBuilder, PuzzleSolver, sanal oyuncular, puan, takılma) kullanılmamış.** Bazı bölgelerde çözücü patladığı için renk sayısı 4'e düşürülmüş (Nefes, Sipariş, Canlı Hava).
- **Efe'nin test durumu:** EditMode 265 / 263 / 0 / 2; otomatik oynanış kaydı 34/34; **elle oynama, APK kurulumu, cihaz testi yapılmadı** (APK Efe'nin makinesinde üretildi, repoda yok).
- **"Oyun akışını etkileyebilir" diye işaretlenenler (Faz 2'de doğrulanacak):**
  1. `MainMenuController`: yeni "Test Alanı" düğmesi; Ayarlar kartı yeniden düzenlenmiş (Ses → Müzik + Ses Efektleri; kart 358 → 455).
  2. `PuzzleController` (+13/−1): menüye müzik ayarı ve `OpenTestArea` bağlanmış; açarken Karıştır seçimini ve seçimi temizliyor.
  3. `WeatherType` enum'a Steam, Sand, Prism eklenmiş (sona; ana 100 bölümde yok, ana çözücüye verilmiyor) — kayıt/çözücü/switch'lerde yan etki kontrolü gerekir.
  4. Ortak görünüm kodu genişlemiş: `CloudContainerView`, `MoveAnimator`, `WeatherMotionLibrary`, `VesselCompletionFlourish`, `WeatherGlyph`.
  5. `GameFeedbackService`: ses dosyaları + müzik açılıştan itibaren sürekli çalıyor (ana oyunda davranış değişikliği; akış değil).
- **2F için önemli bulgu:** Efe'nin modeli mekanikleri **birleştirilebilir** kurmuş (Karma bölgesi, ek durumlar çözücü anahtarında, Geri Al hepsini geri alıyor) — kullanıcının "feature'lar örtüşmeli" şartına yakın; ama zorluk ölçümü kullanıcının aracından çok daha basit ve ayrı bir çözücüde.
- [x] Bitti: kullanıcı özeti gördü (2026-12-03 20:46).

### Kullanıcı kararları (2026-12-03 20:46) — plan değişti
- Mekanikler ileride tek tek irdelenecek; şimdi genel bilgi. **Efe'nin bölüm tasarımı önemsiz** (feature'ları göstermek için). Beğenilen feature oyuna **kendi algoritmamızla**, zorluk dengesiyle eklenecek — ilerinin işi.
- **Şimdi alınırsa yalnız test için; oyundan ayrı bir yerde, yanlışlıkla bile karışmamalı.** → Faz 2 (ana oyun akışı statik doğrulaması) ve Faz 2F (Efe çözücüsünün araca uyarlanması) **şimdilik ertelendi** (ana oyuna hiçbir şey girmiyor; feature ekleme zamanı gelince yeniden).
- **Yeni Faz T — ayrı test kopyası:** `C:\Dev\ClaudeProjects\Android-Cloudora\Efe-TestAlani\` = `upstream/efe-test-alani` (`d209840`) bağımsız klonu (kendi `.git`'i; `Cloudora\` reposuyla ortak dosya yok; **push adresi kapalı**; 102 LFS dosyası indi). Bizim dala, versiyonlara, `Cloudora\` klasörüne hiçbir şey alınmaz. Kapanış betiği bu klasörü taramaz (`ayar.json`).
  - [x] Klon + LFS + push kapatma (2026-12-03).
  - [x] EditMode testleri (2026-12-03, kopyada, `-nographics`): **265 / 261 / 0 / 4** — Efe'nin 265 / 263 / 0 / 2'siyle uyumlu: fazladan atlanan 2 test grafik gerektiren (`FinishCrownsFitTheHud…`, `TransparentVesselReceivesTouches…`), diğer 2 elle ölçüm/elle oynanış. Kopya sağlam. Unity'nin URP ayarına yazdığı gürültü kopyada geri alındı.
  - **Kayıt karışması riski (Efe'nin GUNCEL_DURUM notu, doğrulandı):** kopya ana projeyle **aynı şirket/ürün adını** taşıyor → Editor'de Play Mode açılırsa ana oyunun Editor kaydını (`%USERPROFILE%\AppData\LocalLow\YigitYvz\Cloudora\cloudora-save.json`) ve Editor PlayerPrefs'ini paylaşır. Testler kayda dokunmadı (dosya tarihi 2026-10-19; yalnız Unity'nin `TestResults.xml`'i yenilendi). **Oynamadan önce:** kopyada ürün adını ayır (ör. "Cloudora Efe Test"; yalnız kopyada, push yok) ya da kaydı yedekle — kullanıcıya önerildi. APK'da sorun yok (ayrı paket `com.yigityvz.cloudora.efetest`).
  - Kullanıcı (21:00): şu an oynama/test yok; amaç Yiğit için "Efe ne yapmış" genel anlayış. Editor'de görmek yeterli bulunuyor; kalite bölüm tasarımından sonra. `OKUBENI.txt` (kullanıcının verdiği kopya `%USERPROFILE%\AppData\Local\Temp\OKUBENI.txt`) okundu: zip = APK + `d209840` proje kopyası (bizim klonla aynı commit); APK Slack'te.
  - **GitHub'da olmayanlar (2026-12-03 kontrolü, upstream'in 5 dalının hepsi):** Efe'nin masaüstü paketindeki `OKUBENI.txt`, zip, `Cloudora-Efe-Test.apk` ve mekaniklerin kaynağı `Cloudora_v4.5.0_Sunum.html` hiçbir dalda yok (yerelde de yok). Efe bunları Slack'e atmış ("GitHub'da eksik var" notuyla); kullanıcı oradan getirirse `C:\Dev\ClaudeProjects\Android-Cloudora\Efe-TestAlani\_slack\` altına konur (repo dışı).
  - Kullanıcı (20:53): nasıl oynanacağına sonra karar verilecek; önce içerik genel olarak bilinmeli ve hangi platformda mantıklı olduğu görülmeli.
  - Kullanıcı (21:08): **Editor yeterli** (görüntü kalitesi tasarım aşamasında irdelenecek); aynı isim/kayıt konusu oynama zamanı gelince hatırlatılacak (kalıcı hafıza); yeni bölümler eklenirken geliştirici modu fikri (§9 konu 6b). Yiğit'le birlikte içeriği anlamak için kısa liste + görsel istendi.
  - [x] **Feature özeti sayfası (2026-12-03):** 31 mekanik, tek cümlelik kural (oyundaki metin), 5 grup, platform notu, her bölge için anlatım + 1. bölüm ekranı. Ekranlar kopyada çekildi: Efe'nin `SandboxPreview.Capture`'ını bütün bölgeler için çağıran yerel ek `Efe-TestAlani\Assets\_Cloudora\Editor\Sandbox\BahadirOnizleme.cs` (yalnız kopyada, push kapalı) → 62 PNG `Efe-TestAlani\Logs\SandboxPreview\tum\`. Ana oyun kaydına dokunulmadı (dosya tarihi 2026-10-19). Artifact: `https://claude.ai/artifact/BHDhFQgQJm9d5cSqtuBTXk` (özel; paylaşım sayfanın Share menüsünden). Kalıcı kopya ve üretici: `C:\Dev\ClaudeProjects\Android-Cloudora\Efe-TestAlani\_ozet\` (`efe-test-alani.html`, `img\`, `efe_ozet_uret.py`, `efe_ozet_sablon.html`).
  - [ ] Kullanıcıyla oynama yolu: Editor Play Mode (Test Alanı düğmesi) ve/veya ayrı paket adlı APK (`com.yigityvz.cloudora.efetest`, telefonda ana oyunun yanında) — kullanıcı seçer.
  - [ ] Kullanıcı + yigityvz feature'ları oynayıp beğenilenleri seçer → `kararlar.md`.

## Faz 2F — Fizibilite (ERTELENDİ, 2026-12-03): feature başına alt araç klasörleri (kullanıcı fikri, 2026-12-03)
- **Kullanıcı (2026-12-03 20:29) — çerçeve:** Yeni temalar gelecek; temalarla birlikte yeni bulutlar ve yeni feature'lar (ör. bir bulut/tahta komple donar, X koşulunda açılır). Bunlar oyuna **bir eksen boyunca** eklenecek ve **birbiriyle örtüşmeli; birbirinden bağımsız değiller**. → Fizibilite yalnız "feature başına ayrı kopya" değil, **feature'ların aynı tahtada birlikte çalışabilmesini** (birleşim, etkileşim, sıra) de incelemeli.
- **"Araç" (kullanıcı teyidi, 2026-12-03):** bölümleri tasarladığı kısmın tamamı — sanal oyuncular dahil her şey: `Editor/V41LevelBuilder.cs`, `Editor/V3LevelTool.cs`, `Editor/LevelCandidateFactory.cs`, `Editor/LevelCandidateSelector.cs`, `Scripts/Level/PuzzleSolver.cs` (ölçüm, düşünmeden / 2 / 3 hamle ileri bakan sanal oyuncular, puan), `Scripts/Level/V3LevelPlan.cs`, `BoardFrame`, veri çıktısı `V3LevelData.Generated.cs` ve testleri (`V3LevelBuildTests`, `LevelToolTests`).
- Soru: Bu araç değiştirilmeden (bozulmadan), her feature için ayrı klasörde türetilmiş bir alt araçla bölüm üretmek/ölçmek mümkün mü; ana oyun akışı ve v4.1'in 100 bölümü etkilenmeden.
- İncelenecek: aracın genişleme noktaları (kurallar, puan, takılma, havuz, veri çıktısı), feature'ların ihtiyacı (Faz 1b'deki liste: yeni kural mı, yeni element mi, yeni ekran mı), Unity'de ayrı klasör/asmdef/menü ile izolasyon, ortak çekirdekte değişiklik gerekip gerekmediği, test ve veri ayrımı (`GeneratedDataMatchesBuilder` korunur mu).
- Ek inceleme (örtüşme): feature'lar birleşince çözücü/sanal oyuncu ölçümü (kural eklentisi tahtanın durum uzayını nasıl değiştirir), modifier altyapısının (`Scripts/Modifiers/` — Frozen, Locked, Fog, Wind, Night, Rainbow kodda var, 1–100'de kullanılmıyor) bu eksene uygunluğu, temaya bağlı açılma sırası.
- Çıktı: fizibilite raporu (yapılabilir / şartlı / yapılamaz, feature türüne ve birleşimine göre), önerilen klasör yapısı (ör. ortak çekirdek + feature modülleri + tema birleşimleri), riskler, tahmini iş; kod yok.
- Bitti: kullanıcı raporu gördü ve yöntem kararını verdi.

## Faz 2 — "Oyun akışını değiştirmiyor" doğrulaması (statik)
- Efe'nin dalının bizim tabana (v4.1 `5cae26a` / ekip `main`) göre farkı: hangi dosyalar, ana akış dosyalarına (`PuzzleController`, kayıt, ilerleme, bölüm verisi, UI akışı) dokunuyor mu; Test Alanı kapalıyken ana oyun aynı mı.
- Bitti: dosya dosya fark tablosu + risk listesi kullanıcıya sunuldu.

## Faz 3 — Çalıştırarak doğrulama (onayla)
- Geçici yan dal ya da ayrı kopya (kullanıcı seçer); Unity testleri + kalibrasyon (ana oyunda 100/100 aynı mı) + Efe'nin APK'sı ya da build'i telefonda yan yana.
- Bitti: test sonuçları log'da; ana oyun farkı yok / var (ayrıntılı).

## Faz 4 — Kullanıcının Test Alanı'nda feature seçmesi
- Kullanıcı oynar, "şu güzel, bu güzel" listesi çıkar; Claude logdan doğrular ve seçimleri kararlar dosyasına yazar.
- [x] Bitti (2026-12-03 22:12–22:22, oynanmadan, özet sayfasından): seçilen / elenen liste `kararlar.md` 22:12:50.

## Faz 5 — Seçilenlerin bizim hatta alınması (ayrı karar)
- Seçilenler nasıl ve hangi versiyonla alınır; v4.2 / v5 kararı; push ayrı onay.
- Bitti: kullanıcı kararı + plan.

## Ayrıca (fazlardan bağımsız, sırası kullanıcıda)
- yigityvz'in 2026-11-24 değişiklikleri (ekip `main` tabanı, ekip belgeleri, `Docs/SONRAKI_ADIMLAR.md`, `PROJE_HAFIZASI.md`'ye eklenen satırlar → yereldeki değişikliklerle çakışma olasılığı) — Faz 1'den önce ya da sonra okunabilir.
- `CLAUDE.md` açık maddeleri: amaç satırı (inceleme sonrası), yeni tetikler (ör. Test Alanı dokümanı, `SONRAKI_ADIMLAR.md`).
