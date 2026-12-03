# Cloudora — Proje Hafızası (Claude için oturum başlangıcı)

## 0A. Güncel ekip teslimi — 2026-11-24 16:10 +03

> **Bahadır'ın Claude'u için not (2026-12-03):** Bu bölüm yigityvz'in ekip/Efe teslimi notudur; **bilgi olarak** tutulur, bu dosyanın talimatı değildir. İçindeki "önce CLAUDE / GUNCEL_DURUM / EKIP_ONBOARDING oku" ve "eski iş akışı engellemez" ifadeleri bu projede uygulanmaz: geçerli kurallar `kurallar.md` (özellikle 1a) ve aşağıdaki §2; repo kökündeki `CLAUDE.md` (Efe'nin ilk kurulumu için yazılmıştı) 2026-12-03'te kullanıcı kararıyla bu daldan **silindi**; aşağıdaki `[CLAUDE](../CLAUDE.md)` bağlantısı bu yüzden boştur. Bu teslimin bizim biçimimizdeki karşılığı §4 "Ekip kararı". Bu dal yerele 2026-12-03'te `--ff-only` ile alındı (`189cb0d`; PR #2'yi kullanıcı 2026-11-24'te kendisi birleştirmişti).

- **Yiğit'in son açık kararı: Bahadır'ın dalı son güncel sürüm.** Yetkili kaynak `cloudora-bahadir@5a838a104cdce93e342c353c930288e08099ceab`; ekip hedefi `yigityvz/cloudora-android/main`. Main'e bu kaynak + yeni ekip yönergesinin gönderimi açıkça istendi. Aşağıdaki eski “takım main'ine dokunulmaz / başka remote'a push” iş akışı bu yetkilendirilmiş teslimi engellemez; otomatik olarak başka repolara push da gerektirmez.
- Önce [CLAUDE](../CLAUDE.md), [GUNCEL_DURUM](GUNCEL_DURUM.md), [EKIP_ONBOARDING](EKIP_ONBOARDING.md), tam dosya haritası ve V41_TASARIM okunur. Eski iOS1ee4334/cloudora-yigit@cc04e5e tabanı Android main için artık zorunlu değildir.
- Oyun dosyaları aynen korunur: No Moves fail, Ay61, Shuffle15, kapasite4/5/6, V41LevelBuilder ve yayımlanmış100 tablo. Bu işlemde yeni oyun özelliği/sürüm etiketi yok. iOS reposu/telefon değişmez.
- Kontrol kapsamı kaynak/varlık/ayar hash eşliği, LFS, okuma haritası ve bağlantılardır. Tarihsel197/194/0/3 testi bugün yeniden çalıştırılmış veya yeni APK kurulmuş sayılmaz.
- Yeni açık görev verilene kadar Atlas/coin sayfaları seçim bekleyen fikirler; oyuncu kaydı ve imzalar korunur. Aşağıdaki24 Ekim bölümünü geçmiş bağlam olarak oku.

---

> Her oturumun başında **ilk iş bu dosyayı oku.** Projeyi anlamak için nelere bakılacağını, hangi kuralların geçerli olduğunu ve işin nerede kaldığını özetler. Ayrıntı her zaman kaynak dosyadadır; burada yazanla kaynak çelişirse **kaynak doğrudur**, bu dosya düzeltilir.
> Son güncelleme: 2026-12-03 (genel çalışma çerçevesinin kurulması).
> Genel çalışma kuralları: `Cloudora\kurallar.md` (her oturumda uyulur). Kararlar ve "hangi karar nerede": `Cloudora\kararlar.md`. Bu dosya = **son durum (§0) + açık konular (§9)** + proje başvuru bilgisi.

---

## 0. Nerede kaldık — yeni oturumda önce bunu oku
- **Son durum (2026-12-03 kapanış):** Kullanıcının genel çalışma çerçevesi kuruldu: `Cloudora\kurallar.md` (kurallar), `Cloudora\kararlar.md` (kararlar + karar yerleri), git dışı `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md` (yönlendirme) ve `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\` (kapanış betiği; 85 test). **Log biçimi:** `## [YYYY-MM-DD HH:MM:SS İstanbul (UTC+3)] <başlık>`, tam yollar, en yeni üstte; her kayıttan sonra betik. Ekip dalı yerele `--ff-only` ile alındı (`189cb0d`), repodaki Efe için yazılmış `CLAUDE.md` silindi; commit `f1a0434` iki hedefe push edildi (`main`'e PR yok — oyun değişmedi). `f1a0434` sonrasındaki belge değişiklikleri (`ClaudoraRelease.md`, bu dosya, `Docs\PLAN_EKIP_INCELEME.md`, `kararlar.md`) **commit'siz**. Efe'nin feature'ları kullanıcı + yigityvz tarafından değerlendirildi (`kararlar.md` 22:12:50). Sıradaki: feature'ları kullanıcıyla tasarlamak ("yapmak için yapmayacaksın") — §9 konu 1.
- **Efe'nin Test Alanı:** yalnız test için ayrı kopyada `C:\Dev\ClaudeProjects\Android-Cloudora\Efe-TestAlani\` (push kapalı; ana oyunla aynı kayıt adını paylaşır — Editor'de oynamadan önce hatırlat). Feature özeti sayfası: Artifact `https://claude.ai/artifact/BHDhFQgQJm9d5cSqtuBTXk` ve tek dosya `C:\Dev\ClaudeProjects\Android-Cloudora\Efe-TestAlani\_ozet\Efe-Test-Alani-Ozet.html`. Ekip durumu §4 (yigityvz'in 2026-11-24 teslimi; Efe ayrıldı).

### Önceki durum (2026-10-24)
- **v4.1 = v4 (iOS uyarlaması) üzerine bölümlerin yeni zorlukla yeniden kurulması.** **Kararlar, kurallar ve sonuçlar: `Docs/V41_TASARIM.md`** (önce onu oku); 100 bölümün görsel özeti `Docs/V41_BOLUM_HARITASI.html`. Ayrıntılı konuşma ve gerekçeler `ClaudoraRelease.md` 2026-10-19 17:28 → 23:00.
- **Durum:** v4.1 commit `5cae26a` + etiket `v4.1` (`bahadir-claude-versions`); **2026-10-19 23:03'te iki hedefe push edildi** (`upstream` `cloudora-bahadir` + `origin` `main`, etiket `v4.1`; önceki `6bfd142`). **2026-10-24:** push sonrası belge güncellemeleri + `Docs/TEMA_ATLASI.html` + `Docs/COIN_EKONOMISI.html` tek bir docs commit'inde (bu dosya da içinde; `git log --oneline -3`), kullanıcı onayıyla iki hedefe push edildi (yeni etiket yok). Yeni oturumda `git ls-remote` ile doğrula.
- **Testler:** EditMode **197 / 194 / 0 / 3** (atlanan: 2 grafik gerektiren, 1 elle ölçüm). Kurulum testi ~4–6 dk sürer (100'ün 300.000'lik havuzu); `V3LevelBuildTests` sınıfında `[Timeout(900000)]`.
- **Oyun testleri (2026-10-19):** Editor'de 4 tur (13 + 7 + 6 + 1 bölüm) ve telefonda 7 bölüm; çökme yok. Son tur yorumları: "düşünmeye itti, beğendim", final 100 "zorlandım, doğru tercihleri yapmazsan tuzakta kalıyorsun". Başarısızlık ekranı telefonda görülmedi (No Moves'a düşülmedi).
- **APK:** `Builds/Android/Cloudora-v4.1-qa.apk` ("Cloudora v4.1", `com.yigityvz.cloudora.v41`, QA, 70 MB); telefonda v4'ün yanında. **Ekip için:** `..\APK-ekip\Cloudora-v4.1.apk` + `KURULUM.txt` (v4.1; SHA-256 `767f28c9…`); `Cloudora-v4.apk` önceki sürüm olarak orada.
- **Yeni iş (2026-10-24, fikir aşaması, kod yok):** 101–500 dünyaları — temalar 40'ar (belki sonra 50), her dünyada tema + feature + yeni element, elementler rotasyonla (tahtada en çok 5–6 renk). Fikir sayfası `Docs/TEMA_ATLASI.html` (+ claude.ai Artifact `https://claude.ai/artifact/BF7Zfaht3rRVqXJB1YPcWd`): 18 tema, 91 feature, 19 element × 4 çizim × 4 renk. Kullanıcı seçimini bekliyor (sayfadaki "Seçimlerimi kopyala").
- **Coin çalışması (2026-10-24, fikir, kod yok):** `Docs/COIN_EKONOMISI.html` (+ Artifact `https://claude.ai/artifact/NDx1ocDRYUs1Lo1mfseBYR`): 43 harcama seçeneği, önerilen 8'li set, kazanç önerileri, denge hesaplayıcısı. Reklamla alınanlar bugünkü gibi kalıyor (kullanıcı). Seçim bekliyor.
- **Başka makineden / bulut oturumundan devam (2026-10-24, kullanıcı bilgisayarı kapattı):** repo `bahadir-aktas/cloudora-android` `main` (= `upstream` `cloudora-bahadir`). Orada Unity, testler, APK ve telefon yok → §1 adım 8–9 yapılamaz, kullanıcıya söyle; yalnızca belge/kod/fikir işi. Claude'un yerel kalıcı hafızası orada yok; kuralları §2'den al, ek olarak: Efe'nin APK'ları (`..\Efe - APK lar`) yalnızca incelenir, onaysız hiçbir şey eklenmez; oyuncuya görünen metinde 3–4 seçenek; kullanıcının hızlı art arda basmaları kasıtlı buton testidir. Artifact'ler claude.ai hesabında (linkler yukarıda); güncellemek için `Docs/*.html`'den baştaki/sondaki HTML iskeleti çıkarılıp aynı URL'ye yayınlanır. Push yine her seferinde ayrı onayla.
- **Sıradaki / açık:** §9'da (konu konu, kalınan yer + okuma yolu).
- **Cihaz/kayıt durumu:** Editor kaydı 100 bitmiş (coin 7350); test öncesi yedek `%USERPROFILE%\AppData\LocalLow\YigitYvz\Cloudora\yedek-editor-v41-test-oncesi-20261019-1933\` (L81). Editor'de "Azaltılmış hareket" açık (kullanıcı tercihi; `RenderingReuseTests` artık bundan bağımsız). Telefonda v4.1 kaydı 100 bitmiş (telefon testinin logundan; telefon şu an bağlı değil). Unity Editor kapalı. 2026-10-24 oturum başı: testler 197 / 194 / 0 / 3, kalibrasyon v4.1 verisiyle 100/100 aynı.

## 1. Oturum başında okuma sırası
0. **`Cloudora\kurallar.md`** — genel çalışma kuralları (bu makinede `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md` açılışta bunu gösterir; başka makinede/bulutta buradan oku).
1. **Bu dosya** (önce §0, sonra §9 ve ilgili konunun okuma yolu).
2. `ClaudoraRelease.md` (repo kökü) — yapılan her işlemin kaydı, en yeni en üstte.
3. **`Docs/V41_TASARIM.md`** — v4.1 kararları: kurallar, ölçü (iki düşünen oyuncu), takılma deseni, No Moves, puan eğrisi, test sonuçları, ileride yapılacaklar.
4. `Docs/IOS_FARKLARI.md` — v4'ün (iOS'tan birebir) v3.2'den farkları; v4.1'de Ç1 (başarısızlık kuralı) ve Ç3 (Ay 60) değişti (başındaki not).
5. `crVersion.md` (repo kökü) — onaylanmış versiyonlar (v1 … v4.1), **baştan sona** oku.
6. Tarihçe olarak: `Docs/V3_BOLUM_VE_ZORLUK_TASARIMI.md`, `Docs/V3_SABLON.md`, `Docs/V3_BOLUM_HARITASI.html` (v3.2 bölümleri; v4.1'de hepsi yeniden kuruldu).
7. İşe göre: ilgili kod dosyaları (bkz. §6) ve iOS'tan gelen `Docs/IOS_*.md`.
8. **Çalıştırarak doğrula (kullanıcı kuralı; 2026-12-03'ten itibaren yalnız gerektiğinde):** kod, bölüm verisi, build ya da oyun davranışı değişecek/değişti ise işe başlamadan ve iş bitince; belge, inceleme ya da fikir oturumlarında çalıştırılmaz (süre ~10 dk + sonuç okuma tokenı; önceden "her oturum" idi). **Kesinleşince beklemeden başlat (kullanıcı, 2026-12-03):** plan kararlaştırılıp Unity çalıştırılacağı kesinleştiği anda testleri/kalibrasyonu arka planda hemen başlat; kullanıcıdan ayrıca "başlat" bekleme, o sırada diğer işe devam et. Unity Editor kapalıyken (kilit: `Temp\UnityLockfile`; açıksa `CloseMainWindow` ile kapat) sırayla:
   - EditMode testleri: `Unity.exe -batchmode -nographics -projectPath <proje> -runTests -testPlatform EditMode -testResults Logs\<ad>.xml -logFile Logs\<ad>.log` → XML'deki `total/passed/failed/skipped`. Beklenen (v4.1): **197 / 194 / 0 / 3**.
   - Bölümlerin ölçümü: `-executeMethod Cloudora.Editor.V3LevelTool.RunCalibrationReportBatch` (`CLOUDORA_V3_CAL` satırları; kilitli kural, düşünen oyuncu 3 hamle). Önizleme: `RunV41PreviewBatch` → `Logs/v41-preview.csv` (veri yazmaz, ~6 dk). Veri üretimi: `GenerateLevelDataBatch` (veri değişmemeli; `GeneratedDataMatchesBuilder` korur). Envanter: `RunV41InventoryReportBatch`.
   - Harita: `python -I Logs/araclar/make_v41_html.py` (önizleme CSV'sinden).
   - Unity yolu: `C:\Program Files\Unity\Hub\Editor\6000.5.9f1\Editor\Unity.exe`.
9. **Editor oyun testi (kullanıcı kuralı; 2026-12-03'ten itibaren yalnız gerektiğinde — oyunda görünen ya da oynanışı etkileyen bir değişiklikten sonra):** Claude oynayamaz; kullanıcı oynar, Claude hazırlar ve log'dan doğrular.
   - Unity'yi `-logFile <proje>\Logs\Editor.log` ile aç; kaydı yedekleyip (SHA) `currentLevel` / `highestCompletedLevel`'i ayarla (`%USERPROFILE%\AppData\LocalLow\YigitYvz\Cloudora\`, `.json` + `.bak`, `failRecord` boş).
   - Sonra `Logs/Editor.log`'dan doğrula: `[Analytics]` satırları (frame, t), exception; önizleme CSV'siyle (en kısa çözüm, takılmalar) karşılaştır, tabloyu `ClaudoraRelease.md`'ye yaz. **Takılma sınıfını oyuncuya önceden söyleme** (42'de "tuzaksız" demek oyunu etkiledi).
   - **`Logs/Editor.log` Editor her açılışta üzerine yazılır** → testleri `Logs/oyun-testleri/` altına tarihli adla kopyala.
   - Editor açıkken batch, build ve `Assets/` yazma yok; Play'deyken kod değiştirme.

## 2. Çalışma kuralları (kullanıcı: Bahadır; Türkçe konuşur)
**Genel kurallar `Cloudora\kurallar.md`'de** (onay, seçenekler, TDD, log biçimi, kapanış kontrolü, tam yol, token, araç önerileri). Aşağıdakiler bu projeye özgü olanlar ve genel kuralların buradaki kısa hatırlatması.
- Promptları uygula; **gerçek karar noktalarında onay iste**. Genel kararda 2–3 seçenek + öneri; oyuncuya görünen metinler için 3–4 somut seçenek (kurallar 1–2).
- **Log:** her dosya değiştiren/kuran/karar içeren adım `ClaudoraRelease.md`'ye, en yeni en üstte, Türkçe; 2026-12-03'ten itibaren başlık `## [YYYY-MM-DD HH:MM:SS İstanbul (UTC+3)] <başlık>` ve tam yollar; ardından `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\kapanis_kontrol.py` (kurallar 10, 13). **Saati mesajdaki "Istanbul saati" satırından ya da `date` / `Get-Date` ile al, tahmin etme** (2026-10-19'da birkaç kez tahmini saat yazılıp düzeltildi). Repoya giren dosyalarda kişisel yol yazma (`%USERPROFILE%`; betik bunu tanır).
- Uzun işlerde ara ara yüzde ver.
- **Versiyon:** yalnızca kullanıcı onayıyla; `bahadir-claude-versions` dalında commit + açıklamalı etiket, `crVersion.md`'ye giriş. Sıradaki ara sürüm v4.2; bir sonraki major değişiklik v5. `ClaudoraRelease.md` her versiyonla birlikte commit'lenir.
- **Push: her seferinde ayrı, açık onay.** **Akış (kullanıcı, 2026-12-03):** güncellemeler `upstream` (yigityvz/cloudora-android) `cloudora-bahadir` dalına push edilir; ardından `main`'e **merge isteği (PR)** açılır; yigityvz inceler, beğenirse onaylar. `main`'e doğrudan push yok, PR'ı Claude birleştirmez. **PR yalnız oyun değiştiğinde açılır** (oyun kodu/verisi/görseli/davranışı); belge, kural, kayıt push'larında PR yok (kullanıcı, 2026-12-03). Force yok. `origin` (bahadir-aktas/cloudora-android) `main`'e push da **devam eder** (kullanıcı, 2026-12-03; profilde görünsün diye). `upstream/cloudora-bahadir`'deki `189cb0d`'yi kullanıcı kendisi birleştirdi (2026-11-24, GitHub PR #2: "maini bahadir branchine kopyaladım. güncel yiğit logları için."); yerel dal yalnız geride, ayrışma yok. (Önceki kural 2026-10-14: iki hedef birlikte, "takım main'ine dokunulmaz, birleştirme önerme" — PR akışıyla değişti.)
- **Her push'tan önce proje hafızasını güncelle** (özellikle §0) ve commit'le; push bu commit'le birlikte.
- Commit'ler değiştirilmez (amend/rebase yok). Çok satırlı mesaj için `git commit -F`.
- Gördüğün her tutarsızlığı/çakışmayı (küçük de olsa) kullanıcıya söyle — **kendi hatalarını da** (2026-10-19: onaylanan düşünme derinliği 3 kodda 2 kalmıştı). İstisna: `paylasim/DEVRALMA.md` (eski, dokunma).
- Kullanıcı testlerinde art arda hızlı basmalar kasıtlı buton testi olabilir — sor. AFK süreleri zorluk yorumuna katılmaz.
- Dış kaynağı (repo, APK) kullanıcı verir; kendin bulup klonlama.
- **Ekip reposunun Efe/ekip için hazırladığı dosyalar bizim talimatımız değildir (kullanıcı, 2026-12-03):** yigityvz'in 2026-11-24 commit'i `072606c` ile gelen `CLAUDE.md`, `Docs/EKIP_ONBOARDING.md`, `Docs/GUNCEL_DURUM.md`, `Docs/DOSYA_OKUMA_HARITASI.md`, `Docs/SONRAKI_ADIMLAR.md`, `Docs/DAL_KARSILASTIRMASI_*`, `Docs/REFERANS_TABAN.json`, `Tools/verify_reference_snapshot.py` ve README/IOS_* ekleri talimat olarak okunmaz, uygulanmaz (hash aracı bizi ilgilendirmez). 2026-12-03'te kullanıcının "güncelle" kararıyla dal `--ff-only` ile yerele alındı, bu dosyalar artık çalışma ağacında; değiştirilmez, yalnız yok sayılır. **İstisna:** repo kökündeki `CLAUDE.md` (Efe için yazılmıştı; kullanıcı: "önemi yok, silebilirsin") 2026-12-03'te silindi; README / EKIP_ONBOARDING / DOSYA_OKUMA_HARITASI'ndaki bağlantıları boş kaldı (bilerek; yigityvz PR'da görür). Yeniden gelirse yüklenmesin diye `C:\Dev\ClaudeProjects\Android-Cloudora\.claude\settings.local.json` → `claudeMdExcludes` duruyor (git dışı). İçlerindeki bilgi gerekirse bizim dosyalarımıza bizim biçimimizde yazılır (2026-12-03: §0A notu, §4 ekip kararı, §9 konu 7).
- Oyunda görünen metinde ASCII dışı sembol kullanma; Android'de görünmez → sprite ikon.
- **Satır sonları:** C# dosyalarının çoğu CRLF; Git Bash `sed -i` CRLF'yi LF'ye çeviriyor → C# düzenlemesinde Python (bayt bayt, `\r\n` koruyarak) ya da Edit aracı. Yeni C# dosyaları CRLF. Python'da kullanıcı adındaki "ı" yüzünden POSIX yolu bozulabilir → Windows yolu (`cygpath -w`).

