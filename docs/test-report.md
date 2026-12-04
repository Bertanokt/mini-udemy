# Test raporu (#99)

> **Son sürüm (03.12.2026; ilk sürüm 19.11).** Bug bash (#68) ve demo provası (#106) sonuçları eklendi. Test sayıları ve coverage aşağıdaki CI çalışmasından alınmıştır.

Test planına ([test-plan.md](test-plan.md)) göre gerçekleşen sonuçlar. FR → issue → test izlenebilirliği [traceability.md](traceability.md)'de.

**Kaynak:** `main`, commit `21a94c9`, CI çalışması [45182417280](https://github.com/Bertanokt/mini-udemy/actions/runs/45182417280) (23.11.2026, başarılı) ve aynı çalışmanın `jacoco-report` artifact'ı.

## 1. Özet

| | Sayı | Sonuç |
|---|---|---|
| Birim testleri (surefire, `*Test`) | 997 | 0 hata |
| Mimari testler (ArchUnit, `common.architecture`) | 13 | 0 ihlal |
| Entegrasyon testleri (failsafe, `*IT`, gerçek PostgreSQL 17) | 184 | 0 hata |
| **Toplam** | **1194** | **CI yeşil** |
| Frontend | lint + build | yeşil (FE test aracı yok, proje kuralı) |

Test sayısının gelişimi: 10.11'de 1, 17.11 sonunda 404, 19.11'de 1053, 21.11'de 1188, 23.11'de 1194 (ilerleme raporları). 19.11'den sonraki artışın kaynağı: sertifika görüntüleme ve doğrulama (#130), bildirim API'si (#125), parola yenileme ve profil (#115, #116), yorum moderasyonu (#142), şikâyetler (#144), istemcinin kestiği bağlantı (#259) ve bileşen diyagramı testi (#91).

### Modül bazında birim + mimari testler

| Modül | Test |
|---|---|
| course | 360 |
| quiz | 167 |
| content | 86 |
| common (güvenlik, hata yönetimi, ArchUnit, bileşen diyagramı) | 81 |
| auth | 71 |
| admin | 58 |
| review | 45 |
| progress | 45 |
| notification | 39 |
| enrollment | 32 |
| certificate | 26 |
| **Toplam** | **1010** |

## 2. Coverage (JaCoCo, #89)

Hedef (test-plan › 7.4): servis katmanında (`com.miniudemy.*.service`) satır coverage'ı en az %70.

| Kapsam | Satır coverage | Dal (branch) coverage | Hedef |
|---|---|---|---|
| **Servis katmanı** (`*.service`) | **%98,2** (1537 satırın 1510'u) | %93,3 (415 dalın 387'si) | ≥ %70 ✓ |
| Genel | %96,3 (3379 satırın 3254'ü) | %79,2 | bilgi amaçlı |

Modül bazında servis katmanı: admin, enrollment, notification, progress, review %100; quiz %99,2; course %98,9; certificate %97,4; auth %97,1; content %93,1. Servis katmanında %90'ın altında kalan sınıflar: `LocalDiskStorageService` %85,1 (kapsanmayan 10 satır çoğunlukla disk G/Ç hata dalları), `StorageProperties` %80 ve `PasswordResetProperties` %71,4 (yapılandırma sınıfları; kapsanmayan sırasıyla 1 ve 2 satır).

19.11'deki ölçümle karşılaştırma: servis katmanı %98,4 → %98,2 (satır), %93,9 → %93,3 (dal). Hafif düşüşün nedeni 19.11'den sonra eklenen servisler ve yapılandırma sınıfları (parola yenileme, sertifika görüntüleme, şikâyet, yorum moderasyonu); servis sayısı arttı, oran hedefin çok üstünde kaldı.

Kaynak: `jacoco-report` artifact'ı (`jacoco.csv`). JaCoCo ajanı birim ve entegrasyon testlerinde aynı `jacoco.exec`'e yazar; rapor `verify` aşamasında, entegrasyon testlerinden sonra üretilir.

## 3. Senaryo 1–5 entegrasyon testleri

| Senaryo | Test | Sonuç | Not |
|---|---|---|---|
| 1. Kurs yayımlama | `CoursePublishingScenarioIT` (3), `ContentUploadIT` (11), `CourseEditDeleteIT` (3), `CourseUnpublishIT` (2) | ✓ | Gerçek yükleme ucuyla; gerekçeli red, yetkisiz düzenleme, yayından kaldırma |
| 2. Kayıt ve öğrenme | `EnrollmentScenarioIT` (2) | ✓ | Arama → kayıt → içerik (Range 206) → tamamlama → ilerleme |
| 3. Kaldığı yerden devam | `ResumeScenarioIT` (2) | ✓ | Son açılan ders, ilk tamamlanmamış ders, eğitmen açınca değişmez |
| 4. Sınav ve sertifika | `QuizCertificateScenarioIT` (2), `CertificateScenarioIT` (3), `NotificationScenarioIT` (1), `NotificationApiIT` (2) | ✓ | Senaryo testi (#138) kursiyerin akışını sertifikadan sonra da sürdürüyor: Sertifikalarım, girişsiz doğrulama, bildirim listesi ve okunmamış sayısı |
| 5. Eğitmen analitiği | `InstructorAnalyticsIT` (2), `InstructorAnalyticsScenarioIT` (1), `PlatformReportIT` (2) | ✓ | |
| Seed verisi | `DemoSeedIT` (8) | ✓ | Demo hesapları README'deki parolayla girer; örnek bildirimler uygulamanın metinleriyle aynı |
| Diğer uçtan uca | `PasswordResetIT` (4), `ProfileApiIT` (1), `ReviewModerationIT` (2), `ComplaintIT` (4), `CourseLearningOutcomesIT` (2) | ✓ | Parola yenileme (tek kullanım, süre, varlık sızmaması), profil, yorum gizleme, şikâyet |

## 4. Bölüm 6 kritik test durumları

| Durum | Beklenen | Test | Sonuç |
|---|---|---|---|
| Kursa kayıt olmadan özel derse erişim | 403 | `Bolum6CriticalCasesIT.case1_…` + birim `ContentDeliveryServiceTest` | ✓ |
| Mükerrer kayıt | 409, tek satır | `case2_…` + `EnrollmentServiceTest` | ✓ |
| Yetkisiz kurs düzenleme | 403 | `case3_…` + `CourseServiceTest`, `SectionServiceTest`, `LessonServiceTest` | ✓ |
| Yanlış ilerleme hesabı | 15/20 → %75, 0 → %0 | `case4_…` + `ProgressServiceTest` | ✓ |
| Dosya türü / boyutu | 415 / 413 | `case5_…` + `LocalDiskStorageServiceTest`, `ContentUploadIT` | ✓ |
| Rol × uç erişim matrisi | girişsiz 401, yanlış rol 403, sözleşme = kod | `AccessMatrixIT` (122 kontrol) | ✓ |

Bu testler `@Disabled` değildir ve silinmez (CLAUDE.md).

## 5. Kırmızı kontrol (testlerin doğru sebeple kırıldığı)

Her test issue'sunda kod bilerek bozuldu, ilgili testlerin CI'da kırıldığı görüldü, sonra geri alındı. Ayrıntılar issue/PR yorumlarında.

| Issue | Bozma | Yakalanan | Bulunan test boşluğu |
|---|---|---|---|
| #24 Bölüm CRUD | 3 | 3 | – |
| #65 Senaryo 1–3 | 3 + 2 + 3 + 2 | hepsi | Senaryo 1: ders sırasının veritabanına yazılmadığını yalnız yeniden okuyan test yakaladı |
| #32 Kayıt | 3 | 3 | – |
| #128 Değerlendirme | 4 | 4 | – |
| #56 Puanlama | 5 | 5 | **Servisin strateji seçimini hiçbir test denetlemiyordu**; 2 test eklendi |
| #44 İlerleme | 5 | 5 | %0 ve %100 uç durumları eksikti; 2 test eklendi |
| #114 İçerik/depolama | 4 | 4 | – |
| #132 Sertifika | 5 | 5 | – |
| #61 Admin/durum geçişleri | 6 | 6 | – |
| #31 Kurs/State | 6 | 6 | – |
| #139 Bölüm 6 + matris | 7 | 7 | – |
| #67 Seed | 4 | 4 | – |
| #145 Platform raporu | 6 | 5 → 6 | Tamamlanma sayımını test verisi denetlemiyordu; %50'lik kayıt eklendi |
| #138 Senaryo 4–5 | 3 | 3 | – |
| #137 Bildirim | 5 | 4 | 1 eşdeğer bozma (`distinct()`, veritabanı kısıtı zaten engelliyor) |
| #137 Teslim kuralı (PR #285) | 2 | 2 | **Dinleyici `@EventListener` yapılınca mevcut 1054 testin hepsi yeşil kalıyordu**; `NotificationDeliveryTest` eklendi |
| #138 Senaryo 4 sertifika + bildirim (PR #312) | 2 | 2 | – |

Diğer üyelerin PR'larında da aynı yöntem kullanıldı ve PR açıklamalarına yazıldı; örnekler: #303 bildirim API'si (5 bozma), #322 parola yenileme (6 bozma), #315 "hepsini okundu" kapsamı (review'da bulunan açık), #326 istemcinin kestiği bağlantı.

## 6. Bug bash bulguları (#68)

Sonuç: 8 bulgu, 0 P1. Bulgular #68'e yorum olarak yazıldı; ayrı bug issue'su açılmadı.

| # | Öncelik | Bulgu |
|---|---|---|
| 1 | P2 | Rol etiketleri İngilizce (ekran okuyucu) |
| 2 | P2 | Ondalık ayırıcı nokta |
| 3 | P2 | Süre gösterimi tutarsız (35 sn / 1 dk) |
| 4 | P3 | Sekme başlığında ders adı yok |
| 5 | P3 | Sınav şıkları ekran okuyucuda numara |
| 6 | P3 | Yorum moderasyonu etiketi tekrar ediyor |
| 7 | Not | PDF dersinde son ders (ADR-012, bilinçli) |
| 8 | Not | `errors {}` (sözleşmeye uygun) |

## 7. Başarı ölçütleri (test-plan › 7)

| Ölçüt | Durum |
|---|---|
| 1. `main`'de CI yeşil | ✓ |
| 2. Tüm P1 FR'lerin otomatik testi ya da yazılı manuel kontrolü | ✓ Matriste (#98) FR 43/44 otomatik testli; tek istisna FR-29 (akreditasyon ibaresi, ön yüzde sabit metin), manuel kontrolü bug bash'te (#68) |
| 3. Bölüm 6 testleri mevcut ve yeşil, `@Disabled` yok | ✓ |
| 4. Servis katmanında satır coverage ≥ %70 | ✓ %98,2 (23.11) |
| 5. ArchUnit ihlali yok, kurallar gevşetilmemiş | ✓ (13 mimari test; bileşen diyagramı da CI'da kodla karşılaştırılıyor, `ComponentDiagramTest`) |
| 6. Bug bash'teki P1 hataların hepsi kapalı | ✓ P1 bulgu yok (8 bulgu: 3 P2, 3 P3, 2 not; #68) |
| 7. Demo provasında senaryo 1–5 hatasız | 21.11'de temiz kurulumda beş senaryo ekranda yüründü (#70, Bertan); o gün eksik çıkan ekranlar aynı gün tamamlandı. ✓ Demo provasında beş senaryo sorunsuz çalıştı (#106). |
