# Plan — Ekip değişikliklerinin ve Efe'nin "Test Alanı"nın incelenmesi

Oluşturma: 2026-12-03 (kurallar 5). Her faz tek oturumda biter; faz bitince "Bitti" kontrolü işaretlenir ve log'a yazılır. Bir sonraki faza kullanıcı onayıyla geçilir.
Bağlam (kullanıcı, 2026-12-03): Efe için Claude çalışma hazırlığı yapıldı (Efe'nin Claude'u güncel dosyaları çeksin diye). Efe 2026-12-02'de yeni bir geliştirme paylaştı: feature'ları deneyip seçmek/elemek için bir "Test Alanı". **Oyunun akışını değiştirmemeli — çok önemli.** Kullanıcı içinden test edip "şu güzel, bu güzel" diye seçecek. Bugünkü hedef: o dokümanda neler var, onu görmek.
Değişmeyen kurallar: Efe'nin çalışması **yalnızca incelenir**, onaysız hiçbir şey yerel dala/versiyona eklenmez (`Docs\PROJE_HAFIZASI.md` §2). Push her seferinde ayrı onay.

## Faz 0 — Çerçevenin tam entegre olduğunun doğrulanması
- [x] Dosyalar yerinde: `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kurallar.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\Cloudora\kararlar.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\CLAUDE.md`, `C:\Dev\ClaudeProjects\Android-Cloudora\kontrol\`.
- [x] Bu dosyalardaki bütün yollar var (yol kontrolü, 2026-12-03).
- [x] Kapanış betiği: 76 test OK; her log kaydından sonra çalıştı, TEMİZ. Sonra kullanıcının sorusuyla saat kontrolü bütün dosyalara genişletildi: 85 test OK.
- [x] Saat hook'u kullanıcı ayarlarında; kural 18'deki araçların hepsi kurulu.
- [x] Eski çelişen kurallar güncellendi ("her oturum test" → yalnız gerektiğinde; log biçimi; oyun dili).
- [ ] `CLAUDE.md`'nin otomatik yüklendiği **yeni oturumda** görülecek (bu oturumda doğrulanamaz; dosya oturum ortasında oluşturuldu).
- Bitti: kullanıcı kontrol listesini gördü ve onayladı.

## Faz 1 — yigityvz'in 2026-11-24 "team onboarding" belgelerini okuma ve özetleme (BUGÜNÜN HEDEFİ)
- Kullanıcı (19:58): "o doküman yiğitin eklediği/commitlediği yerdeki doküman; efenin paylaştığı farklı". Kaynak: commit `072606c` (`upstream/main`, `upstream/cloudora-bahadir`; 28 dosya: repoya `CLAUDE.md`, `Docs/EKIP_ONBOARDING.md`, `GUNCEL_DURUM.md`, `SONRAKI_ADIMLAR.md`, `DOSYA_OKUMA_HARITASI.md`, `DAL_KARSILASTIRMASI_*`, `REFERANS_TABAN.json`, `Tools/verify_reference_snapshot.py`, README, `PROJE_HAFIZASI.md` ve `IOS_*` ekleri).
- Yalnız okuma (`git show`, çalışma ağacı değişmez): kod değişmez, yerel dala bir şey alınmaz, build/test yok.
- Adımlar: (1) belgeleri baştan sona oku (büyük JSON'lar yapısıyla); (2) neler var: ekip düzeni, Efe için Claude hazırlığı, güncel durum, sonraki adımlar; (3) bizim çerçeveyle / yerel değişikliklerle çakışanlar (ör. repodaki `CLAUDE.md`, `PROJE_HAFIZASI.md` ekleri); (4) kullanıcıya özet.
- Bitti: kullanıcı özeti gördü; çakışmalar ve sorular §9'a yazıldı.
- [x] Okuma (2026-12-03 19:58–20:00): CLAUDE.md, GUNCEL_DURUM, SONRAKI_ADIMLAR, EKIP_ONBOARDING, DAL_KARSILASTIRMASI tamamı; verify aracı tamamı; README/PROJE_HAFIZASI/ClaudoraRelease/IOS_* farkları; DOSYA_OKUMA_HARITASI açıklama bölümleri tam, dosya listeleri yapı + örnek; JSON'lar yapı. Merge `189cb0d` içerik olarak `072606c` ile aynı.
- [x] Kullanıcı özeti gördü ve karar verdi (2026-12-03 20:07): ekip/Efe için hazırlanan dosyalar (repo `CLAUDE.md`, onboarding, hash aracı) bizim talimatımız değil — yerele alınmaz, okunmaz; yigityvz'in bilgisi bizim dosyalarımıza bizim biçimimizde eklendi (`Docs\PROJE_HAFIZASI.md` §2, §4, §9 konu 7); Efe için yapılanları almıyoruz, sadece öğreniyoruz. **Faz 1 bitti.**

## Faz 1b — Efe'nin paylaştığı Test Alanı'nı (dokümanı ve içeriği) okuma
- Efe'nin dalları `upstream/efe-test-alani` → `upstream/cloudora-efe` (PR #3, 2026-12-02). Yalnız okuma: feature listesi, nasıl açılıp kapanıyor, oyuna nereden giriliyor, oyun akışına dokunduğunu gösteren bir şey var mı, Efe'nin test sonuçları ve APK'sı.
- Bitti: kullanıcı özeti gördü; "akışı etkileyebilir" noktaları işaretlendi.
- Kullanıcı (2026-12-03): Efe'nin Claude'u için yapılan dosyalar/araçlar boş verilir; Efe'nin işi yalnız öğrenilir, alınmaz. **Efe projeden ayrıldı** — ona soru sorulamaz.
- **Kullanıcı (2026-12-03 20:25): Efe'nin planını kullanıcı ve yigityvz devralıyor; "seçmece" yapılacak.** Beğenilen feature'lar kullanıcının kendi versiyonunun üzerine, **kullanıcının tasarladığı aracı bozmadan, geliştirerek** eklenecek: her feature için araç ayrı bir yerde özelleştirilir (feature A → aracın A alt klasöründeki uyarlaması; feature B → B alt klasöründe revize). Yani aracın feature başına alt araç klasörleri olacak. Bunun **fizibilite araştırması** yapılacak (Faz 2F, aşağıda).

## Faz 2F — Fizibilite: feature başına alt araç klasörleri (kullanıcı fikri, 2026-12-03)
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
- Bitti: seçilen / elenen feature listesi `kararlar.md`'de.

## Faz 5 — Seçilenlerin bizim hatta alınması (ayrı karar)
- Seçilenler nasıl ve hangi versiyonla alınır; v4.2 / v5 kararı; push ayrı onay.
- Bitti: kullanıcı kararı + plan.

## Ayrıca (fazlardan bağımsız, sırası kullanıcıda)
- yigityvz'in 2026-11-24 değişiklikleri (ekip `main` tabanı, ekip belgeleri, `Docs/SONRAKI_ADIMLAR.md`, `PROJE_HAFIZASI.md`'ye eklenen satırlar → yereldeki değişikliklerle çakışma olasılığı) — Faz 1'den önce ya da sonra okunabilir.
- `CLAUDE.md` açık maddeleri: amaç satırı (inceleme sonrası), yeni tetikler (ör. Test Alanı dokümanı, `SONRAKI_ADIMLAR.md`).