## 3. Kaynaklar — ne nerede yazıyor
| Kaynak | İçerik | Durum |
|---|---|---|
| `Docs/V41_TASARIM.md` | v4.1: amaç, kural değişiklikleri, bölüm yapısı, ölçü, takılma deseni ve aralıkları, No Moves, puan eğrisi, test sonuçları, ileride | **Güncel, v4.1 referansı** |
| `Docs/COIN_EKONOMISI.html` | Coin harcama seçenekleri (8 grup), kazanç önerileri, gerçek para notları, 1–500 denge hesaplayıcısı, çakışmalar | Fikir, seçim bekliyor; asıl kaynak bu dosya (Artifact'e iskelet çıkarılarak yayınlanır) |
| `Docs/TEMA_ATLASI.html` | 101–500 fikirleri: plan (10×40 / 5×40+4×50), 18 tema (yigityvz'in 13 dünyasından 10'u + 8 yeni), feature varyasyonları (hamle/süre/gecikme/kodda hazır), element çizim ve renkleri, rotasyon, çakışmalar | Fikir, seçim bekliyor. Asıl kaynak bu dosya (scratchpad geçici); Artifact'i güncellemek için baştaki/sondaki HTML iskeleti çıkarılıp aynı URL'ye yayınlanır |
| `Docs/V41_BOLUM_HARITASI.html` | 100 bölüm: özet, puan/hedef ve takılma grafikleri, kurallar, filtreli kartlar (tahta çizimi, çerçeve, takılma 3 oyuncu, çıkmaz, No Moves) | Güncel; `Logs/araclar/make_v41_html.py` ile üretilir |
| `Docs/IOS_FARKLARI.md` + `.html` | v4: iOS sürümünün v3.2'den farkları, çelişkiler Ç1–Ç10, ölçüm, telefon testi | v4 referansı (v4.1 notu başında) |
| `Docs/IOS_*.md` (iOS'tan) | yigityvz'in iOS kayıtları | Kaynak belge; aralarında eskimiş ifadeler var |
| `Docs/V3_BOLUM_VE_ZORLUK_TASARIMI.md`, `V3_SABLON.md`, `V3_BOLUM_HARITASI.html`, `V3_CERCEVE_ENVANTERI.md` | v3/v3.2 tasarımı, şablonu, haritası, çerçeve envanteri | **Tarihçe** (v4.1'de bölümler yeniden kuruldu; envanter eski formülle) |
| `ClaudoraRelease.md` | Her işlemin kaydı (log); test tabloları, kararların gerekçeleri. 2026-12-03'ten itibaren yeni başlık biçimi | Güncel |
| `kurallar.md` (repo kökü) | Genel çalışma kuralları (kullanıcının çerçevesi + bu projenin genel kuralları) | **Güncel, 2026-12-03** |
| `kararlar.md` (repo kökü) | Kararlar (karar, gerekçe, seçenekler, onay) + "Kararlar nerede" tablosu (eski kararların yerleri) | **Güncel, 2026-12-03** |
| `..\CLAUDE.md` (repo dışı) | Açılış yönlendirmesi: ne zaman ne okunur | Güncel; yalnız bu makinede |
| `..\kontrol\` (repo dışı) | Kapanış kontrolü: `kapanis-kontrolu.md` (talimat), `kapanis_kontrol.py` + testler + senaryo, `ayar.json`, `kullanilmayacak-ifadeler.txt`, `son-oturum-mesajlari.md` | Güncel; yalnız bu makinede |
| `crVersion.md` | v1 … v4.1 | Güncel |
| `README.md` | Proje tanıtımı | v4.1 maddesi var |
| `Docs/Cloudora 1–100 Şablonu.html` | Eski Faz 1.4 sayfası | **Commit'e alınmadı** (kullanıcı kararı) |
| `Docs/GELISTIRME_ONERILERI.md`, `PROJECT_PROGRESS.md`, `ANDROID_BUILD.md`, `GOOGLE_PLAY_SUBMISSION.md`, `RELEASE_CHECKLIST.md`, `PRIVACY_RELEASE_REVIEW.md` | Eski öneriler, ana yazarın geçmişi, yayın süreçleri | Tarihsel |
| `paylasim/DEVRALMA.md` | Eski devralma notu | **Kullanılmıyor** |
| `Logs/oyun-testleri/` (git dışı) | Tarihli test logları (bkz. §8) | |
| `Logs/araclar/` (git dışı) | `make_v41_html.py` (v4.1 harita); eski v3 betikleri (`make_map.py`, `make_html.py`, `update_sablon.py`, `fix59.py`) | |
| `Logs/v41-preview-*.csv`, `Logs/v41-envanter-*` (git dışı) | v4.1 önizlemeleri (`-1` ilk kurulum, `-2` No Moves 5, `-3` öneri 3, `-4` son hal = veri; `-nm4`, `-nm4b`, `-b2`, `-b2b` simülasyonlar) ve envanterler (derinlik 2/3) | |
| `..\iOS-inceleme\`, `..\Efe-inceleme\` (repo dışı) | iOS reposu kopyası ve ölçümleri; Efe APK incelemesi | Tarihsel kaynak |
| `..\Efe-TestAlani\` (repo dışı) | Efe'nin Test Alanı'nın **yalnız test için** bağımsız klonu (`efe-test-alani` `d209840`, push kapalı). Ana oyuna/dala hiçbir şey taşınmaz. Yerel ek: `Assets\_Cloudora\Editor\Sandbox\BahadirOnizleme.cs` (ekran görüntüsü) | 2026-12-03 |
| `..\Efe-TestAlani\_ozet\` (repo dışı) | Feature özeti: `Efe-Test-Alani-Ozet.html` (tek dosya, görseller gömülü), `efe-test-alani.html` + `img\` (Artifact kaynağı), üretici `efe_ozet_uret.py` + `efe_ozet_sablon.html` | Güncel |
| `..\APK-ekip\` (repo dışı) | Ekip için `Cloudora-v4.1.apk` + `KURULUM.txt` (+ önceki `Cloudora-v4.apk`) | v4.1 |
| Hafıza dizini (`%USERPROFILE%\.claude\projects\…\memory\`) | Kullanıcı tercihleri ve kurallar | Her oturumda otomatik yüklenir |

## 4. Proje özeti
- Unity **6000.5.9f1**, Android, dikey, tek parmakla hava sıralama bulmacası. Ana yazar **yigityvz**; Bahadır katkıda bulunan. Tek sahne `Assets/_Cloudora/Scenes/02_Gameplay.unity`; arayüz kodla.
- **Dal:** `bahadir-claude-versions`. Etiketler: v1 (`adaa0b8`), v2 (`61088e4`), v3 (`b0b2f13`), v3.1 (`ae54acc`), v3.2 (`73611d2`), v4 (`0604618`), **v4.1** (`5cae26a`). Hepsi iki repoya push edildi.
- **iOS sürümü:** `yigityvz/cloudora-ios`; v4 bunun `1ee4334`'ünün Android karşılığı.
- **Ekip kararı (yigityvz, 2026-11-24):** v4.1 (`5a838a1`) ekip reposunun güncel tabanı oldu; önceki "iOS `1ee4334` esas" kararı Android `main` için geçersiz. `upstream/main` = `072606c` (v4.1 + ekip/Efe belgeleri), `upstream/cloudora-bahadir` = `189cb0d` (PR #2 birleştirmesi; içerik `072606c` ile aynı). Oyun/Editor/test/varlık dosyaları değişmedi. yigityvz'in teslimi Unity testi/APK/telefon testi içermez; 197/194/0/3 bizim 19 Ekim sonucumuz. `cloudora-yigit` = iOS referans tabanı (`cc04e5e`). Bu ekip dosyaları yerele alınmadı (§2).
- **Efe projeden ayrıldı** (kullanıcı, 2026-12-03). Dalları (`cloudora-efe`, `efe-test-alani`) ve APK'ları repoda/klasörde duruyor; yalnız öğrenmek için incelenir, ona soru sorulamaz, bakımını yapmayacak.
- **Telefon (Galaxy S24 FE, adb `R5CXA3032LP`):** "Cloudora" (v1), "Cloudora v2", "Cloudora v3", "Cloudora v4", **"Cloudora v4.1"** (`com.yigityvz.cloudora.v41`) ve Efe'nin `claodeera` paketi yan yana.

## 5. Oyun kuralları (v4.1; kod: `Scripts/Core/PuzzleRules.cs`, `CloudState.cs`, `Puzzle/PuzzleController.cs`)
- Hazneler alttan üste dizili hava parçası yığınları; kapasite 4 (1–15), 5 (16–80), 6 (81–100). Renkler: Güneş, Yağmur (1–5), + Kar (6), + Rüzgâr (31, mint), + Ay (61, Frost Peaks ile). Şimşek ve Gökkuşağı 1–100'de yok.
- Hamle: en üstteki aynı renkli grup **sığdığı kadar** taşınır; hedef boş ya da üstü aynı renk. **Tamamlanmış (dolu, tek renk) hazne kilitli** (v4).
- Kazanma: boş olmayan her hazne dolu ve tek renk; 1,78 sn bitiriş efekti, sonra sonuç paneli.
- **Başarısızlık (v4.1, eski kurala dönüş): yalnızca hiç legal hamle kalmayınca** ("No Moves"; tamamlanmış hazne hamle sayılmaz). Hamle olup çözüm yoksa ekran gelmez; oyuncu Geri Al / Karıştır / Ek Bulut kullanır. Ekran: "Yapılacak hamle kalmadı. Baştan dene veya son güvenli hamlene dön." · Yeniden Başlat (−1 can; 1–5 ücretsiz) · **"Reklam İzle ve Devam Et"** · "Devam Et · 500 jeton" → çözülebilen son duruma (`FailRecovery`). Analytics `reason=no_moves`.
- **Yardımcılar:** Geri Al (başlangıç 3, reklam +3), Ek Bulut (başlangıç 1, reklam +1, bölüm başına en fazla 2), **Karıştır 15'ten** (başlangıç 1, reklam +1).
- **Can:** en fazla 5, 30 dk'da 1; bitmemiş bölümden Ana Sayfa −1 can (1–5 dahil). **Coin:** Orta 100, Zor 200, Çok zor 300; devam 500. "Can Kazan · +1": ana sayfa (can 0) ve duraklatma.
- **Dünyalar:** tanıtım 1–14, Yeşil Vadi 15–30, Rainy Coast 31–60, Frost Peaks 61–100; oyun 100'de biter.
- **Öğretici yazılar:** 1–5, 10, 15 ("Yeni: Karıştır bir hazneyi karıştırır."); 16 punto, beyaz, tek satır (sığmazsa 12'ye küçülür); yazılı bölümde tahta yazının altından başlar (`AdaptiveBoardLayout.ReservedTop`).
- Arayüz Türkçe; Ayarlarda "Azaltılmış hareket". Modifier'lar kodda var, 1–100'de kullanılmıyor.

## 6. Kod haritası (`Assets/_Cloudora/`)
| Yer | Ne |
|---|---|
| `Scripts/Core/` | Saf kurallar |
| `Scripts/Puzzle/PuzzleController.cs` | Ana akış; `LoadLevel` (1–15 `AuthoredLevelCatalog.Get`, 16–100 `TryGetBuilt`); `HasLegalMove` (başarısızlık); `IsShuffleUnlocked` |
| `Scripts/Puzzle/CloudContainerView.cs`, `MoveAnimator.cs`, `WeatherMotionLibrary.cs` | Hazne görünümü, renkler, aktarım animasyonu |
| `Scripts/Level/V3LevelPlan.cs` | Parçalar (Intro 1–5, Adaptation 6–14, GreenValley 15–30, RainyCoast 31–60, FrostPeaks 61–100), 5'li bant deseni, `ShuffleUnlockLevel = 15` |
| `Scripts/Level/PuzzleSolver.cs` | Ölçüm çözücüsü `Solve` (kilitli kural varsayılan; puan; düşünmeden / **3 hamle** / **2 hamle** ileri bakan sanal oyuncular; dolaşma ayrı) ve oyun içi `CheckSolvable`; `ReachabilitySearch` (v4'ten, oyunda kullanılmıyor) |
| `Scripts/Level/BoardFrame.cs`, `V3LevelData*.cs`, `AuthoredLevelCatalog.cs` | Çerçeve; seçilmiş 1–100 (`.Generated.cs` araçla, elle değiştirilmez); 1–15 öğretici yazılar |
| `Scripts/Level/CloudShuffler.cs` | Bulut içi Karıştır + `FailRecovery` |
| `Scripts/Level/LevelGenerator.cs` | Eski üretici (101+, oyunda erişilmez) |
| `Scripts/Progression/`, `Scripts/Services/` | Can, coin, yardımcılar, `WorldCatalog`; kayıt, `FailRecord`, reklam, analytics |
| `Scripts/UI/GameplayOverlay.cs`, `AdaptiveBoardLayout.cs`, `MilestoneScreen.cs` … | HUD, başarısızlık paneli, öğretici yazı; tahta yerleşimi (`ReservedTop`); kurtuluş ekranı (can sayacı `SetLives`'tan güncellenir) |
| **`Editor/V41LevelBuilder.cs`** | **v4.1 kurucusu:** plan (renk/kapasite/1 boş/yenilikler/nefes), puan eğrileri, takılma sınıfları ve döngü dağılımları (`TrapPlan`, `CycleAssignments`), aralıklar, düşünen sınırları, derin tuzak (`DeepEnough`), No Moves ≥ 4, havuzlar (2 boş 400; 1 boş 20.000; 5 renk 1 boş 100.000; 100 için ayrı 300.000) |
| `Editor/V3LevelTool.cs` | Menüler/batch: veri üretimi, `RunV41PreviewBatch`, envanterler, kalibrasyon |
| `Editor/LevelCandidateFactory.cs`, `LevelCandidateSelector.cs` | Aday tahtalar (dağınık dahil), ölçüm |
| `Editor/CloudoraBuildTools.cs`, `DesignQuality.cs` | Android build (dev / QA / Play), tasarım görseli ayarı |
| `Tests/Editor/` | `V3LevelBuildTests` (v4.1 kurucu ve veri), `LevelToolTests` (çözücü, sanal oyuncular), `PuzzleFeelTests`, `V31GameplayTests`, `V32*Tests`, iOS'tan gelen testler |
| Kaldırıldı (v4.1; git geçmişinde) | `V3LevelBuilder`, `V3LadderBuilder`, `V3ThemeBuilder`, `CampaignMoonRollout` ve testleri |

## 7. Bölüm tasarımı (v4.1) — özet (ayrıntı `Docs/V41_TASARIM.md`)
- Her 5 bölümde Orta, Orta, Zor, Orta, Çok zor; her döngüde Orta < Zor < Çok zor; aynı bant parça içinde en çok 1,0 geri düşebilir.
- **Puan** = en kısa ×1 + tuzak hamle ×15 + yanıltıcılık ×10 + çıkmaz ×20 + fazla hamle ×1,5 + **takılma ×15**. Eğri (Orta / Zor / Çok zor): 1–5 11,5→12,5 / 13,5 / 14,5 · 6–14 15,5→17 / 17,5→18,5 / 19 · 15–30 18→22,5 / 20,5→24,5 / 20→26, final 29 · 31–60 23→28 / 26→31 / 28→33, final 35 · 61–100 28→36 / 31→39 / 33→41, final 100: 44.
- **Takılma:** 20'de yüksek (1 boş gelir); 21+ her döngüde 2 yüksek, 2 orta, 1 sıfır (rastgele; sıfır Çok zor'da değil); nefes bölümleri 16/31/61/81 sıfır. Aralıklar: yüksek %35→40 … %68→78, orta %12→20 … %35→45, sıfır ≤ %3, final %60–80.
- **Düşünen oyuncular:** 3 hamle ileri bakan ≤ %10 (final ≤ %20; 100 %10–25). 31–60 yüksek takılma ve 60: 2 hamle ileri bakan ≥ %10. 61–100 yüksek: 3 hamle ileri bakan %5–15. 15–30 derin tuzak şartı yok (küçük tahtada derin tuzak = erken No Moves).
- **No Moves:** en erken 4. hamle; 1 boşlu her bölüm No Moves'a çıkabilir. 100: 1 boşlu, gevşetilmez.
- **Son veri:** 85 bölüm hedefe ±1 (en büyük sapma 1,91); gevşetilen 6 (64, 74, 84, 89, 94, 99); No Moves'lu 47 (en erken 4. hamle); 1 boşlu 40; dağınık 6 (16, 31, 61, 81, 82, 86). 100: düşünmeden %78,5, 2 hamle %23,5, 3 hamle %15, 23 hamle.

## 8. Build, test ve log notları
- Build öncesi Unity Editor kapalı. **v4.1 QA:** `GRADLE_USER_HOME=C:\Dev\gradle-cloudora`, `CLOUDORA_DEV_APP_ID=com.yigityvz.cloudora.v41`, `CLOUDORA_DEV_PRODUCT_NAME="Cloudora v4.1"`, `CLOUDORA_BUILD_OUTPUT=Builds/Android/Cloudora-v4.1-qa.apk` → `./Build-Android.ps1 -Mode qa -ProjectPath <proje>` (arka planda, ~5 dk). v4 için `...cloudora.v4`. Build `ProjectSettings.asset`'e keystore/boşluk gürültüsü yazar → commit dışı.
- adb: `...\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools\adb.exe`. Kurulum `adb install` (Güvenli Klasör kullanıcısı 150 için `SecurityException` satırı zararsız). Telefon kaydı: `/sdcard/Android/data/<paket>/files/cloudora-save.json` (+`.bak`): `am force-stop` → `pull` → düzenle → ikisine `push` → `monkey -p <paket> -c android.intent.category.LAUNCHER 1`. Git Bash'te `MSYS_NO_PATHCONV=1`, yerel dosyada Windows yolu.
- **logcat:** `adb logcat -v time -s Unity:V` arka planda dosyaya; Unity batch adb sunucusunu yeniden başlatır → sonra yeniden başlat. Her açılışta zararsız `AssetPackManager` hatası.
- Editor kaydı: `%USERPROFILE%\AppData\LocalLow\YigitYvz\Cloudora\cloudora-save.json` (+`.bak`); değiştirmeden önce `yedek-*`. Editor PlayerPrefs: `HKCU:\Software\Unity\UnityEditor\YigitYvz\Cloudora` (`Cloudora.ReducedMotion` vb.). **Scratchpad geçicidir.**
- **Loglar (`Logs/oyun-testleri/`, 2026-10-19):** `…-2013-editor-v41-kalibrasyon.log` (13 bölüm), `…-2112-editor-v41-test2.log` (+`-2116-…-son`), `…-2216-editor-v41-test3.log`, `…-2242-editor-v41-test4-100-son.log`, `…-telefon-v41-qa.txt`, `…-telefon-v4-qa.txt`; daha eskileri v3.2 dönemi.
- Commit dışı: `ProjectSettings.asset` (build gürültüsü), `Assets/Settings/UniversalRenderPipelineGlobalSettings.asset` (Unity'nin eklediği `rid` satırı), `.vscode/`, `Docs/Cloudora 1–100 Şablonu.html`.

## 9. Açık konular
Açılışta okunur ve kullanıcıya hatırlatılır. Her konu: kalınan yer + okuma yolu (sırayla). Karar bekleyen sorular da burada. Kapanan konu silinir; kapanışı `ClaudoraRelease.md` ve `kararlar.md`'de kalır. Her iş adımında güncellenir (kurallar 13).

### 1. Yeni feature'lar: seçim yapıldı → kullanıcıyla tasarım (sıradaki iş; Efe'nin Test Alanı kaynak) — eski plan: `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\PLAN_EKIP_INCELEME.md`
- Kalınan yer (2026-12-03 kapanış): Faz 1 (yigityvz'in 24 Kasım belgeleri) ve Faz 1b (Efe'nin Test Alanı) okundu; ekip/Efe için hazırlanan dosyalar talimat sayılmaz (§2). Test Alanı yalnız test için ayrı kopyada; EditMode 265/261/0/4. Feature özeti sayfası hazır (31 mekanik, Efe'nin kural cümlesi + ekranlar; eklemelerimiz işaretli); kullanıcı yigityvz'le paylaşacak (Share menüsü ya da tek dosya). Efe'nin bölüm tasarımı önemsiz; beğenilen feature ileride kendi algoritmamızla ve zorluk dengesiyle eklenecek (Faz 2 ve 2F ertelendi; geliştirici modu fikri konu 6b). Sıradaki (kullanıcı seçer): mekanikleri ayrıntılı irdelemek; Editor'de oynamak (**önce kayıt adı ayrımını hatırlat**).
- **İlk değerlendirme yapıldı (kullanıcı + yigityvz, 2026-12-03 22:12–22:22):** beğenilen 11 Mühürlü (kesin), 8 Prizma, 4 Hortum; belki 12 İnce Bulut, 15 Fırtına Sayacı (belki temaya özgü, bölümü bitirmesi şart değil); denenecek 13, 14, 19, 24; elenen tüpler arası ve farklı oynanış grupları, 9 Çisenti. İlke: oyunun mantığı ve düşünen oyuncu yaklaşımı korunur, temaya özgü ufak değişiklik; ilkeler tasarımı yönlendirir, sınırlamaz. Şu an uygulama yok. Ayrıntı: `kararlar.md` 22:12:50. **Sıradaki iş (yakın tarihte, ayrı oturumlarda): feature'ları kullanıcıyla tasarlamak — "yapmak için yapmayacaksın".** Tasarım oturumunun okuma yolu: kalıcı hafıza `feature-direction.md` → `kararlar.md` 22:12:50 → `Docs\V41_TASARIM.md` → özet sayfası (aşağıda 2).
- Cevap bekleyen: (1) özet sayfasında telefondaki uzun girişin (gösterge + 4 özet kutusu) kısaltılması isteniyor mu; (2) "başkasının içeriği ile Claude'un eklemesi her belgede ayırt edilir" genel kural olarak `kurallar.md`'ye eklensin mi (kararlar 21:23:15).
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\PLAN_EKIP_INCELEME.md` ("Faz 1b sonucu", "Kullanıcı kararları", Faz T)
  2. `C:\Dev\ClaudeProjects\Android-Cloudora\Efe-TestAlani\_ozet\Efe-Test-Alani-Ozet.html` (feature özeti)
  3. Bu dosya §2 (Efe kuralı, ekip dosyaları, push/PR akışı) ve §4 (ekip kararı)
  4. Oynamadan önce: kalıcı hafıza `efe-testalani-save-name.md`

### 2. Çerçeve: açık kalanlar
- Kalınan yer (2026-12-03 kapanış): kurulum bitti, `f1a0434` ile push edildi. Açık: (a) `CLAUDE.md` amaç satırı (kullanıcı: "1'e bakarız"; yigityvz'in v4.1'i ekip tabanı yapması eklenebilir); (b) **yeni oturumda doğrula:** `CLAUDE.md` açılışta yükleniyor mu, `claudeMdExcludes` repo ve test kopyasındaki `CLAUDE.md`'leri engelliyor mu (plan Faz 0 son madde); (c) `f1a0434` sonrası belge değişikliklerinin commit'i kullanıcı onayıyla.
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md`
  2. `C:\Dev\ClaudeProjects\Android-Cloudora\.claude\settings.local.json`
  3. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kararlar.md` (2026-12-03 kayıtları)

### 3. Kapanış betiği değişikliklerinin kaynak projelere aktarılması (kullanıcı kararı)
- Kalınan yer: Cloudora'daki betik 4 ekle (Markdown başlık, `yeni_ustte`, `%USERPROFILE%`, bütün dosyalarda yazım saati kontrolü) kaynaktan farklı (85 test). Kullanıcı yazım saati eksiğinin "diğer projelerde de" olduğunu teyit etti; kaynaklara aktarma kararı onda. 2026-12-03: kullanıcı isteğiyle üç projeye bildirim bırakıldı: `C:\Dev\mikrodenetleyiciProje\kontrol\BILDIRIM-cloudora-ekleri.txt`, `C:\Dev\buyukVeriProje\kontrol\BILDIRIM-cloudora-ekleri.txt`, `C:\Dev\repoAnaliz\kontrol\BILDIRIM-cloudora-ekleri.txt` (kaynak kopya `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\BILDIRIM-cloudora-ekleri.txt`). `C:\Dev\mikrodenetleyiciProje\kontrol\`, `C:\Dev\buyukVeriProje\kontrol\`, `C:\Dev\repoAnaliz\kontrol\`'e aktarılsın mı, kullanıcı seçecek. Ayrıca masaüstündeki çerçeve metni D.1'de kaynak olarak `buyukVeriProje`'yi gösteriyor; en güncel sürüm `mikrodenetleyiciProje`'de (çerçeve metninin güncellenmesi kullanıcıda).
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\kapanis-kontrolu.md` (DURUM satırları)
  2. `C:\Dev\mikrodenetleyiciProje\acik-konular.md` (oradaki aynı türden açık konu)

### 4. Dünya Atlası (101–500) seçimi — kullanıcı kararı bekliyor
- Kalınan yer: 2026-10-24 fikir sayfası hazır (18 tema, 91 feature, 19 element); kullanıcı sayfadaki "Seçimlerimi kopyala" metnini verecek. Kod yok.
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\TEMA_ATLASI.html` (Artifact `https://claude.ai/artifact/BF7Zfaht3rRVqXJB1YPcWd`)
  2. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\ClaudoraRelease.md` (2026-10-24 10:31–10:37 kayıtları)

### 5. Coin Ekonomisi seçimi — kullanıcı kararı bekliyor
- Kalınan yer: 2026-10-24 sayfa hazır (43 seçenek, önerilen 8'li set, Pazar sekmesi, hesaplayıcı); reklamla alınanlar bugünkü gibi kalıyor. Seçim bekleniyor.
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\COIN_EKONOMISI.html` (Artifact `https://claude.ai/artifact/NDx1ocDRYUs1Lo1mfseBYR`)
  2. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\ClaudoraRelease.md` (2026-10-24 10:45–10:59 kayıtları)

### 6b. Yeni feature/bölümler için geliştirici modu (fikir, kullanıcı 2026-12-03)
- Kalınan yer: fikir. Yeni bölümler oyuna eklenirken bir geliştirici modu açılabilir: yalnız o kısımları oynamak, ilk 100'ü atlamak için. Uygulama yok; feature ekleme zamanı gelince ele alınır.
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\PLAN_EKIP_INCELEME.md` (Faz T, ertelenen 2F)

### 6a. Tasarımcı arkadaşın temaları oyuna eklenecek (kullanıcı, 2026-12-03)
- Kalınan yer: yalnız not. Ekipteki tasarımcı arkadaşın eklediği temalar oyuna eklenecek. Efe'nin Test Alanı'nda kullandığı görseller tasarımcının yaptıkları olabilir (kullanıcının tahmini). Temaların dosyaları ekibin **Slack**'inde; kullanıcı daha sonra oradan alıp ekleyecek (2026-12-03). Kendiliğinden aranmaz.
- Okuma yolu:
  1. Bu dosya §4 (ekip), konu 6 (temalar ve dünya resimleri)
  2. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\TEMA_ATLASI.html`

### 6. Temalar ve dünya resimleri (kullanıcı: "daha sonra")
- Kalınan yer: başlanmadı. Dünya görselleri, arka planlar, tema adları/tasarımı; resimler düşük çözünürlüklü (aşama ~772×1300, S24 FE'de ~1,8× büyüyor) → yigityvz'den Figma 2×/3×. Kendiliğinden başlanmaz.
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\IOS_FARKLARI.md` (açık v4 kararları)
  2. Konu 4 (Dünya Atlası) ile birlikte ele alınır.

### 7. Oyun içi küçük açıklar (fikir / sonra)
- Kalınan yer: hiçbirine başlanmadı.
  - Kurtuluş ekranında üst/alt gri şerit (Android) — kullanıcı "şimdilik boş ver".
  - Çıkmazı fark ettirme: oyuncu çözemediğini anlamakta zorlanabilir; ileride mantıklı çözüm parlasın.
  - Hamle logu yok: oyun hamleleri tek tek yazmıyor; kalibrasyon için eklenebilir.
  - Gevşetilen 6 bölüm (5 renk; 64, 74, 84, 89, 94, 99): havuz büyütülerek azaltılabilir.
  - Başarısızlık ekranı v4.1 metinleriyle telefonda görülmedi (Editor'de görüldü).
  - Telefonda henüz doğrulanmamış (yigityvz'in 2026-11-24 listesinden, bilgi olarak): No Moves paneli, can/coin/hak ücretleri, kayıt yükseltme/kurtarma, arka plan/ön plan, yoğun tahta, azaltılmış hareket.
  - v3'ten kalanlar: Shuffle çözücüsünün büyük tahtada 200.000 sınırı (ölçümde sorun yok), World ekranı / Shuffle seçim modu tartışması, zorluk sembolü sprite değil yazı.
- Okuma yolu:
  1. `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\Docs\V41_TASARIM.md` §11 (ileride yapılacaklar)
  2. Bu dosya §6 (kod haritası)

### Bilinen tutarsızlıklar / zararsız kalıntılar (konu değil, bilgi)
- `PuzzleSolver.ReachabilitySearch` (oyunda kullanılmıyor, testleri var), `LevelCandidateSelector` `backupCount`, `LevelDefinition.difficultyBand`.

## 10. Bu dosyanın bakımı
2026-12-03'ten itibaren **her iş adımının sonunda**, log kaydıyla aynı anda §0 (son durum) ve §9 (açık konular, okuma yollarıyla) güncellenir (`Cloudora\kurallar.md` 12–13); bir bilgi değişince onu içeren bütün dosyalar aynı adımda güncellenir. Değişiklik `ClaudoraRelease.md`'ye yazılır, ardından kapanış betiği çalışır. Her push'tan önce bu dosya güncellenip commit'lenir.
