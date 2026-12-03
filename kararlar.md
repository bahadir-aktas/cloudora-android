# Kararlar — Cloudora

Önemli tasarım ve çalışma kararları: karar, gerekçe, değerlendirilen seçenekler, onay durumu.
Biçim: `## [YYYY-MM-DD HH:MM:SS İstanbul (UTC+3)] <başlık>` + maddeler; **en yeni kayıt en üstte** (kapanış betiği bu biçimi ve sırayı denetler). Saat mesajdaki "Istanbul saati" satırından alınır.
Yeni kural: genel kapsamdaysa `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kurallar.md`'ye, belirli bir işe/dosyaya özgüyse ilgili dosyaya yazılır; karar kaydı her durumda buraya da düşülür (iki yerde bulunmasında sakınca yok — kullanıcı, 2026-12-03).

---

## Kararlar nerede (bu dosya oluşturulmadan önceki kararlar ve ayrıntılar)
2026-12-03'ten önceki kararlar tek bir dosyada değil; aşağıdaki yerlere dağılmış durumda. Bir kararın gerekçesini ararken önce buraya bak, sonra ilgili dosyaya git.

| Nerede | Ne işe yarar / hangi kararlar orada |
|---|---|
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\ClaudoraRelease.md` | **Bütün kararların zaman sırasıyla ham kaydı** (2026-10-12'den beri; en yeni üstte). Kullanıcının sözleri, değerlendirilen seçenekler, test tabloları. Bir kararın "neden"ini en ayrıntılı burada bulursun; tarihle ara (grep `## 2026-10-19` gibi). |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\V41_TASARIM.md` | **Güncel oyun tasarımı kararları (v4.1):** başarısızlık kuralı (yalnızca No Moves), bölüm yapısı, puan formülü ve eğrisi, takılma deseni ve aralıkları, düşünen oyuncu sınırları, No Moves ≥ 4, havuz boyutları, ileride yapılacaklar (§11). Bölüm/zorluk sorusunda ilk adres. |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\crVersion.md` | **Versiyon kararları:** her versiyonun (v1 … v4.1) kapsamı, neden versiyon olduğu, commit/etiket, doğrulama, bilinen sorunlar. |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\PROJE_HAFIZASI.md` | §2 projeye özgü çalışma kuralları (versiyon, push, satır sonları, oyun metni); §5 güncel oyun kuralları; §7 bölüm tasarımı özeti; §9 karar bekleyen açık konular. |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\IOS_FARKLARI.md` | v4 (iOS uyarlaması) kararları: iOS ile v3.2 arasındaki çelişkiler Ç1–Ç10 ve hangisinin seçildiği (v4.1'de Ç1 ve Ç3 değişti). |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\V3_BOLUM_VE_ZORLUK_TASARIMI.md`, `V3_SABLON.md` | **Tarihçe:** v3/v3.2 zorluk ve Karıştır (Shuffle) kararları (§6, §6b, §11b–11l, §14–15). v4.1'de bölümler yeniden kuruldu; sadece geçmiş gerekçe için. |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\TEMA_ATLASI.html`, `COIN_EKONOMISI.html` | 101–500 dünyaları ve coin ekonomisi: seçenekler ve çakışmalar; **karar kullanıcıda bekliyor** (sayfadaki "Seçimlerimi kopyala"). |
| `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kurallar.md` | Genel çalışma kuralları (bu dosyadaki genel kararların uygulanabilir hali). |
| `%USERPROFILE%\.claude\projects\C--Dev-ClaudeProjects-Android-Cloudora\memory\` | Claude'un kalıcı hafızası (yalnız bu makinede): kullanıcı tercihleri ve kuralların gerekçeli kısa kayıtları; her oturumda otomatik yüklenir. |

### Genel kapsamlı eski kararlar (kurallar.md'de uygulanmış hali var)
| Tarih | Karar | Gerekçe / kaynak |
|---|---|---|
| 2026-10-12 | Promptlar uygulanır; gerçek karar noktalarında onay istenir. | Kullanıcı: "karar alman gerektiğinde benden onay al". → kurallar 1–2 |
| 2026-10-12 | Her işlem tarih-saatle log'a (ClaudoraRelease.md), Türkçe, en yeni üstte. | İzlenebilirlik. → kural 10 |
| 2026-10-12 | Hızlı art arda basmalar kasıtlı buton testidir; zorluk sayılmaz, sorulur. | Yanlış "L9 zor" yorumu düzeltildi. → PROJE_HAFIZASI §2 |
| 2026-10-13 | Oyuncunun gördüğü metinde 3–4 somut seçenek sunulur. | "Sky Is Full" seçimi. → kural 2 istisnası |
| 2026-10-13 | Fark edilen her tutarsızlık, küçük de olsa, bildirilir. | Kullanıcı: "bu tarz conflictler için bana daima bildir". → kural 9b |
| 2026-10-14 | Push yalnızca **her seferinde yeni ve açık onayla**; iki hedef birlikte; force yok. ClaudoraRelease.md git'te, versiyonla commit'lenir. | Kullanıcı: "benden her zaman onay al". → kural 1, PROJE_HAFIZASI §2 |
| 2026-10-15 | Her oturum başında PROJE_HAFIZASI okunur; her push öncesi hafıza güncellenip commit'lenir. | Tekrar öğrenme olmasın. → kural 14, PROJE_HAFIZASI §2 |
| 2026-10-15 | Uzun işlerde yüzde ile ilerleme verilir. | Kullanıcı: "%lik olarak durumu belirt ara ara". → kural 9a |
| 2026-10-15 | `paylasim\DEVRALMA.md` bilerek güncellenmez; tutarsızlık sayılmaz. | Eski dosya. → PROJE_HAFIZASI §2 |
| 2026-10-17 | Efe'nin APK'ları (`..\Efe - APK lar`) yalnızca incelenir; onaysız hiçbir şey projeye eklenmez. | Kullanıcı: "asla ve asla benim versiyonumun üstüne eklemeyeceksin". → PROJE_HAFIZASI §2 |
| 2026-10-19 | Dış kaynağı kullanıcı verir; Claude kendisi bulup klonlamaz. Saat tahmin edilmez, komutla/hook'tan alınır. | Yanlış repo incelendi; tahmini saatler düzeltildi. → kurallar 1, 10 |

---

## [2026-12-03 22:26:13 İstanbul (UTC+3)] Feature tasarımı: "yapmak için yapmayacaksın"
- **Karar (kullanıcı):** feature'lar ileride (ayrı oturumlar, yakın tarih) Claude ile birlikte tasarlanacak; bu oturumda konuşulanlar (22:12:50 kaydı) o tasarımda esas. Temel ilke: **"yapmak için yapmayacaksın"** — her feature'ın gerçek bir oynanış amacı olmalı.
- Yazıldığı yerler: kalıcı hafıza `feature-direction.md` (projeye özgü yön), `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md` "Ne zaman ne okunur" (feature tasarlanacaksa), `Docs\PROJE_HAFIZASI.md` §0 ve §9 konu 1, `Docs\PLAN_EKIP_INCELEME.md` DURUM.
- Onay: kullanıcı (22:26:13 mesajı).

## [2026-12-03 22:12:50 İstanbul (UTC+3)] Efe'nin feature'ları: kullanıcı + yigityvz ilk değerlendirmesi
- **Kaynak:** kullanıcının yapıştırdığı "Yiğit - Bahadır yorum" notu (numaralar özet sayfasındaki kart numaraları). **Düzeltme (kullanıcı, 22:22):** "9-prizma" yanlış yazılmış; beğenilen **8 Prizma**, 9 Çisenti **beğenilmedi**.
- **Düzeltmeler ve netleştirmeler (kullanıcı, 22:22):**
  - **Düşünen oyuncu yaklaşımı korunur.** Claude'un "elenenlerde zorluk ileriyi planlamaktan/stratejiden geliyor" çıkarımı yanlıştı: v4.1'in düşünen oyuncu (2–3 hamle ileri bakma, tuzak) anlayışı oyunun parçası; eleştirilen, Efe'nin mekaniklerinin getirdiği **farklı bir düşünce yapısı / ayrı oyun modu** gibi strateji.
  - **İnce Bulut** düşünülebilir, olabilir.
  - **Fırtına Sayacı** genel değil, belki **temaya özgü bir kural**; illa bölümü bitirmesi gerekmez, ne olabileceği ayrıntılı düşünülmeli; mantıklı ve oynanış amacı olmalı. 30–40–50 bölüm boyunca oyunu bitiren, dengesiz bir şey olursa sıkar.
  - **Ölçüt keskin olmamalı:** Claude'un önerdiği "feature testi" çok kısıtlayıcıydı (gördüğümüz örnekler saçma olduğu için öyle çıktı). Kararlar tasarımı **yönlendirmeli, sınırlandırmamalı**; yalnız birkaç şeyde sınır çizilir.
  - **31 feature'ın hepsine bakıldı**; yalnız beğenilenlere yorum yazıldı (önceki "bazılarına hiç bakmadık" ifadesi "dikkate değer bulmadık" anlamındaydı).
  - **Şu an uygulama yok;** kullanıcı konuşulanları oturum açıkken bildirdi.
- **Ayrım:** genel özellik / temaya özgü özellik olarak ayrılmalı; ileride birleşir.
- **Engel ve kilit:** 11 Mühürlü Bulut — kesin olmalı · 12 İnce Bulut — olabilir, tasarımı ayrıntılı düşünülmeli (soru: 11 ve 15 varken 12'nin esprisi ne? — Claude'un cevabı: engel değil kısıtlı yardımcı; 2 boş ile 1 boş arasında "1,5 boş" zorluk basamağı) · 15 Fırtına Sayacı — ilk notta "genel özellik"; 22:22'de "belki temaya özgü, bitirmesi şart değil, ayrıntılı düşünülecek" (yukarıda).
- **Havayı değiştiren:** 4 Hortum — algoritma iyi tasarlanırsa eklenir, beğenildi · 8 Prizma — her türlü eklenir, algoritma önemli · 13 Ayna, 14 Değirmen — denenmeli, şu an olumsuz.
- **Sıra ve zaman:** 19 Bülten — bakılmalı · 24 Nefes Alan Bulut — denenebilir, yaratıcılık/vizyon katılmalı.
- **Elenen:** "Tüpler arası" grubunun tamamı; "Farklı oynanış" grubunun tamamı (bu kadar şeyin birlikte gelmesi düşünülemez); yorum yazılmayan diğerleri (hepsine bakıldı).
- **Bizim kodda karşılığı olanlar (bilgi, Claude):** `Locked` ≈ 11 Mühürlü (kodda hazır, 1–100'de kullanılmıyor); bölüm aracı/çözücü modifier'ları henüz hesaba katmıyor — feature eklenirken asıl iş bu.
- **Genel ilke (kullanıcı):** kitle her yaştan; oyunun özündeki mantık (bulut taşıma) korunmalı; karmaşıklık artmamalı, ufak bir zorluk getirmeli; çoğu "yapmak için yapılmış", bir kısmı stratejiye dönüyor; çoğu ayrı bir oyun modu gibi, farklı düşünce yapısı istiyor — istenmiyor. Oyunun mantığı aynı kalacak; temaya özgü ufak değişiklik.
- Onay: kullanıcı + yigityvz (22:12 mesajı). Claude'un çıkarımı ve önerisi kullanıcıya sunuldu (karar değil).

## [2026-12-03 21:23:15 İstanbul (UTC+3)] Test Alanı'nın görülme biçimi ve özet sayfası kararları (20:53–21:20)
- **Temalar ve Efe'nin eksik dosyaları Slack'te;** kullanıcı getirecek (20:53). Kendiliğinden aranmaz.
- **Nasıl oynanacağı sonra; önce içerik genel olarak bilinsin** (20:53). Amaç: yigityvz'in isteğiyle "Efe ne yapmış" (21:00).
- **Editor yeterli** (21:08): önemli olan fikri görüp beğenmek; oyun içi kalite ve görüntü, bölüm tasarımında irdelenecek. Seçenekler: telefon APK (önerilmişti) · Editor (seçildi) · ikisi.
- **Kayıt adı paylaşımı oynamadan önce hatırlatılacak** (21:08; kalıcı hafıza). **Geliştirici modu** (yalnız yeni bölümleri oynamak, ilk 100'ü atlamak) fikir olarak not (PROJE_HAFIZASI §9 konu 6b).
- **Feature özeti sayfası** (21:08 isteği): liste + görsel; biçim Claude'a bırakıldı. 21:16: Claude'un eklemeleri Efe'nin içeriğinden ayrı ve işaretli olmalı → kural cümleleri birebir alıntı, eklemeler "Ekleme" etiketi ve kesikli çerçeveyle. Bunun genel kural olarak `kurallar.md`'ye eklenmesi ("başkasının içeriği ile Claude'un eklemesi her belgede ayırt edilir") **önerildi, kullanıcı kararı bekliyor**.
- Onay: kullanıcı (20:53–21:20 mesajları).

## [2026-12-03 20:46:37 İstanbul (UTC+3)] PR yalnız oyun değişince; Test Alanı ayrı test kopyasında; tasarımcının temaları
- **PR kuralı (projeye özgü → `Docs\PROJE_HAFIZASI.md` §2):** `main`'e PR yalnız oyun değiştiğinde. Kullanıcı: "maine pr açılması gereken durum oyunun değiştiği durumlar". 2026-12-03 push'u (docs) için PR açılmadı.
- **Test Alanı:** Efe'nin bölüm tasarımı önemsiz; beğenilen feature ileride kendi algoritmamızla ve zorluk dengesiyle eklenecek. Şimdi yalnız test için; "oyundan ayrı bir yere eklemen elzem. yanlışlıkla bile olsa karışmamalı."
  - Seçenekler: ayrı klasörde bağımsız klon, push kapalı (seçildi — tam yalıtım) · bizim repoda ayrı dal (dal değiştirirken karışma riski) · ayrı worktree (`.git` ortak).
  - Sonuç: Faz 2 ve 2F ertelendi; yeni Faz T (`Docs\PLAN_EKIP_INCELEME.md`).
- **Tasarımcı arkadaşın temaları oyuna eklenecek** (not; §9 konu 6a). Efe'nin görselleri tasarımcının olabilir (kullanıcı tahmini).
- Onay: kullanıcı ("engelleyecek bir şey yoksa başla").

## [2026-12-03 20:37:05 İstanbul (UTC+3)] Repo CLAUDE.md silindi; 2026-12-03 çalışması commit'lendi
- **Karar:** yigityvz'in repo kökündeki `CLAUDE.md`'si silinir. Kullanıcı: "yiğitin claude md si zaten efe için yazıldı. önemi yok. silebilirsin bile. uygun notla." Not: `Docs\PROJE_HAFIZASI.md` §0A ve §2, commit mesajı. Diğer ekip dosyaları silinmez (yalnız yok sayılır).
  - Yan etki (kullanıcıya söylendi): README, EKIP_ONBOARDING, DOSYA_OKUMA_HARITASI'ndaki `CLAUDE.md` bağlantıları boş kalır; bilerek dokunulmadı, `main`'e PR'da yigityvz görür.
- **Commit:** "tamamsa commitle" → bugünkü belge/kural çalışması tek docs commit'i (etiket yok — versiyon değil; push ayrı onay). Commit dışı (kural): `ProjectSettings.asset`, URP ayarı, `Docs/Cloudora 1–100 Şablonu.html`.
- Onay: kullanıcı (20:37:05 mesajı).

## [2026-12-03 20:29:03 İstanbul (UTC+3)] Yerel dal ileri sarıldı; repo CLAUDE.md yüklenmesi kapatıldı; araç tanımı; feature'lar örtüşür
- **İleri sarma:** kullanıcı "güncelle" → `git merge --ff-only upstream/cloudora-bahadir` (`5a838a1` → `189cb0d`). Seçenekler (sunulmuştu): ff-only (seçildi; PR'da yigityvz'in dosyaları silinmiş görünmez) · içeriği almadan birleştir (PR'da silme görünür) · hiç almamak (push reddedilir).
- **Repo `CLAUDE.md`:** silinmez; yüklenmesi yerel ayarla kapatıldı (`claudeMdExcludes`, `.claude\settings.local.json`, git dışı). Kaynak: Claude Code resmi belgesi (alt klasör CLAUDE.md'leri, o klasörde bir dosya okununca yüklenir; `claudeMdExcludes` glob ile hariç tutar). Kullanıcının önceki "okumasını engelle" talimatı.
- **Araç tanımı (kullanıcı):** "bölümleri tasarladığım bütün kısım, sanal oyuncu vs her şey dahil".
- **Feature'lar bağımsız değil (kullanıcı):** temalarla gelen yeni bulutlar/feature'lar bir eksende eklenecek ve birbiriyle örtüşmeli. Faz 2F kapsamına birleşim/etkileşim eklendi.
- Onay: kullanıcı (20:29:03 mesajı).

## [2026-12-03 20:25:07 İstanbul (UTC+3)] origin push sürer; Test Alanı planı devralınıyor (feature başına alt araç)
- **origin main push devam eder** (kullanıcı: "evet bu devam edecek"). Akış: `upstream` `cloudora-bahadir` + `origin` `main` push → `upstream` `main`'e PR (yigityvz onaylar).
- **`189cb0d` açıklaması:** dal kullanıcının; o commit'i kullanıcı kendisi GitHub'da birleştirmiş (PR #2, 2026-11-24). Yerel yalnız geride. Yeni öneri (sunuldu, karar bekliyor): bir sonraki commit öncesi `--ff-only` ileri sarma; repo `CLAUDE.md`'nin yüklenmesini ayarla engelleme.
- **Test Alanı:** kullanıcı + yigityvz Efe'nin planını devralıyor; beğenilen feature'lar kullanıcının versiyonuna, kullanıcının aracını bozmadan, feature başına ayrı alt araç klasöründe özelleştirilerek eklenecek. Fizibilite araştırması planlandı (Faz 2F); başlatma onayı bekliyor.
- Onay: kullanıcı (20:25:07 mesajı).

## [2026-12-03 20:18:14 İstanbul (UTC+3)] Push akışı: cloudora-bahadir + main'e PR; Efe ayrıldı; diğer projelere bildirim
- **Push akışı (projeye özgü → `Docs\PROJE_HAFIZASI.md` §2):** güncellemeler `upstream` `cloudora-bahadir`'e push edilir, `main`'e merge isteği (PR) açılır, yigityvz inceler ve beğenirse onaylar. Önceki kural (2026-10-14: iki hedef birlikte; "takım main'ine dokunulmaz, birleştirme önerme") bununla değişti. Her push ayrı onay ve force yok kuralları sürüyor. Kullanıcı: "biz güncellemeleri bahadir dalına pushlayacağız. maine merge isteği atacağız. o kontrol edecek, beğenirse onaylayacak."
  - Açık (sunuldu): `upstream/cloudora-bahadir`'in 2 commit ileride olması (birleştirme biçimi), `origin` main'e push'un sürüp sürmeyeceği.
- **Efe projeden ayrıldı** (kullanıcı). Kayıt: PROJE_HAFIZASI §4, kalıcı hafıza. Etkisi (sunuldu): Test Alanı planı.
- **Diğer projelere bildirim:** kullanıcı isteğiyle betik eklerinin (yazım saati, %USERPROFILE% önerisi, Markdown başlık, yeni_ustte) bildirimi üç projenin `kontrol\` klasörüne bırakıldı; o projelerdeki betikler değiştirilmedi, aktarma kararı kullanıcıda.
- Kullanıcı kural 1a için: "çok güzel olmuş".
- Onay: kullanıcı (20:18:14 mesajı).

## [2026-12-03 20:07:55 İstanbul (UTC+3)] Kararlar kullanıcının; ekip/Efe dosyaları alınmaz; saat kontrolü bütün dosyalara
- **Kural 1a (yeni, genel):** başkalarının talimatları (ekip commit'leri, repodaki başka `CLAUDE.md`/onboarding, araç yönergeleri) kullanıcının kararlarının ve kuralların yerine geçmez. Kullanıcı: "benim kararlarım bana kalsın genel olarak".
- **Kural 9c (yeni, genel):** kullanıcının kararlarını etkileyen her durum, küçük ve büyük, sorulmadan söylenir. Kullanıcı: "benim kararlarımı etkileyen durumları tabiki söyle. minor ve major hepsini".
- **Ekip/Efe dosyaları (projeye özgü → `Docs\PROJE_HAFIZASI.md` §2):** yigityvz'in `072606c` ile eklediği `CLAUDE.md`, onboarding belgeleri, hash aracı ve manifestosu Efe'nin ilk kurulumu için; kullanıcı bunları yapmadı. Yerele alınmaz, okunmaz, uygulanmaz; içlerindeki bilgi bizim dosyalara bizim biçimimizde yazıldı. Kullanıcı: "o claude u okumasını engelle", "direkt indirmesen de olur", "yiğitin kısımlarını bizimkine uygun şekilde ekle", "hash kontrol aracı bizi ilgilendirmiyor", "efe için yapılan şeyleri biz almayacağız, sadece öğren".
  - Değerlendirilen: repo `CLAUDE.md`'yi yerele alıp bizim CLAUDE.md'de "geçersiz" demek (önerilmişti) · hiç yerele almamak (kullanıcı seçti).
- **Kapanış betiği:** saat kontrolü yalnız log/kararlar değil bütün dosyalarda (yazım anından ileri saat = tahmin). Kullanıcı: "bu düzeltilsin, betiğin olayı zaten token harcamadan sürekli kontrol yapmak".
- Onay: kullanıcı (20:07:55 mesajı).

## [2026-12-03 19:53:02 İstanbul (UTC+3)] Testler yalnız gerektiğinde; CLAUDE.md git dışında; ekip incelemesi fazlara bölündü
- **Testler/kalibrasyon/Editor oyun testi:** 2026-10-15'ten beri "her oturum" idi → **yalnız gerektiğinde** (kod, bölüm verisi, build ya da oynanış değişecekse işten önce ve sonra). Seçenekler: (a) açılışta her zaman, (b) yalnız gerektiğinde (seçildi, önerilen), (c) olduğu gibi bırak. Gerekçe: her seferinde ~10 dk + sonuç okuma tokenı; belge/inceleme oturumlarında bir şey kanıtlamıyor. Yer: `Docs\PROJE_HAFIZASI.md` §1 adım 8–9 (projeye özgü, kural 11a), `CLAUDE.md` açılış adımı 4, kalıcı hafıza.
- **CLAUDE.md git dışında kalır**; başka makine/bulut için aynı yönlendirme `PROJE_HAFIZASI.md` §1'de (önerilen, seçildi).
- **CLAUDE.md amaç satırı** ekip incelemesinden sonra yeniden ele alınacak; **yeni tetikler** inceleme sırasında eklenecek.
- **Ekip incelemesi fazlara bölündü** (kural 5): `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\PLAN_EKIP_INCELEME.md` — Faz 0 çerçeve doğrulaması, Faz 1 Efe'nin Test Alanı dokümanını okuma (bugünün hedefi), Faz 2 statik akış doğrulaması, Faz 3 çalıştırarak doğrulama, Faz 4 feature seçimi, Faz 5 alma kararı. Kullanıcı şartı: Test Alanı **oyun akışını değiştirmemeli**.
- Onay: kullanıcı ("2 b olsun", "3 böyle kalsın", "1'e bakarız", "bu işleri fazlara böl").

## [2026-12-03 19:43:06 İstanbul (UTC+3)] Üç yeni kural: kuralın yeri, "sun ve bekle", kendiliğinden tam rapor
- **Karar:** `kurallar.md`'ye 11a (genel kapsamdaki kural kurallara, belirli işe özgü olan ilgili dosyaya; kararlar dosyasına her durumda kayıt), 2a ("sun, sonra karar veririz" denince sadece sun ve bekle; başka onaya dayanarak uygulama) ve 2b (çok talimatlı iş bitince yapılan/eksik/yarım/kendi yorumuyla yapılanı sorulmadan raporla) eklendi.
- Gerekçe: 11a önce sadece başlık notuydu, kural değildi. 2a–2b: çerçeve kurulumunda karşılaştırma sunulup kullanıcının dönüşü beklenmeden uygulandı; eksik ve sapmalar ancak kullanıcı "her şeyi yaptın mı?" diye sorunca söylendi. Kullanıcı: "kafana göre yapma. bunu ben sormasam söylemeyecektin."
- Kullanıcının o maddelere itirazı yok; yapılan uygulamalar kalıyor.
- Onay: kullanıcı ("onu kural olarak ekle", "kurallara bunu da ekle").

## [2026-12-03 19:28:53 İstanbul (UTC+3)] Kapanış betiği uyumu, dosya konumları, açık konular biçimi
- **Karar 1 — betik uyarlanır:** Kapanış betiğine (kaynak `C:\Dev\mikrodenetleyiciProje\kontrol\`, 66 test) üç ek: (a) `## [...]` Markdown başlığı tanınır, (b) `ayar.json` `"yeni_ustte": true` ile en yeni kayıt üstte sırası denetlenir, (c) log'daki `%USERPROFILE%` ev klasörü sayılır. TDD ile; 76 test + senaryo 12/12 · 12/12 · 2/2.
  - Seçenekler: betiği uyarla (seçildi) · biz betiğe uyalım (kayıtlar sona, kişisel tam yol takım reposuna gider) · ayrı log.md başlat (takımla paylaşılan kayıt kopar).
  - Gerekçe: alışkanlık (en yeni üstte) ve gizlilik (kişisel yol repoya gitmez) korunur. Betik artık kaynaktan farklı; kaynaklara geri aktarılıp aktarılmayacağı açık konu (PROJE_HAFIZASI §9).
