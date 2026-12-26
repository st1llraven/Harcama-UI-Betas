# Harcama `v2.0-beta` — Dribbble Karşılaştırması, Kod Tabanı Denetimi ve Nihai Yol Seçimi Raporu

> **Durum:** Karar Öncesi Strateji & Mimari Raporu — [Harcama](https://github.com/st1llraven/Harcama) üretim deposuna ve mevcut [design.md](../beta-1/design.md) / [harcama_beta_demo.html](../beta-1/harcama_beta_demo.html) dosyalarına **henüz dokunulmamıştır**.  
> **Metodoloji:** 4 uzman alt-ajan iki dalgada çalıştırıldı — *İş 1A* (Dribbble & Flagship Fintech Karşılaştırması), *İş 1B* (v1.2 Fonksiyon Sözleşmesi & UX Denetimi), *İş 2A* (Sıfırdan 3 Majör UI/IA Yönü), *İş 2B* (Design Director & Nihai Yol Seçimi).  
> **Değişmez İlkeler:** %100 fonksiyon koruma (`AppState` şema uyumlu), manuel-öncelikli TR finans gerçeği, tek el başparmak hızı, WCAG 2.2 AA (`≥ 4.5:1`), `tabular-nums`, Android/iOS/Web performansı ve sade/sakin görsel disiplin.

---

## 1. Yönetici Özeti ve 4 Ajanın Ortak Teşhisi

> [!IMPORTANT]
> **Kesin Öneri: `Yol B+ — "Harcama OS"` (`93 / 100`)**  
> Mevcut [v2.0-beta taslağı](../beta-1/design.md) teknik hijyen açısından büyük bir sıçrama yaptı (opak Layer 1 içerik, seçici Liquid Glass, WCAG AA doğrulaması). **Ancak görsel ve mimari olarak yarı yolda kaldı:** *"jenerik Tailwind koyu tema kart akışı + v1.2'nin parçalı 4 sekmeli bilgi mimarisi"*.

Dört bağımsız ajanın kesiştiği 3 temel bulgu:
1. **Harcama'nın en büyük süper gücü gizli kalıyor:** Uygulamayı sıradan takipçilerden ayıran motor `Banka & Nakit − Kesin Sabit Ödemeler (Abonelik + Taksit) ÷ Maaşa Kalan Gün` formülüdür ([`calculateDailySpendable`](https://github.com/st1llraven/Harcama/blob/main/src/utils/budgetUtils.ts#L444-L542)). Ne v1.2'de ne beta demoda kullanıcıya zihinsel çıkarma yaptırmadan **`Bugün Harcayabilirsin: 448,00 ₺`** yanıtı ilk bakışta verilmiyor.
2. **v1.2'de ciddi yapısal dağınıklık ve canlı hatalar var:** 4 monolitik dosyada `13.676` satır kod, **26 aktif `<AppModal>` + 1 ölü kopya = 27 modal**, 5 ayrı kredi kartı borç ödeme yolu, çelişen iki farklı `"Günlük Limit"` hesabı ve hiç kullanılmayan (`0%`) `react-native-reanimated 4.7.1`, `react-native-gesture-handler ~3.3.0` ve `expo-router ~58.0.34` altyapısı.
3. **Sıfır veri şeması değişikliğiyle devrim yapılabilir:** Mevcut `AppState` verisinden **Net Değer**, **Maaş Döngüsü Temposu**, **İşlem Öncesi Canlı Limit Etkisi**, **Otomatik Öğrenilen Sık Harcama Şablonları** ve **Birleşik Günlük Gündem** doğrudan türetilebiliyor.

---

## 2. İş 1A — Dribbble & Amiral Gemisi Fintech Karşılaştırması

İncelenen referanslar: **Copilot Money** (ADA Finalist), **Monarch Money** (Flex Budgeting), **Revolut 10**, **Apple Card / Apple Wallet** (iOS 26 Liquid Glass), **Wise**, **Mercury Personal**, **Origin Financial**, **Cleo**, **Monobank**, **Buddy**, **Cashew**, **Fold**, **Flighty** (ADA Winner) ve 2025–2026 Apple Design Award craft örnekleri (**Tide Guide**, **Moonlitt**, **The Outsiders**).

### 2.1 On Boyutta Doğrudan Karşılaştırma

| # | Boyut | 1. Harcama v1.2 (Üretim) | 2. Harcama v2.0-Beta Taslağı | 3. Dribbble & 2025–2026 Amiral Gemileri |
|---|---|---|---|---|
| **1** | **Görsel Kimlik & Craft** | Her yerde yarı saydam cam + 3 katman aurora; Light mod WCAG AA'da kalıyor (`#059669`: `3.48:1`, `#0891B2`: `3.40:1`). Kalabalık ama dokulu. | Teknik olarak temiz (opak Layer 1, seçici glass, WCAG `≥ 4.73:1`). **Fakat** `#090D16 / #111827 / #60A5FA` stok Tailwind koyu tema paleti; imza kimlik yok. | **0.5 sn'de tanınan DNA:** Copilot sıcak derin lacivert + tempo eğrisi; Apple Card titanyum; Flighty havacılık hassasiyeti; Wise güven yeşili; Revolut atmosferik üst ışık. |
| **2** | **Hero / Ana Metrik Anlatımı** | Dev `Güncel Kalan Para` + gömülü `Günlük Limit` kutusu + maaş alt bilgisi; yoğun ama birbirine bağlı. | Çerçevesiz `Kalan Bakiye` + altta ayrı düz `6px` `Günlük Limit` barı. Demoda `-6.4k` sabit ödeme notu düştü; `828 − 380` zihinsel hesap gerektiriyor. | **Eyleme dönük tahmin:** Copilot/Monarch **`Kalan Güvenli Harcama`** + `Temponun önündesin` rozeti; Revolut `Likidite ↔ Net Değer`; Flighty canlı pist göstergesi. |
| **3** | **Navigasyon & Bilgi Mimarisi** | 4 etiketsiz ikon sekme + orta `+`, yatay kaydırmalı pager, belirsiz `lock-closed` ikonu, Özet'te 10+ blok. | 4 etiketli sekme (`Özet`, `Takvim`, `Kartlar`, `Birikim`) + sağda ayrık `+` FAB (`52×52`). **Eksik:** Demoda `Ara`/`Kayıtlar` düştü, Özet'te `380 ₺` iki kez yazıyor. | **Progresif açılım + anlık arama:** Revolut/Monarch sade sekme kabuğu + ana ekranda son 3–5 işlem + küresel arama; iOS 26 ayrık aksiyon butonu. |
| **4** | **Veri Görselleştirme** | `SpendingChart`: `24px` kolon, `9.5pt` limit etiketi, 3 nokta lejant. Kategoriler iki kez çiziliyor (baloncuk + 2 sütunlu grid). | Lejant temizlendi, `▲`/`◆` eklendi **ama** demoda sütunlar `20px`'e (`7px` bar, `opacity: 0.34`) küçüldü. Kategoriler ikonlarını kaybedip `10px` noktaya indi. | **Etkileşimli & kıyaslamalı grafik:** Copilot **Kümülatif Tempo Eğrisi**, Apple Stocks/Tide Guide **parmakla sürüklemeli haptic grafik**, Monarch `36–40px` ikon squircle + geçen aya göre değişim (`↓%12`). |
| **5** | **Hızlı İşlem Girişi (`+`)** | `QuickNumpadModal`: 8 katmanlı dikey kalabalık; ama kategori ve kart tek dokunuşta görünür. | **En büyük kazanım:** Düz/çerçevesiz Apple Pay–Wise tarzı numpad. **3 regresyon:** (1) Kategori `+ Not` içine gizlendi, (2) Canlı `.` biçimleme/ölçekleme yok, (3) İşlem sonrası kalan limit önizlemesi yok. | **1–2 sn ergonomi:** Wise canlı etki önizlemesi + Apple Cash otomatik küçülen rakam + Cashew satır içi hesap makinesi ve görünür kategori/kart hapları. |
| **6** | **Takvim & İşlem Akışı** | 6 mikro noktalı 7 sütunlu grid (renk körlüğünde karmaşık), altında gömülü `Düzenli Akışlar`. | 3 nokta + `DayInspector`. **Eksik:** Limit **aşım** günleri şeffaf, limit altı yeşil (ters polarite!); `40 ₺` ile `820 ₺` aynı görünüyor. | **Yoğunluk kodlu takvim + birleşik akış:** Apple Fitness mikro halkaları, Copilot yaklaşan abonelik geri sayım rayı (`2 gün sonra`), Monarch aranabilir birleşik akış. |
| **7** | **Kartlar & Cüzdan** | EMV çip, temassız dalga, parlama içeren kart karuseli + altta aynı kartların tekrarı (`CardsTab.tsx`). | ISO `1.586:1` kart destesi. **Regresyon:** Kartlar düz 2 duraklı gradyan dikdörtgene indi (çip/dalga/ışık yok); kart kaydırınca alttaki detay kartı güncellenmiyor! | **Dokunsal & bağlı cüzdan:** Apple Wallet / Revolut 10 — karta kaydırdıkça alttaki kullanım oranı, ekstre/son ödeme geri sayımı ve taksitler dinamik değişir. |
| **8** | **Mikro Etkileşim & Haptics** | Reanimated ve Gesture Handler kurulu ama `0%` kullanılıyor; haptic yok. | Spec Reanimated 4 + `expo-haptics` içeriyor. **Eksik:** Odometer rakam geçişi, grafik tarama haptiği, seri/hedef kutlama anı yok. | **Olgun dokunsal zanaat:** Flighty/Apple Card yuvarlanan rakamlar, grafik üzerinde tık-tık haptic scrubbing, swipe satır aksiyonları, abartısız metalik ışıltı. |
| **9** | **Tipografi & Ritim** | `Plus Jakarta Sans`, ondalıklı padding (`13.5`, `15.5`), `9.5pt` metin, ASCII `-`. | `11pt` alt sınır, `tabular-nums`, Unicode `−`, 8px grid, kutusuzluk. **Ritim hatası:** Özdeş `24px` yarıçaplı `.h-card` dizisi monoton; `44px`'te `-1.8px` tracking uzun `124.850,00 ₺`'yi sıkıştırıyor. | **Editoryal ritim kontrastı:** Çerçevesiz hero + simetrik 2'li metrik + geniş grafik + hairline liste. Light mod yüzen camda koyu dış çerçeve (`rgba(17,19,24,0.09)`). |
| **10** | **Boş / İçgörü / Kutlama** | Basit 3 adımlı ilk kurulum kartı; içgörü veya seri vurgusu yok. | `Harcamasız önizle` eklendi ama `6 harcamasız · 11 limit altı` `12px` gri dipnotta gömülü; içgörü ve hedef ETA yok. | **Proaktif & sessiz dopamin:** Copilot/Origin tek satır bağlamsal içgörü; Monobank/Monarch hedef ETA + tek tık `+500 ₺`; abartısız kilometre taşı rozeti. |

### 2.2 Mevcut `v2.0-beta` Demosunda Tespit Edilen 8 Somut Regresyon / Eksik
1. **Stok Tailwind paleti & monoton kart yığını:** `#090D16 / #111827 / #60A5FA` ve aynı padding/yarıçapa sahip ardışık kartlar özgün marka hissi yaratmıyor.
2. **Zihinsel hesap gerektiren `Günlük Limit` barı:** `828 ₺` ve `380 ₺` verip kalan `448 ₺`'yi gizliyor; `-6.4k` sabit ödeme bağlamını düşürüyor.
3. **Özet'te tekrar eden `"Bugün 380 ₺"` & kayıp `Son İşlemler`:** İki komşu kart aynı `380 ₺`'yi tekrar ederken gerçek işlemler (öğle yemeği, kahve) görünmüyor.
4. **`SpendingChart` zayıflaması:** [design.md](../beta-1/design.md) `≥ 32px` kolon isterken [harcama_beta_demo.html](../beta-1/harcama_beta_demo.html) `20px` kolon ve `0.34` opaklıkta `7px` bar çizdi; sürükle-tara yok.
5. **İkonsuz `CategoryBreakdownCard`:** Tasarlanan 8 kategori ikonu yerine yalnızca `10px` çıplak noktalar kaldı.
6. **Bağlantısız & düz `PhysicalCardDeck`:** EMV çip, temassız dalga ve sheen kayboldu; kart kaydırmak alttaki detayı değiştirmiyor.
7. **`QuickNumpadSheet` kategori gizlenmesi:** Aktif kategori `+ Not` içine gömüldü; canlı binlik `.` biçimlemesi ve işlem sonrası limit önizlemesi eksik.
8. **Light mode cam kenarlığı & ters takvim polaritesi:** Açık modda beyaz `.liquid-glass` kenarlığı `#FFFFFF` kart üzerinde eriyor; takvimde limit aşım günleri şeffaf bırakılmış.

### 2.3 Kesin Reddedilecek 10 "Dribbble Tuzağı"
1. **2–3 haneli `\$42` / `\$1,240` tasarımlar:** `124.850,00 ₺` ve `42.990,00 ₺` gibi **7–11 karakterli** TR tutarlarında kırılan 3 sütunlu sıkışık kutular ve sabit fontlu numpad'ler.
2. **ABD Plaid / otomatik banka senkronu varsayımı:** Harcama manuel-öncelikli ve gizlilik odaklıdır; `+` hızlı giriş ve `Sapma / Mutabakat` asla geri plana itilemez.
3. **Her yerde cam / neon mesh blob:** Android scroll FPS'ini öldürür, WCAG AA'yı bozar ve iOS 26 HIG'i ihlal eder.
4. **Ekranın `%40`'ını yiyen `220px` donut grafikler:** 8 TR kategorisinde oran okunabilirliğini bozar ve dikey alanı israf eder.
5. **`11pt` altı gri metinler & `300 Light` rakamlar:** Dış mekânda orta segment Android'de kaybolur.
6. **Etiketsiz yalnızca ikonlu tab barlar:** `lock`/`diamond`/`layers` öğrenilebilirliği düşürür.
7. **Tab bar'ın ortasını çalan parlayan mor `"Ask AI"` küresi:** 1 saniyelik harcama girişini yavaş bir chatbot'la bozar; yerine 0ms deterministik yerel içgörü kullanılır.
8. **Çocuksu maskotlar, alaycı mesajlar ve konfeti patlamaları (Cleo klonları):** `28.000 ₺` kart borcunda stres yaşayan yetişkin kullanıcıya yakışmaz.
9. **Saf `#000000` OLED zemin & jilet gibi beyaz çerçeveler:** Halation/göz yorgunluğu yaratır ve çökük input kademesi bırakmaz.
10. **Kaotik farklı yükseklikli bento yığınları:** `360dp` Android ve Dynamic Type XL altında görsel çorbaya döner.

---

## 3. İş 1B — Harcama v1.2 Fonksiyon Sözleşmesi, Hatalar ve Teknik Kapasite

[Harcama](https://github.com/st1llraven/Harcama) (`21.150` satır `src/`) üzerinde yapılan tam okuma-only denetim:

### 3.1 Pazarlık Dışı Fonksiyon Sözleşmesi (10 Alan)
1. **Maaş Günü / Günlük Limit Motoru:** [`calculateDailySpendable`](https://github.com/st1llraven/Harcama/blob/main/src/utils/budgetUtils.ts#L444-L542) (`targetDay` 1–31, ödenmemiş abonelik + taksit düşümü, gün başı bakiye stabilitesi), otomatik `dailyLimitSnapshots`, gelecek ay öngörüleri.
2. **Harcama, Gelir & Kart Borcu Ödeme CRUD:** 8 kategori, akıllı son kullanılan kart, `Kart Dışı`, geçmiş bakiye kaydı öncesi tarihte çift düşüm önleyen geriye dönük koruma (`shouldDefaultDeductForDate`), tam iade/düzeltme destekli düzenleme & silme.
3. **Takvim, Arama & Çift Yönlü Bakiye Kaydı:** `Pzt–Paz` TR grid, arama (not/kategori/kart + filtre), son gün güncellenince `appState.cards` otomatik mutabakatı (`syncCardsFromBalanceRecord`).
4. **Düzenli Gelirler & Abonelikler:** Otomatik ay devri (`ensureMonthExists`), **Mühlet (`durationMonths`)**, `Durdurulanlar` & `Süresi Bitenler`, `Tarihinde Çekildi / Yeni Ödedim`, `Yattı / Çekildi` onay akışı, 7 günlük yaklaşan ödemeler.
5. **Banka, Kredi Kartı, Taksit & Nakit:** Otomatik veya **Manuel Kalan Limit** (bloke taksitler için TR bankacılığında kritik!), `Hesap Kesim / Son Ödeme`, özel aylık vade tutarlı `Taksitler`, hesaplar arası transfer, opt-in `Nakit Cüzdan` (`Bankadan Çek / Bankaya Yatır`).
6. **Sapma / Mutabakat (`budget` & `anchor` modu):** `baselineAnchor` referans çapa seçimi, `Bugünü İşle` tek dokunuş senkronizasyon.
7. **Günlük Disiplin & Analitik:** `Harcamasız` & `Limit Altı` serisi, `autoCountPastNoSpendDays`, `14G/Ay` grafik, kategori drill-down.
8. **Kumbara & Hedefler:** `savingsLogs` (50 kayıt, opsiyonel banka kartı bağlantısı) + `goals` (`targetMonths` → aylık öneri).
9. **Bildirimler & Özel Anımsatıcılar:** Abonelik bazlı bağımsız `Ödeme / İptal` kuralları, çoklu günlük saat, haftanın günleri, erteleme (`+5/+10/+15/+30 dk`), `trackOnCalendar` ile takvimde günlük tik.
10. **Uygulama Araçları:** `Gizlilik Modu`, 25 adımlı `Geri Al`, `lowBalanceThreshold` (varsayılan `4.000 ₺`), `Sistem/Açık/Koyu`, JSON yedek/kopyala/içe aktar/sıfırla, 3 adımlı ilk kullanım kartı ve eski kayıt geriye dönük uyumluluğu (`schoolMealDays` dahil).

### 3.2 v1.2'de Tespit Edilen Kritik Mimari Sorunlar & Canlı Hatalar

> [!WARNING]
> **26 Aktif `<AppModal>` + 1 Ölü Kopya = 27 Modal** (`src/app/index.tsx`: 3+1 ölü, `QuickNumpadModal`: 1, `RemindersSection`: 1 iç içe, `OverviewTab`: 5, `ExpensesTab`: 5, `CardsTab`: 8, `GoalsTab`: 3) — **4 dosyada `13.676` satır kod**.

- **Aşırı akış tekrarı:** `3` ayrı Gider modalı, **`5` ayrı Kredi Kartı Borcu Ödeme yolu**, `3` ayrı Gelir modalı, `2` uyumsuz Bakiye Kaydı modalı ([`CardsTab`](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx) kredi borcunu atlıyor!).
- **Canlı Hata #1 — Gelir modunda `"Düşülecek"` etiketi:** [`QuickNumpadModal.tsx`](https://github.com/st1llraven/Harcama/blob/main/src/components/QuickNumpadModal.tsx#L502) `Gelir` modunda karttan düşülecekmiş gibi etiket basıyor ve sabit `'Gelir'` adı kullanıyor.
- **Canlı Hata #2 — Çelişen `"Günlük Limit"` hesabı:** `OverviewTab` `calculateDailySpendable().dailyLimit` kullanırken, `ExpensesTab` (Takvim) aynı etiketle `metrics.referenceDailyLimit` gösteriyor ve Takvim'deki `Harcamadım` yanlış snapshot yazıyor.
- **Canlı Hata #3 — Geçmiş ayda `Sapma` kilitlenmesi:** `CardsTab` ay seçiciyi gizlediği hâlde `activeMonth` okuduğu için, Takvim'de geçmiş aya gidip Kartlar'a geçen kullanıcıda `Sapma` kilitleniyor.
- **Canlı Hata #4 — 3 Katman İç İçe Modal Riski:** Ayarlar → Anımsatıcılar → Özel Anımsatıcı Ekle ([`RemindersSection.tsx`](https://github.com/st1llraven/Harcama/blob/main/src/components/RemindersSection.tsx#L608)) iOS'ta modal yığılma riski taşıyor.
- **Canlı Hata #5 — Gizlilik Modu Sızıntıları:** [`CardsTab.tsx`](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx#L1572) ve [`#L1731`](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx#L1731) maskelemesiz `formatTRY` yazdırıyor.
- **Jest & Depolama Sorunları:** Kök yatay `ScrollView` pager (`index.tsx:2954`), grafik ve kart karuseliyle çakışıyor; AsyncStorage'a 25 tam derin `AppState` klonu yazılırken `Geri Al` yalnızca 3 saniyelik toast'ta erişilebiliyor.

### 3.3 Kullanılmayan Kurulu Güç (Expo SDK `~58.1.1`, RN `0.88.1`, React `19.3.0`)
- **`0%` kullanılan ama zaten kurulu:** `react-native-reanimated 4.7.1`, `react-native-gesture-handler ~3.3.0`, `expo-router ~58.0.34` (`typedRoutes: true`), `@expo/ui ~58.1.0`, `expo-symbols ~58.0.5`.
- **Düşük maliyetli Expo Go uyumlu ekler:** `expo-haptics` *(onaylı)* + **`react-native-svg`** *(önerilen — Pace eğrisi, hedef halkası, EMV çip için; Web tam uyumlu)*.
- **Eklenmeyecek:** `@shopify/react-native-skia` (Expo Go'yu bozar, zorunlu dev-build getirir).

---

## 4. İş 2A — Sıfırdan 3 Majör UI/IA Yönü (+ Hibrit)

Mevcut yapıya bağlı kalmadan, aynı `AppState` verisiyle (sıfır şema migrasyonu!) türetilebilen **5 gizli değer** keşfedildi:
1. **Net Değer** (`Banka + Nakit + Kumbara + Hedefler − Kredi Borcu`)
2. **Maaş Döngüsü Temposu** (ideal doğrusal harcama hızına göre `+X ₺` önde / geride)
3. **İşlem Öncesi Canlı Limit Etkisi** (`Bugün kalan: 448 ₺ → 188 ₺`)
4. **Otomatik Öğrenilen Top 3–4 Sık Harcama Şablonu** (`dailyExpenses` geçmişinden)
5. **Birleşik Günlük Gündem** (bugünkü harcamalar + vadesi gelen abonelik/gelir + `trackOnCalendar` anımsatıcıları)

| Boyut | **Yol A — Sakin Editoryal** | **Yol B — Günlük Yaşam & Akış OS** | **Yol C — Modüler Bento & Canlı Akış** | **Yol B+ — Harcama OS (Hibrit)** |
|---|---|---|---|---|
| **Navigasyon** | 4 Sekme (`Özet · Takvim · Kartlar · Birikim`) + `+` | **3 Sekme (`Bugün · Akış · Cüzdan`) + `+`** | 3 Sekme (`Kokpit · Zaman · Cüzdan`) + `+` | **3 Sekme (`Bugün · Akış · Cüzdan`) + `+`** |
| **Ana Hero** | `Kalan Bakiye` (altında Günlük Limit + formül) | `Bugün Kalan Limit` + Payday Tempo Pisti | Canlı Para Şelalesi (`Banka − Sabit ÷ Gün`) | **Eşleşmiş Safe-to-Spend Hero + `Nasıl? ▾` Şelalesi + Sabit Likidite Şeridi** |
| **Takvim & Arama** | Statik ay takvimi + altında düzenli akış | Katlanır `Hafta↔Ay` + Kronolojik `Akış` + Satır içi arama | Çift modlu `Zaman` (`Takvim \| Akış`) | **Katlanır `Hafta↔Ay` + Satır içi arama + Yaklaşan 7G + Düzenli** |
| **Kartlar & Birikim** | Yatay deste + alt liste; Birikim ayrı sekme | `Cüzdan` (`Net Değer` + `Kartlar \| Birikim`) | Apple Wallet Dikey Fan Stack (Birikim Kasası dahil) | **`Cüzdan` (`Likidite \| Net Değer` + Bağlı ISO Deste + `Tümünü Listele`)** |
| **Hızlı Giriş (`+`)** | Numpad + canlı limit etkisi | Numpad + sık şablonlar + uzun basış | 4 mod (`Gider\|Gelir\|Kart Öde\|Transfer`) | **4 mod + sık şablonlar + görünür kategori + canlı etki + uzun basış** |
| **Grafik** | Haptic scrub barlar | Haptic scrub barlar | Copilot Burn Curve | **Çift Modlu `Günlük \| Tempo` (Haptic scrub + SVG eğri)** |
| **Efor / Risk** | 3–4 hf · Düşük | 4–6 hf · Orta | 6–8 hf · Orta-Yüksek | **4–5 hf · Düşük-Orta** |

---

## 5. İş 2B — Kesin Yol Seçimi: `Yol B+ ("Harcama OS")`

### 5.1 100 Puanlık Ağırlıklı Değerlendirme Matrisi

| Değerlendirme Kriteri | Ağırlık | Yol A | Yol B | Yol C | **Yol B+ (Kazanan)** | Gerekçe |
|---|---:|---:|---:|---:|---:|---|
| 1. TR Finans Misyonu & Maaş/Günlük Limit Netliği | **20** | 15 | 18 | 17 | **19** | `Bugün Harcayabilirsin` #1 + `Nasıl? ▾` nakit şelalesi |
| 2. Sıfır Fonksiyon Kaybı & IA Tutarlılığı | **20** | 15 | 18 | 15 | **19** | 3 net sütun + 27 modal → 7 native route; Fan Stack gizleme riski yok |
| 3. Görsel Kimlik, Flagship Craft & Duygu | **15** | 9 | 12 | 14 | **14** | Özgün palet + EMV ISO kart + `Günlük\|Tempo` + `36×36` squircle |
| 4. Günlük 1-Saniye Hız & Başparmak Ergonomisi | **15** | 11 | 14 | 13 | **15** | ~90px geniş sekmeler + uzun basış FAB + şablonlu 4-mod Numpad |
| 5. Erişilebilirlik (`7–11` hane `₺`, WCAG, Dynamic Type) | **10** | 9 | 9 | 6 | **9** | Tek sütunlu TR tutar güvenliği; Bento/Fan Stack kırılmaları önlendi |
| 6. Expo SDK 58 / RN 0.88 / Reanimated 4 / Web | **10** | 9 | 9 | 6 | **9** | Skia'sız %100 Expo Go & Web uyumu; gerçek router ile sıfır jest savaşı |
| 7. Solo Sürdürülebilirlik & Kod Temizliği | **10** | 8 | 8 | 5 | **8** | Modüler `src/ui/` + 7 route + sıfır `AppState` şema migrasyonu |
| **TOPLAM** | **100** | **76** | **88** | **76** | **93** | **En yüksek ürün değeri / en düşük kırılganlık** |

**Neden Yol A ve Yol C'nin bazı parçaları elendi?**
- *Yol A'dan elenen:* Dengesiz 4 sekme (ayda 1–2 açılan `Birikim` ana sekme, abonelikler `Takvim` altında gömülü) ve zihinsel çıkarma isteyen bar.
- *Yol C'den elenen:* (1) `360dp` telefonda `124.850,00 ₺` ile taşan asimetrik 2 sütunlu Bento Grid, (2) 2 banka + 3 taksitli kredi + Nakit + Birikim Kasası için VoiceOver ve keşif sorunu yaratan Dikey Fan Stack, (3) İlk çekirdeği geciktirecek ağır "What-If" simülatörü *(Faz 5'e ertelendi)*.

### 5.2 Özgün Marka Paleti — *Obsidian Graphite & Alabaster Porcelain + Aegean Cobalt*

> [!TIP]
> Tüm kontrast oranları Python WCAG bağıl parlaklık formülüyle `canvas`, `surface1`, `surface2` ve soft-tint rozet dolgularına karşı **doğrulanmıştır**. Light modda eriyen beyaz cam kenarlığı `border.glass: rgba(17, 19, 24, 0.09)` ile düzeltilir.

| Token | Dark (*Obsidian Graphite*) | Kontrast (`canvas..s2` / `soft16`) | Light (*Alabaster Porcelain*) | Kontrast (`canvas..s2` / `soft10`) |
|---|---|---|---|---|
| `bg.canvas` | `#0A0B0F` | — *(saf siyah yasak)* | `#F5F4F0` | — |
| `bg.surface1` | `#12141B` | Elevation step `1.07:1` | `#FFFFFF` | — |
| `bg.surface2` | `#1A1D27` | Elevation step `1.09:1` | `#ECEAE3` | — |
| `bg.surface3` | `#232735` | — | `#E2DFD6` | — |
| `bg.sheet` | `#101218` | — | `#FFFFFF` | — |
| `border.glass` | `rgba(242,243,247,0.14)` | Dış speküler kenarlık | `rgba(17,19,24,0.09)` | **Beyaz kart üzerinde net kenar** |
| `text.primary` | `#F2F3F7` | **15.16–17.74:1** | `#111318` | **15.44–18.58:1** |
| `text.secondary` | `#9DA3B4` | **6.67–7.80:1** | `#4D5260` | **6.48–7.80:1** |
| `text.tertiary` | `#81889B` | **4.75–5.55:1** *(soft16 içinde kullanılmaz: `4.22:1`)* | `#606573` | **4.84–5.82:1** (`soft10`: `5.10:1`) |
| `accent.primary` | `#7D91FF` | **5.90–6.90:1** / `soft16`: **`5.09:1`** | `#2E43D6` | **6.04–7.27:1** / `soft10`: **`6.19:1`** |
| `accent.fab` | `#3449DE` | `#FFFFFF` metin: **`6.66:1`** | `#2E43D6` | `#FFFFFF` metin: **`7.27:1`** |
| `semantic.income` | `#36D69E` | **9.02–10.55:1** / `soft16`: **`7.25:1`** | `#046C4E` | **5.35–6.44:1** / `soft10`: **`5.54:1`** |
| `semantic.expense` | `#FB7185` | **6.25–7.31:1** / `soft16`: **`5.42:1`** | `#BE123C` | **5.22–6.29:1** / `soft10`: **`5.28:1`** |
| `semantic.warning` | `#FBBF24` | **10.07–11.78:1** / `soft16`: **`7.93:1`** | `#A14A07` | **4.99–6.00:1** / `soft10`: **`5.20:1`** |
| `semantic.noSpend` | `#38BDF8` | **7.85–9.18:1** / `soft16`: **`6.47:1`** | `#0369A1` | **4.93–5.93:1** / `soft10`: **`5.13:1`** |
| `semantic.reminder` | `#B392F0` | **6.63–7.76:1** / `soft16`: **`5.61:1`** | `#6D28D9` | **5.90–7.10:1** / `soft10`: **`6.04:1`** |

*Not:* `text.tertiary` koyu modda yalnızca `canvas`, `surface1` ve `surface2` üzerinde (overline/eksen etiketi) kullanılır; renkli soft-tint rozetlerin içinde kendi semantik rengi (`≥ 5.09:1`) veya `text.secondary` kullanılır.

### 5.3 Yeni Expo Router Mimarisi (27 JS Modal → 7 Native Rota)

```mermaid
flowchart TD
    Root["src/app/_layout.tsx (GestureHandlerRootView + BudgetProvider + ThemeProvider)"]
    Tabs["(tabs)/_layout.tsx (FloatingTabBar: 3 Sekme + Ayrık + FAB)"]
    Root --> Tabs
    Tabs --> T1["index.tsx — Bugün (Karar, Gündem, Tempo Grafik, Kategori)"]
    Tabs --> T2["flow.tsx — Akış (Arama, Katlanır Takvim, 7G, Düzenli)"]
    Tabs --> T3["wallet.tsx — Cüzdan (Likidite/Net Değer, ISO Deste, Birikim)"]

    Root --> S1["quick-entry.tsx (formSheet: 4-Mod Smart Numpad)"]
    Root --> S2["balance-reconcile.tsx (formSheet: Bakiye Kaydı + Sapma)"]
    Root --> S3["card-form.tsx (formSheet: Kart, Taksit, Nakit)"]
    Root --> S4["goal-form.tsx (formSheet: Kumbara & Hedef)"]
    Root --> S5["reminders.tsx (modal: Bildirim & Anımsatıcı Merkezi)"]
    Root --> S6["settings.tsx (modal: Tema, Bütçe, Yedek, Sıfırla)"]
    Root --> S7["history.tsx (formSheet: 25 Adımlı Geri Al & Bakiye Arşivi)"]
```

### 5.4 `Bugün` Ekranı ve Ekran Özeti Planı

```text
  26 Aralık, Cmt                     History  Eye  Sliders   TopHeader (çerçevesiz)

                  BUGÜN HARCAYABİLİRSİN                      Çerçevesiz Eşleşmiş Hero
                       448,00 ₺                              (40pt/22pt, odometer)
            [===========>--------------]  %46                (6px runway bar)
          380 / 828 ₺ · Maaşa 14 gün · Nasıl? ▾              (Satır içi Nakit Şelalesi)
     ───────────────────────────────────────────────
     Kalan 24.850 ₺ · Limit 42.100 ₺ · Borç 7.900 ₺ ›        (Tek tık → Cüzdan)

     6 Harcamasız ◆   ·   11 Limit Altı ✓                    (Görünür mikro seri hapları)
     • Temponun 640 ₺ önündesin  (veya 2 ödeme · Onayla ›)   (1 satır içgörü / banner)

  +----------------------------------------------------+
  |  Bugünün Gündemi                          −380 ₺   |     Birleşik günlük akış:
  |  [Yemek]  Öğle Yemeği · Ziraat Banka       −240 ₺  |     harcamalar + vadesi gelen
  |  [Market] Migros · Garanti Bonus           −140 ₺  |     gelir/abonelik + özel
  |  [Fatura] Spotify · 99 ₺          [Çekildi ✓]      |     anımsatıcı tikleri
  |  [Hatırl.] İlaç / Su takibi          [Tamam ✓]     |     (Boşsa: "Bugün Harcamadım ✓")
  +----------------------------------------------------+

  +----------------------------------------------------+
  |  Harcama Grafiği    [Günlük | Tempo]   [14G | Ay]  |     • Günlük: ≥28–32px haptic
  |  24 Ara · −610 ₺ · (İdeal: +640 ₺)          828 ₺  |       sürükle-tara bar + ▲/◆
  +----------------------------------------------------+     • Tempo: SVG kümülatif eğri

  +----------------------------------------------------+
  |  Kategoriler                  11.420 ₺   Akışta ›  |     8px yuvarlatılmış stacked bar
  |  [========|======|====|===|==]                     |     + 36×36 renkli ikon squircle
  |  [İkon] Market     %36  ↓%8               4.100 ₺  |     + geçen aya göre MoM delta
  |  ────────────────────────────────────────────────  |     + ilk 4 + "Tümünü gör (N)"
  |  [İkon] Yemek      %26  ↑%12              2.950 ₺  |
  +----------------------------------------------------+

       ( [Bugün]*    Akış    Cüzdan )    (+)                 FloatingTabBar (soft accent)
```

- **`Akış` (`flow.tsx`):** Satır içi canlı arama + `[Tümü | Harcama | Düzenli | Bakiye]` filtreleri; 1 satır **katlanır Hafta ↔ Ay Takvimi** (düzeltilmiş renk polaritesi: aşım = mercan `▲`, harcamasız = buz mavisi `◆`, limit altı = sakin yeşil `✓`) + `DayInspector`; **Yaklaşan 7 Gün** rayı; **Düzenli Akışlar** (`Abonelikler | Gelirler`, mühlet, `Durdurulanlar`, `Süresi Bitenler`).
- **`Cüzdan` (`wallet.tsx`):** Her zaman güncel canlı aya kilitli! Üstte **`Likidite | Net Değer`** kartı; altında **`Kartlar & Nakit | Birikim`** segmenti; **Bağlı Dokunsal Yatay ISO `1.586:1` Kart Destesi** (EMV çip, temassız dalga, mat doku + **`Tümünü Listele`** geçişi); tek kanonik `Sapma` + `Bugünü İşle` şeridi; `Birikim` altında SVG mikro halkalı Hedefler + `+500 ₺` hızlı aktarım + Kumbara.
- **`quick-entry.tsx` (4-Mod Smart Numpad):** `Gider | Gelir | Kart Öde | Transfer`; otomatik ölçeklenen binlik `.` biçimli tutar (`52→40→32pt`); **canlı etki fısıltısı** (`Bugün kalan: 448 → 188 ₺ · Ziraat: 21.350 → 21.090 ₺`); **her zaman görünür kategori şeridi**; otomatik öğrenilen **1-dokunuş sık şablon çipleri**; genişletilebilir `Bugün ▾` ve `+ Not / Detay`.

---

## 6. Ne Eklenmeli / Ne Çıkarılmalı / Hangi Hatalar Düzeltilmeli?

### 6.1 Majör EKLEMELER
- **Tier 1 (Beta Çekirdek — Faz 1–4):** Safe-to-Spend Paired Hero + inline `Nasıl? ▾` Nakit Şelalesi · Copilot `Günlük | Tempo` SVG + Haptic Scrub Grafik · `Bugünün Gündemi` & `Yaklaşan 7 Gün` · Canlı Etki Fısıltısı + otomatik sık harcama şablonları · `quick-entry.tsx` `Transfer` modu & FAB uzun basış kısayolları (`Harcamadım ✓` vb.) · *Obsidian & Alabaster + Aegean Cobalt* palet · `36×36` kategori squircle + MoM delta · Katlanır Hafta↔Ay + satır içi arama · `Likidite | Net Değer` · Bağımsız `reminders.tsx` & `history.tsx` · 1-satır deterministik yerel içgörü · Hedef ETA & `+500 ₺` hızlı aktarım.
- **Tier 2 (Faz 5 / Sonraki İterasyon):** "What-If" Maaş Günü / Büyük Harcama simülatörü · Odometer yuvarlanan rakam animasyonu (`useReducedMotion` uyumlu) · Geniş ekran / Web (`≥ 840dp`) 2-pane kanonik düzen.

### 6.2 Majör ÇIKARMALAR & BİRLEŞTİRMELER (0 Fonksiyon Kaybı)

| Çıkarılan / Birleştirilen | Yerine Gelen Yapı | Sıfır Kayıp Kanıtı |
|---|---|---|
| **27 JS `<AppModal>` + 1 ölü kopya** | 7 tipli `expo-router` native rota/sheet | Tüm alanlar eksiksiz korunur; iOS modal çökmesi biter |
| **3 Gider + 3 Gelir + 5 Borç Ödeme yolu** | Tek `quick-entry.tsx` (4 mod) | Düzenleme, geçmiş tarih, `Kart Dışı`, düzenli gelir, mühlet tek ekranda |
| **2 uyumsuz Bakiye Kaydı modalı** | Tek `balance-reconcile.tsx` | `CardsTab`'ın unuttuğu kredi borcu artık her zaman dahil |
| **`Birikim` 4. ana sekmesi** | `Cüzdan → Kartlar & Nakit \| Birikim` | 1 tıkta erişim + `Net Değer` hesabına canlı katkı |
| **Özet ara `Gelir \| ⚡ \| Gider` barı** | Ayrık `+` FAB (tek tık + uzun basış) | Sıfır özellik kaybı, tekrar eden kalabalık kalkar |
| **Kategori baloncukları + 2 sütunlu grid** | Tek `CategoryBreakdownCard` (`8px` bar + hairline) | Tüm kategorilerde `₺`, `%`, ikon, MoM ve drilldown (v1.2'de `%` sadece ilk 5'teydi!) |
| **Çift kart render'ı (Deste + Alt Listeler)** | Bağlı ISO Kart Destesi + `Tümünü Listele` | Derin tek kart odağı + 1 tıkta toplu liste |
| **Yatay `ScrollView` kök pager** | Gerçek `expo-router` `<Tabs>` | Grafik ve kart destesi jest çakışmaları biter |
| **AsyncStorage'a 25 derin klon yazımı** | Bellek içi 25 adımlı Undo + `history.tsx` | Disk/JSON şişmesi biter; `Geri Al` 3 sn ile sınırlı kalmaz |
| **Stok Tailwind paleti, `9.5pt` metin, kart blur** | Yeni özgün palet, min `11pt`, opak Layer 1 | Kontrast ve Android FPS artar |

### 6.3 Zorunlu Bug & Demo Regresyon Düzeltmeleri
1. Tekil `selectDailyBudgetSnapshot()` seçicisi ile `Özet` / `Takvim` çelişen `"Günlük Limit"` hatasını düzelt.
2. `QuickNumpadModal.tsx:502` Gelir modundaki `"Düşülecek"` etiket hatasını mod bazlı canlı etki metniyle düzelt.
3. `Cüzdan` sekmesini canlı aya kilitle ve `balance-reconcile.tsx` ile kredi borcu atlama hatasını kapat.
4. `reminders.tsx` ile 3 katmanlı iç içe modal riskini ortadan kaldır.
5. `CardsTab.tsx:1572, 1731` Gizlilik Modu sızıntılarını `AmountText` ile kapat.
6. Numpad'de kategoriyi `+ Not` dışına çıkar ve `CategoryBreakdownCard` ikonlarını (`36×36`) geri getir.
7. Takvim aşım rengini belirginleştir (`▲` + mercan dolgu) ve `Ara` / `Kayıtlar` erişimini geri koy.
8. Grafik çubuklarını `≥ 28–32px` haptic dokunmatiğe büyüt ve Light mode cam dış kenarlığını (`rgba(17,19,24,0.09)`) ekle.

---

## 7. Kullanıcı Karar Kapısı — 5 Net Onay Sorusu

[design.md](../beta-1/design.md) v2'yi kilitleyip yenilenmiş interaktif görsel demoyu hazırlamadan önce onayını bekleyen **5 karar**:

1. **Alt Navigasyon Mimarisi:** **`(Önerilen)` `3 Sekme (Bugün · Akış · Cüzdan) + Ayrık + FAB`** mı, yoksa eski `4 Sekme (Özet · Takvim · Kartlar · Birikim) + FAB` mı?  
   *Gerekçe:* `Birikim`'i `Cüzdan` içine almak hem `Net Değer`'i açar hem 360dp ekranlarda sekme başına ~90px ferah başparmak alanı verir.
2. **Ana Ekran Hero Önceliği:** **`(Önerilen)` `Bugün Harcayabilirsin (448 ₺)` Öncelikli Eşleşmiş Hero + Altta Sabit `Kalan Bakiye` Şeridi** mi, yoksa `Kalan Bakiye (24.850 ₺)` öncelikli klasik hero mu?  
   *Gerekçe:* Zihinsel çıkarma (`828 − 380`) yaptırmadan 0.5 saniyede hem günlük limiti hem toplam likit bakiyeyi ve `Nasıl? ▾` formülünü verir.
3. **Marka Renk Kimliği:** **`(Önerilen)` Sıcak *Obsidian Graphite / Alabaster Porcelain* + *Aegean Indigo-Cobalt* (`#7D91FF` / `#2E43D6`)** paletine geçelim mi? *(Alternatif: Monochrome Ink FAB veya Bosphorus Verdigris Teal)*  
   *Gerekçe:* Stok Tailwind mavisinden kurtulur ve yeşil/kırmızı/amber/buz mavisi finansal semantiklerle sıfır çakışmayla WCAG AA sağlar.
4. **Ek Paket (`react-native-svg`):** **`(Önerilen)` Evet, `expo-haptics` yanında `react-native-svg` eklensin (Skia olmadan)** mı?  
   *Gerekçe:* Expo Go ve Web'de sıfır sürtünmeyle Copilot **`Tempo`** eğrisini, EMV kart çipini ve hedef mikro halkalarını mümkün kılar.
5. **`Cüzdan` Kart Etkileşimi:** **`(Önerilen)` Bağlı Yatay ISO `1.586:1` Kart Destesi + `Tümünü Listele` Hızlı Geçişi** mi, yoksa klasik üst deste + alt alta tüm kartlar listesi mi?  
   *Gerekçe:* Kart çiftlemesini bitirir ve kaydırılan kartın taksitleri, borç ödemesi ve limit detaylarını anlık senkron gösterir.
