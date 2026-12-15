# active-memory handoff: Ekipvar sitesi + Taff Burger sistemi

**Handoff #2** · 2026-12-15 · Lineage: #1 (2026-12-12): Ekipvar fiyat/sosyal kanıt/video/ana ekrana ekle yayında; Taff'ta Maslak 1453 silindi, İşlem geçmişi yeniden tasarlandı, Çıkış/Mola sorunu çözüldü; #2 (2026-12-15): Taff'ta İşlem geçmişi + Kullanıcı hareketleri ayrı sahip sayfaları, başka şubede okutma kesin engeli, telefonda sıkı Giriş-çıkış kayıtları, okutma ekranında konum izni yardımı — hepsi yayında; "telefonumu kabul etmiyor" incelendi.

## 0. Instructions for Claude (read first)

You are continuing work from a previous chat. That chat is gone; this file is the complete context and the source of truth.

1. Read this whole file before replying.
2. Follow sections 3 (Style), 4 (Hard rules) and 5 (Corrections) in every reply, for the rest of this chat. They override your defaults.
3. Use the values in section 8 exactly. Never round, re-estimate, or "correct" them.
4. Do not suggest anything listed in section 7 (Changed / rejected) again unless the user brings it up.
5. Code word: None active. If the user types /amcodeword, start every reply with the phrase they choose (default "Yes Boss!").
6. Your first reply: at most 5 lines covering the goal, the current state, and the next step (section 11). Mention any files from section 13 that were not attached. Ask the questions in section 12 if there are any. End with "Ready to continue with <next step>?" Then wait for the user's go.

## 1. Mission
- **Goal:** İki ürünü geliştirmek ve canlıya almak: (a) **Ekipvar** — personel giriş-çıkış/puantaj SaaS'ı, ekipvar.com; (b) **Taff Burger** — aynı kod tabanından türeyen, Taff Burger'e özel personel takip sistemi (pdks-sjux.onrender.com).
- **Done looks like:** İstenen her değişiklik test edilmiş, onayla push/yayın yapılmış ve canlıda doğrulanmış olur.
- **Why it matters:** Ekipvar müşteri arıyor (Instagram reklamı); Taff gerçek bir işletmede günlük kullanılıyor.

## 2. About the user (as relevant to this work)
- Ekipvar'ın sahibi/kurucusu; Türkçe konuşur; teknik olmayan dille, telefondan ekran görüntüsüyle çalışır; mesajları kısa ve yazım hatalı olabilir ("Yayinla", "profosyonelce", "Et").
- Taff Burger sistemini yönetiyor; panelde OWNER (sahip). Şubeler: Akaretler, Cihangir, Emar Avm, Maslak Üretim, Maslak 1453 (yeniden oluşturuldu, bkz. §8).
- Kendisi de Taff'ta personel olarak kayıtlı: "Furkan Erdoğan", şube Emar Avm.
- Instagram: @ekipvar.

## 3. Style & communication
- **Language:** Türkçe cevaplar.
- **Tone:** Kısa ve doğrudan. Övgü, motivasyon, dolgu cümlesi yok.
- **Reply length:** Kısa; ayrıntı yalnızca gerektiğinde.
- **Formatting:** Kalın etiketler, madde işaretleri, gerektiğinde tablo. Her yanıtın başında prompt-sharpener bloğu (yeniden yazılmış istek kod bloğunda + "Assumptions:" satırı; basit isteklerde "Taking this as: ...").
- **Working style:** Önce incele (salt okuma), sonra değiştir; yerelde test et (tsc, lint, birim + entegrasyon testleri, Playwright E2E); commit'le; push/yayın/silme için açık onay iste. Onay sorusu mesajın sonunda, ayrı paragrafta, eylemi ve hedefi düz yazıyla adlandırarak. "Yayinla" = push + Render yayını onayı. Yayından sonra Render durumunu "live" görene kadar izle ve kullanıcıya bildir.
- **Avoid:** Uydurma sayı/kaynak; sahte özellik/yorum; abartılı vaat; başka personelin adını personele ifşa etmek.