- **Karar 2 — konumlar karma:** git dışı yerel: `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\` (oturum kaydı bu klasöre bağlı, betik doğal bulur). Repoda: `Cloudora\kurallar.md`, `Cloudora\kararlar.md`; log = `Cloudora\ClaudoraRelease.md`; son durum/açık konular = `Cloudora\Docs\PROJE_HAFIZASI.md` §0/§9.
  - Seçenekler: karma (seçildi) · hepsi repoda (betiğe ek ayar gerekir, kontrol dosyaları takım reposuna gider) · hepsi git dışı (kurallar başka makineye gitmez).
- **Karar 3 — açık konular §9 içinde:** ayrı `acik-konular.md` açılmaz; §9 konu konu "kalınan yer + okuma yolu" biçimine çevrilir, §0 oraya yönlendirir.
  - Seçenekler: §9 içinde (seçildi) · ayrı dosya.
- Onay: kullanıcı (üç soru, üçünde de önerilen seçenek).

## [2026-12-03 19:25:23 İstanbul (UTC+3)] Genel çalışma çerçevesinin projeye kurulması
- **Karar:** Kullanıcının genel çerçevesi ("Claude başlangıç metni", masaüstündeki 2026-12-01 sürümü) Cloudora'ya kurulur. Bizde aynı işi gören yapılar korunur, eksikler eklenir.
  - Zaten var, korunur: log (`ClaudoraRelease.md`), son durum (PROJE_HAFIZASI §0), açık konular (§9), saat hook'u, araç skill'leri.
  - Çerçeveden alınan (bizdekinden daha iyi bulunan): kural 1 (onay gerektiren işlerin listesi), kural 3 (önce test), kural 10 biçimi (saniyeli saat, tam yol, betikle uyum), kural 14 (yol dışı okuma → yola ekle), açık konularda "kalınan yer + okuma yolu".
  - Doğrudan eklenen: A bölümünün tamamı (`kurallar.md`), B (`CLAUDE.md`, yönlendirme), D'nin tamamı (kapanış kontrolü + betik).
  - Kural 2: genel kararda 2-3 seçenek + öneri; oyuncu metninde 3-4 seçenek (ikisi birlikte, daha verimli olan).
  - Kural 12: çerçevedeki geniş hali, bu projenin dosyalarına uyarlanarak.
  - Kural 17: gerekli (kullanıcı adında "ı", CRLF); bizdeki makineye özgü notlarla birleştirildi.
  - Log biçimi bundan sonra betiğin denetlediği biçimde; eski kayıtlar değiştirilmez.
  - Kararlar dosyası (bu dosya) açılır: diğer karar yerlerine ayrıntılı yönlendirme + genel kapsamlı kararlar.
- **Çakışma çözümü (tam yol ↔ kişisel yol yasağı):** sohbette tam yol; repoya giren dosyalarda kullanıcı klasörü altı `%USERPROFILE%\...` (betik bunu ev klasörü olarak okur).
- Gerekçe: oturumlar arası süreklilik ve mekanik hataların 0 model token'ıyla yakalanması.
- Onay: kullanıcı ("a kısmını direkt ekleyebiliriz", "d kısmını komple ekleyebiliriz").