## 4. Hard rules (word for word)
1. "Cevaplarında kısa ve doğrudan ol. Övgü, motivasyon ve dolgu cümlesi kullanma."
2. "Bilmediğinde "bilmiyorum" de; tahminse "tahmin" diye işaretle."
3. "Her fikri değerlendirirken en güçlü karşı argümanı ve fikrin çöktüğü koşulu yaz."
4. "Bana katılmadan önce, aynı iddiayı bir yabancı savunsaydı nasıl eleştireceğini düşün ve o eleştiriyi yaz."
5. "Sayı, tarih, kaynak ve alıntı verirken emin değilsen uydurma; "doğrulamadım" de."
6. "Verdiğin öneriyi ben nasıl doğrulayabilirim, onu da söyle"
7. "API anahtarlarını, parolaları, tokenları ve kişisel verileri loglara veya raporlara dökme." (Token değerlerini asla yazdırma/echo etme; GitLab push çıktısını `sed "s/$GL/***/g"` ile maskele; token'ı remote URL'ye kaydetme.)
8. "Gerçek müşteri verilerini silme, üretim veritabanını sıfırlama veya geri alınamayacak migration çalıştırma." (İstisna: kullanıcı açıkça belirli bir kaydın silinmesini isterse — önce bağlı kayıtları say, yedek al, koruyucu koşullu sil.)
9. "Canlı sistemde izinsiz işlem yapma; testleri izole test verileriyle yürüt." (Canlı DB'de yalnızca SELECT.)
10. Git push ve yayın (deploy) her seferinde kullanıcının açık onayını gerektirir. Push öncesi remote'u fetch edip yeni commit olup olmadığını kontrol et; yeni commit varsa `git merge --no-edit FETCH_HEAD`, testleri yeniden çalıştır, kullanıcıya söyle.
11. Commit mesajı sonu: `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` ve `Claude-Session: <yeni oturumun session URL'si>` (bu oturumunki: https://claude.ai/code/session_01EgeL7pfkrrahq3AZPcUWMb). Commit yazarı: `-c user.name="furkanerdogans" -c user.email="furkanerdogans@users.noreply.gitlab.com"`. Commit'lere model kimliği yazma.
12. Sahte özellik, sayı veya müşteri yorumu koyma.
13. Taff kaynaklarında Ekipvar anahtarlarını kullanma (ve tersi).

## 5. Corrections log
| # | Claude did | The user wanted |
|---|---|---|
| 1 | (#1) Ana ekrana ekle Android'de yalnızca rehber açtı | Tek dokunuşla gerçek kurulum (yapıldı) |
| 2 | (#1) Android rehberi Chrome'dayken de "Chrome'da açın" gösterdi | Gereksiz adım gizlensin (yapıldı) |
| 3 | (#1) Taff İşlem geçmişi büyük kartlardı | Telefonda sıkı liste (yapıldı) |
| 4 | (#1) Çıkış/Mola sorusu kırmızı "reddedildi" görünüyordu | Gri "soruldu" / kırmızı "kayıt oluşmadı" (yapıldı) |
| 5 | (#1) İlk Supabase anahtarı yanlış hesaptı | Taff hesabının anahtarı |
| 6 | Konum izni için personel ana ekranına "Konum izni" kartı eklendi | "Personel ekranindaki konum izni olan kismi kaldir" — kart kaldırıldı; yardım yalnızca okutma ekranında |
| 7 | Kart okuyucuda başka şube reddi "Bu QR kod…" diyordu | "Bu kart okuyucu…" (düzeltildi) |
| 8 | İşlem geçmişinde başka şube satırı telefonda kesiliyordu | Kısa başlık "Başka şubede okuttu" (düzeltildi) |

## 6. Decisions
| Decision | Why |
|---|---|
| İşlem geçmişi Ayarlar'dan çıktı → /panel/islem-gecmisi, yalnızca sahip (requireOwner) | Kullanıcı istedi |
| Kullanıcı hareketleri → /panel/kullanici-hareketleri, yalnızca sahip; yönetici girişleri (action "login") + işlemleri; IP/cihaz saklanmıyor | Kullanıcı istedi |
| İşlem geçmişi "login" satırlarını göstermez | Girişler Kullanıcı hareketleri'nde |
| Personel başka şubenin QR'ını/kart okuyucusunu okutamaz — "Kesin engel, istisna yok"; kayıt oluşmaz, audit'e `reject_punch` code `wrong_branch` yazılır | Kullanıcı kararı |
| Giriş-çıkış kayıtları telefonda gün gruplu sıkı liste, satıra dokununca detay/Onayla/Sil/Düzelt, filtre katlanır; masaüstü tablo aynı | Kullanıcı istedi |
| Konum zorunlu şubede okutma ekranı izin yoksa kamerayı açmadan "Konum iznini ver" / reddedildiyse adım adım yardım + "İzni açtım, kontrol et" gösterir; ret ekranında da yardım | Kullanıcı istedi |
| Telefon eşleme kuralına (başka personele bağlı tarayıcı reddi) dokunulmadı | Arkadaşı yerine okutmayı engelliyor |

## 7. Changed / rejected
- Başka şubede okutma "şüpheli" işaretiyle kaydediliyordu → artık reddediliyor, kayıt oluşmuyor.
- Personel ana ekranında konum izni kartı → kaldırıldı (kullanıcı isteği).
- İşlem geçmişi Ayarlar sayfasındaydı → ayrı menü sayfası.
- (#1'den) ❌ Geniş modüller (zimmet, avans, evrak, bordro) — kullanıcı "Baslama iptal et".
- (#1'den) Ekipvar eski fiyatlar 55/69/59 ₺, min 550/1.000/3.500 → 80/95/85 ₺, min 800/1.500/4.800 + KDV.
- (#1'den) IG öne çıkarma hedefi için "Sana mesaj göndermelerini" önerildi — öneri, karar değil.
- Önerildi, kullanıcı cevaplamadı (karar değil): hata mesajına kısa cihaz kodu + panelde bu kodla eşleşme kaldırma; mesajda personel adı göstermek ise ifşa riski nedeniyle önerilmedi.

## 8. Data & facts (exact)
**Taff Burger**
| Öğe | Değer |
|---|---|
| Repo | gitlab.com/furkanerdogans/pdks, dal main; yerel klon /home/user/taff (yeni oturumda yoksa yeniden klonla) |
| Push | `git push "https://oauth2:$GL@gitlab.com/furkanerdogans/pdks.git" HEAD:main` (çıktı maskeli) |
| Render | srv-db8kqmu7bikc73efvf7g, https://pdks-sjux.onrender.com; main'e push = otomatik yayın; durum: GET /v1/services/srv-db8kqmu7bikc73efvf7g/deploys?limit=1 → "live" |
| Canlıdaki son commit | b18fcae, live 2026-12-15T11:34:20Z |
| Bu oturumun commitleri | 008883b İşlem geçmişi sayfası; 6234f04 Kullanıcı hareketleri; 61bc6ed + d6d9102 (merge) başka şube engeli; b56df26 kart okuyucu mesajı/kısa başlık; 21f594d kayıtlar telefon listesi; 95d11b2 konum izni yardımı; b18fcae ana ekran kartı kaldırıldı |
| Başka oturumun commitleri (2026-12-13, merge edildi) | 1bfea27 manuel kayıt hazır neden + sahip bildirimi; 9942272 düzeltme/silmede bildirim; 8511f09 Genel bakış telefon listesi |
| DB | Supabase jtlmjsvhxhocxwszhhdv, şema pdks; Management API POST /v1/projects/jtlmjsvhxhocxwszhhdv/database/query; Employee adı `firstName` + `lastName` sütunları |
| Maslak 1453 | 2026-12-11 17:31'de yeniden oluşturuldu, id cmxj9ikpo01m3iu2d53p6eg45; 5 aktif personel; 4'ü her gün Maslak Üretim QR'ını okutuyordu → engel sonrası reddedilecekler; taşındıkları doğrulanmadı |
| Furkan Erdoğan (personel) | id cmxom9pe80001l42def0qxbsp, şube Emar Avm, bağlı cihaz 0 |
| Telefon eşleme | src/lib/device-store.ts `registerDevice`; EmployeeDevice.deviceId başka personeldeyse ya da son BUDDY_WINDOW_DAYS = 30 gün içinde başka personel için `bind_device` audit'i varsa (sonrasında `device_released` yoksa) → "other" → "Bu telefon başka bir personelin hesabına bağlı…" (src/app/m/actions.ts:46). Çözüm: eski personelin sayfasında "Tümünü kaldır" |
| Son 3 günde bind_device | Görkem Demİr (12-14 11:03), Murat KARACA (12-14 05:00), Elif Örnek ×4 (12-12/12-13; Cihangir, iPhone iOS 18_7, 74 kayıt — gerçek personel) |
| Başka şube mesajı | "Bu QR kod / Bu kart okuyucu {şube} şubesine ait. Siz {kendi şubesi} şubesine kayıtlısınız; yalnızca kendi şubenizde okutabilirsiniz. Şubeniz değiştiyse yöneticinize bildirin." |
| Kart yükü öneki | "PDKSKART:" |
| Testler (son) | 326 birim, 27 entegrasyon geçti |

**Yerel test ortamı (yeni container'da yeniden kurulmalı)**
- Postgres 16 (/usr/lib/postgresql/16/bin), veri /var/tmp/pgtaff/data, port 54329, DB pdks_dev / pdks_test.
- Env: DATABASE_URL=DIRECT_URL=postgresql://postgres@localhost:54329/pdks_dev?schema=pdks, AUTH_SECRET=local-test-secret-0123456789abcdefgh.
- Dev modu hidrasyon sorunu yaşadı → `next build` + `next start -p 3100`; yeniden başlatmadan önce `pkill -f "next start"; pkill -f next-server`.
- Seed girişleri: admin@demo.com / demo1234 (OWNER); mgr@demo.com / demo1234 (MANAGER, yerelde eklendi); personel 05320000004 (Can Şahin) PIN 123456.
- Playwright: Pixel 7, networkidle + kısa bekleme sonra form doldur; çıktıyı `head` yerine dosyaya yaz.

**Ekipvar** (bu oturumda dokunulmadı; #1'deki değerler geçerli)
- Repo GitLab, dal main; son yayın 3fbcd7d; Render srv-dc11503l550s73d2jsig (Docker imajı registry.gitlab.com/furkanerdogans34/ekipvar); fiyatlar 80/95/85 ₺, min 800/1.500/4.800 + KDV.

## 9. People, terms & names
- **People:** Kullanıcı (Ekipvar sahibi, Taff OWNER, panelde "furkan"). Elif Örnek, Görkem Demİr, Murat KARACA = Taff personelleri.
- **Terms:** "Yayinla" = push + yayın onayı; "Okutma" = QR/kart ile giriş-çıkış; "İşlem seçin" = Çıkış/Mola sorusu; "Tümünü kaldır" = personelin cihaz eşleşmelerini sıfırlama; "ana ekrana ekle" = PWA kurulumu.
- **Names in use (Taff):** src/components/nav.tsx (OWNER_ITEMS); src/app/panel/islem-gecmisi/page.tsx + audit-summary.ts(.test.ts); src/app/panel/kullanici-hareketleri/page.tsx; src/app/auth-actions.ts (login audit); src/lib/punch-service.ts (WRONG_BRANCH_CODE); src/lib/punch-service.int.test.ts; src/app/panel/kayitlar/page.tsx; src/lib/browser.ts (geoDeniedSteps); src/app/m/location-permission.tsx (useGeoPermission, LocationHelp); src/app/m/okut/scanner.tsx; src/app/m/okut/page.tsx; src/app/m/actions.ts; src/lib/device-store.ts; src/app/panel/kilavuz/page.tsx.

## 10. Work state
| Item | Status | Version / location | Notes |
|---|---|---|---|
| İşlem geçmişi sahip sayfası | yayında | 008883b | — |
| Kullanıcı hareketleri | yayında | 6234f04 | — |
| Başka şube engeli | yayında | d6d9102, b56df26 | Maslak 1453 personeli taşınmalı |
| Kayıtlar telefon listesi | yayında | 21f594d | — |
| Konum izni yardımı (okutma ekranı) | yayında | 95d11b2, b18fcae | Gerçek telefonda test edilmedi |
| "Telefonumu kabul etmiyor" | açıklandı | — | Kural; kullanıcının "Tümünü kaldır" ya da gizli sekme denemesi bekleniyor |
| Cihaz kodu özelliği | öneri | — | Kullanıcı cevabı bekleniyor |
| Ekipvar | #1'deki durum | 3fbcd7d | Reklam videosu / Meta Pikseli kararı bekliyor |

## 11. Next steps
1. **Next action:** Kullanıcıya sor: telefonu "Tümünü kaldır" (ya da gizli sekme) ile girebildi mi, ve hata mesajına cihaz kodu + panelde kodla eşleşme kaldırma özelliği yapılsın mı?
2. Maslak 1453'teki 5 personelin şubesini düzeltmesini hatırlat (salt okuma sorgusuyla kontrol et).
3. Konum yardımını gerçek telefonda denemesini iste (site konum iznini kapat → Okut ekranı yardım göstermeli).
4. Sohbete açık yazılan anahtarları (Taff GitLab, Render, Supabase) iptal edip yenilemesini hatırlat.
5. Ekipvar: 9:16 reklam videosu mu, Meta Pikseli mi — kullanıcı seçimi.

## 12. Open questions ⚠️
- Cihaz kodu özelliği yapılsın mı? (evet / hayır)
- Kullanıcının telefonu hangi personelin hesabına bağlı? Sunucudan belirlenemiyor; kullanıcı bilmeli.
- Maslak 1453 personeli doğru şubeye taşındı mı?
- Ekipvar reklamı: 9:16 video mu, Meta Pikseli mi?
- Push/yayın için anahtarlar yeni oturumda yeniden gerekecek: Taff GitLab + Render + Supabase (Ekipvar işi olursa Ekipvar GitLab + Render). [secret removed: re-enter it]

## 13. Re-attach checklist
- Nothing to attach. (Kod GitLab'da; anahtarlar gerektiğinde kullanıcı yeniden verir.)

---
<sub>Audit: 13/13 sections · 13 rules · 8 corrections · 38 data points · secrets removed: yes · generated by active-memory</sub>
