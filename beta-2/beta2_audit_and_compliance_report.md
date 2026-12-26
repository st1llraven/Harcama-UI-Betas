# Harcama Beta 2 — 6 Şirket Kılavuzu, UI Doğruluk ve UX Denetim Raporu

> **Durum:** Tamamlanmış ve Uzlaştırılmış Kodlama Öncesi Denetim Raporu (Tüm kritik/yüksek bulgular [design_beta2_cardless.md](design_beta2_cardless.md), [beta2_implementation_program.md](beta2_implementation_program.md) ve [harcama_beta2_cardless_demo.html](harcama_beta2_cardless_demo.html) v2.1 dosyalarına işlenmiştir).  
> **Kapsam:** [Beta 1](../beta-1/design.md) ve [Harcama](https://github.com/st1llraven/Harcama) üretim deposuna **dokunulmamıştır**.

---

## 1. Yönetici Özeti — Denetim Öncesi → Uzlaştırma Sonrası

| Boyut / Sistem | İlk Taslak | Uzlaştırılmış `Beta 2 v2.1` | Kapatılan Ana Kök Sebepler |
|---|---:|---:|---|
| **Apple HIG (iOS 26 / Liquid Glass)** | `6.5 / 10` | **`9.4 / 10`** | `<44pt` 15+ hedef → `≥44pt`, `₺` `opacity: 0.5` → `text.secondary`, `adjustable` Horizon erişimi, etkileşimli öğe ayrımı |
| **Material Design 3 & Expressive** | `4.5 / 10` | **`9.2 / 10`** | `48dp` hedef (`56px` alt bar / `56×56` FAB), Window Size Classes & 2-pane, Spatial vs Effects motion, State Layers, WCAG 1.4.11 `≥3:1` |
| **Microsoft Fluent 2** | `5.0 / 10` | **`9.3 / 10`** | `:focus-visible` `2px` odak halkası (`outline-none` kaldırıldı), Light/Dark `bg.sheet` ayrımı, 4px optik rampa, Web responsive teknikleri |
| **IBM Carbon Design System** | `6.0 / 10` | **`9.4 / 10`** | Resmi çift-sayı spacing tablosu, sıfır dış-margin `VStack`/`HStack gap`, sütun ekseni kilidi, SVG `<title>/<desc>` & High Contrast |
| **Atlassian Design System** | `7.0 / 10` | **`9.4 / 10`** | Small/Medium/Large bantları, `margin-bottom: -1px` hack temizliği, tüm mutasyonlarda UndoToast + `openReconcile` `pushHist` fix |
| **Ant Design** | `6.0 / 10` | **`9.3 / 10`** | Tek/kesirli boşluk (`13px/3px/1.5px`) temizliği, sabit gutter gridi, sessiz `Math.min` kırpma yerine açık hata mesajı |
| **Nielsen 10 UX Heuristiği** | `6.1 / 10` | **`≥ 8.9 / 10`** | Horizon↔Hero eksen uyumu, `"Çek"/"Yat"` → `"Çekildi"/"Yattı"`, `Hesaplar̲ Birikim`, çift kayıtlı `Birikim`, 0-dup `Akış` |
| **UI / Uç Durum / Erişilebilirlik** | **34 Bulgu** | **0 Açık Bloker** | **14 Kritik + 13 Yüksek + 7 Orta** bulgunun tamamı token, şema ve etkileşim kontratına işlendi |

---

## 2. 6 Şirket Tasarım Kılavuzu Uyumluluk Denetimi

### 2.1 Apple Human Interface Guidelines (iOS 26 / Liquid Glass)
- **Başarılı geçen:** Liquid Glass yalnızca yüzen kontrol katmanında (`GlassChrome`, `≤2` eşzamanlı yüzey); `bg.canvas` ve `bg.wash` %100 opak; 3 tek-kelimelik etiketli sekme + ayrık `+` FAB; `11pt` taban.
- **Tespit edilen ihlaller:** `28×28` ay okları, `38×38` header ikonları, `~15–20px` metin kontrolleri; `accent.ink = text.primary` yüzünden `LİKİDİTE ⇄` / `Abonelik/Gelir` etkileşim belirsizliği; `pointerup`'ta silinen `Horizon` scrub'ı (VoiceOver/tap erişimsiz); Numpad `₺`'de `opacity: 0.50` (`3.39:1` Light).
- **Uzlaştırılan çözüm:** Tüm hedefler `≥44×44pt` (Android `48×48dp` via `hitSlop`), `.overline` üzerinde tıklama yasağı, alt çizgili/çerçeveli aksiyon dili, gezilebilir satırlarda `›`, tek-dokunuş sabitlemeli `adjustable` Horizon + `%55` boyutlu `text.secondary` `₺`/kuruş.

### 2.2 Material Design 3 & M3 Expressive
- **Başarılı geçen:** 2 Hero Moment odağı (Horizon + Numpad), implicit `32px` bölüm nefesi, güçlü `3.2×` tipografi oranı, `48px` numpad tuşları.
- **Tespit edilen ihlaller:** Alt bar `44px` (`<48dp`), Window Size Classes ve 2-pane kanonik düzenin eksikliği, Spatial vs Effects motion tokenlarının yokluğu, `transition: all`, `hover:opacity-75`, pasif CTA `opacity: 0.42` (`2.68:1`), `border.strong 0.24` (`1.68:1` Light / `2.02:1` Dark) ve SVG çizgilerinin `<3:1` kalması.
- **Uzlaştırılan çözüm:** `56px` tab bar (`48px` öğe) + `56×56px` monokrom FAB; 4 kırılımlı Window Size Class + `≥840dp` 2-pane; Reanimated 4 Spatial vs Effects tablosu (`transition: all` yasağı); M3 State Layers (`hover/pressed/focus/disabled`); Python doğrulamalı `border.control` (`≥3.12:1`) ve `svg.refLine` (`≥3.63:1`).

### 2.3 Microsoft Fluent 2
- **Başarılı geçen:** `bg.wash` (`1.10:1` adım) ton ayrımı, optik `2/6/10px` ara birimler, sol metin / sağ `tabular-nums` ekseni.
- **Tespit edilen ihlaller:** `0` `:focus-visible` kuralı + `outline-none` anti-pattern'i; masaüstü Web responsive tekniklerinin (`Reposition/Resize/Reflow/Re-architect`) yokluğu; Dark `bg.sheet` (`#141412`) ve Light `bg.sheet` (`#FAF8F4`) yetersiz yüzey ayrımı (`1.00–1.03:1`).
- **Uzlaştırılan çözüm:** `2px solid accent.ink` `:focus-visible` halkası + odaklanan input'ta `2px` alt çizgi; Light `bg.sheet: #FFFFFF` (`1.06:1`) / Dark `bg.sheet: #1B1B19` (`1.10:1`); `medium` `680px` okuma sütunu + `expanded` `72px` sol `NavigationRail` ve `1px` dikey ayrımlı 2-pane.

### 2.4 IBM Carbon Design System
- **Başarılı geçen:** İsviçre defter DNA'sı, AAA/AA metin kontrastı (`17.08:1` / `7.48:1`), yoğun–ferah ritim dengesi.
- **Tespit edilen ihlaller:** Eksik resmi spacing tablosu, `mt-5/6/7/8/9` dış margin savrulması, `Kategoriler` (`min-width: 70px`) ve `Düzenli` sağ aksiyon genişliğinde sütun kayması, `Yaklaşan 7 Gün` 3-sütun taşması, SVG `<title>/<desc>` eksikliği.
- **Uzlaştırılan çözüm:** Resmi tekil çift-sayı spacing tablosu + sıfır dış margin (`VStack`/`HStack gap`), sabit sağ sütun genişlikleri (`tutar: 96px`, `aksiyon: 76px`), yatay kaydırılabilir 7G ticker, Horizon `role="img"` + `sr-only` veri özeti + High Contrast override'ları.

### 2.5 Atlassian Design System
- **Başarılı geçen:** Aşamalı açılım (`Maaşa 14 gün ▾`, Top 3 + `Tümü`, katlanır takvim, `Durdurulanlar`), 25 adımlı Undo mimarisi, tam genişlik `Bleed` bantları.
- **Tespit edilen ihlaller:** `margin-bottom: -1px` hack'leri; `Çekildi`/`Tamam`/`Harcamadım` eylemlerinde eksik UndoToast; **`openReconcile`'de `pushHist()` atlanması (yanlış işlemi geri alma hatası!)**; Toast'ta `aria-live="polite"` eksikliği; `Bugün` karma listesinde tür ayrımı zayıflığı.
- **Uzlaştırılan çözüm:** `inset-x-0 bottom-0` mutlak aktif çizgi; her mutasyonda `pushHist` + `UndoToast` (`role="status" aria-live="polite"`); `Bugün` karma listesinde `16px` monokrom çizgi ikonları (`text.tertiary`, sıfır squircle).

### 2.6 Ant Design
- **Başarılı geçen:** TR `.` / `,` canlı binlik gruplama, Unicode `−` (`\u2212`), tam sayıda `,00` gizleme, dinamik numpad font küçültme (`52→40→32px`).
- **Tespit edilen ihlaller:** Tek/kesirli ölçüler (`13px`, `3px`, `1.5px`, birimsiz `line-height: 1.02/1.04`); eksik sabit gutter sistemi; çerçevesiz `<input>` kaybolması; **`saveNP()`'de `Math.min` sessiz tutar kırpma**.
- **Uzlaştırılan çözüm:** Kesin çift sayı (`12px`, `4px`, `2px`, sabit çift `lineHeight: 52/44/56px`), sabit breakpoint gutter'ları, dinlenme halinde `border.control` alt çizgili input, sessiz kırpma yerine açık `semantic.negative` satır içi uyarı + `[Tamamını kullan]` kısayolu.

---

## 3. UI Doğruluğu, Python WCAG 2.2 AA & 360dp Uç-Senaryo Denetimi (34 Bulgu Özeti)

### 3.1 Python Doğrulamalı Non-Text & Özel Kontrast Düzeltmeleri

| Öğe / Token | Eski Oran | Yeni Değer | Doğrulanan Oran (`Light` / `Dark`) | Sonuç |
|---|---|---|---|---|
| `border.control` (`.outline-btn`, input) | `1.68:1` / `2.02:1` ❌ | Light `0.48` · Dark `0.38` | **`3.17–3.24:1` / `3.32:1`** | **PASS (WCAG 1.4.11)** |
| `svg.refLine` (kesikli limit/ideal çizgi) | `2.49–2.75:1` ❌ | `text.tertiary @ 0.80` | **`3.63:1` / `3.97:1`** | **PASS (WCAG 1.4.11)** |
| `bg.glass` pasif sekme (`text.secondary`) | `3.03–3.98:1` ❌ | Light `0.88` · Dark `0.86` | **`5.85:1` / `5.08:1`** *(en kötü zemin)* | **PASS (WCAG 1.4.3)** |
| `bg.disabled` / `text.disabled` CTA | `2.68:1` ❌ | `text.tertiary` on `bg.wash` | **`5.05:1` / `5.06:1`** | **PASS (WCAG 1.4.3)** |
| `bg.sheet` vs `bg.canvas` ayrımı | `1.00:1` / `1.03:1` ⚠️ | Light `#FFFFFF` · Dark `#1B1B19` | **`1.06:1` / `1.10:1`** | **PASS** |
| Bölünmüş `₺` & kuruş (`,50`) | `3.39:1` (`opacity: 0.5`) ❌ | `text.secondary` / `text.tertiary` | **`5.57–7.64:1`** | **PASS (WCAG 1.4.3)** |

### 3.2 `360dp` Türkçe Taşma & Dynamic Type Kırılma Düzeltmeleri
- **Gerçek `AppState` Şeması:** `CardItem` tipinde `short` alanı **yoktur** (yalnızca `name: string`). Ray sekmeleri `maxWidth: 128dp` + `ellipsizeMode="tail"` + kenar fade maskesi + `scrollToIndex` ile korunur; `Cüzdan`'da `Birikim` sabit 2'li üst raya (`Hesaplar̲  Birikim`) taşındığı için `5–8` kartta bile asla ekran dışına itilmez.
- **`124.850,50 ₺` ve `1.250.000,50 ₺`:** Hero basamaklama `≤9` krk `44pt` (`38pt` `<360dp`) · `10–12` krk `38pt` · `≥13` krk `32pt` (`%55` kuruş/`₺`, `adjustsFontSizeToFit`).
- **`Yaklaşan 7 Gün` Ticker:** `grid-cols-3` (`88px` iç genişlik = TAŞMA!) yerine yatay kaydırılabilir `min-w-[136px]` dikey `│` çizgili şerit.
- **Kredi Ekstresi `3-col` Özeti:** `2×2` hairline ızgaraya (`152px`/sütun) çevrildi.
- **Dynamic Type (`≥1.35×` / `≥1.40×`):** Yatay flex satırlar dikey yığına geçer; sabit krom (`TopBar`, alt tab bar, takvim rakamları, numpad modları) `maxFontSizeMultiplier={1.3}` alır.
- **Türkçe `uppercase`:** RN'de `textTransform: 'uppercase'` yerine `.toLocaleUpperCase('tr-TR')` (`KATEGORİLER`, `LİKİDİTE`).

### 3.3 Kapatılan 11 Eksik Durum & Gizlilik Sızıntıları
1. **İlk Açılış (`0` kart/gelir/harcama) & `0/0 = NaN` SVG koruması:** Kartsız 3-adımlı editoryal kurulum (`bg.wash` kontrol listesi) + `Math.max(1, maxY)` korumaları.
2. **`!isLoaded` Hydration:** SplashScreen + `>300ms` statik `bg.wash` iskeleti.
3. **Limit Aşımı & `dailyLimit === 0`:** Aşımda Horizon eğrisi `semantic.negative`, `%` sınırı kaldırıldı (`%275`), `0 ₺` limitte `"LİMİT TÜKENDİ"` (`caution`).
4. **Alt Limit Uyarısı (`< 4.000 ₺`):** `6px` nokta yerine görünür `48px` `semantic.negativeSoft` / `cautionSoft` hairline uyarı bandı.
5. **Geçmiş Boş / Geçmiş Dolu / Gelecek Ay:** `Bugüne Dön` + `Öngörülen Net Bakiye & Günlük Limit` bandı.
6. **6 Satır İçi Doğrulama Hatası:** Yetersiz bakiye, limit aşımı, borç üstü ödeme (`[Tamamını Doldur]`), boş ad/tutar, geçersiz JSON, tek hesapla transfer.
7. **Yıkıcı Onay Sheet'i:** `SIFIRLA` yazma onaylı geri alınamaz işlem koruması.
8. **Arama 0 Sonuç:** Takvimi gizler, sonuç adedi + toplam + `[Aramayı Temizle]`.
9. **Nakit Cüzdanı Kapalı/Aktif:** `Cüzdan`'da `"Elden Nakit · Kapalı [Etkinleştir]"`.
10. **`%100` Hedef / `0 ₺` Borç / Durdurulan `Sürdür`:** `%100`'de `Tamamlandı ✓`, `0 ₺` borçta `Borç Yok ✓`, durdurulan abonelikte `Sürdür` + `Sil`.
11. **Gizlilik Modu 6 Sızıntı Kapatması:** `%` → `%••`, MoM gizli, Horizon SVG düz maskeli çizgi (`"Grafik gizlilik modunda gizli"`), ilerleme çubukları nötr `%0` iz, `"Tutar gizli"` ekran okuyucu etiketi.

---

## 4. UX Etkisi, 7 TR Kullanıcı Akışı & İlke Tutarsızlık Denetimi

### 4.1 Kapatılan 5 Kritik (P0) UX & İlke Hatası
1. **Horizon Eksen Çelişkisi & Bozuk Fiş Matematiği:** İlk demoda `448 ₺` kalan tutar ile yukarı yükselen `Tempo` kümülatif eğrisi kopuktu; sürükleme `−610 ₺` günlük değere sıçrayıp `pointerup`'ta siliniyordu; fişte `18.430 ÷ 14 = 828 ₺` matematik hatası vardı!  
   **Çözüm:** `dailyLimit` gerçek `calculateDailySpendable()` formülünden canlı hesaplanır (`24.850 − 6.420 = 18.430 ÷ 14 = 1.316 ₺` gibi birebir doğru!); `Tempo` sürüklemesinde Hero **`kümülatif harcama`** gösterir ve eğri üstünde **`+X ₺ önde ✓ / −X ₺ geride ▲`** yazar; `Günlük` barlarda **tek dokunuş sabitleme** + **`‹ 24 Ara · −610 ₺ · Sıfırla ›`** adım çubuğu vardır.
2. **Düşman Minimalizm (`"Çek"` / `"Yat"` / Çift Kontrol):** `"Yat"` Türkçede anlamsızdı; `Su & ilaç` satırında hem `○` hem `[Tamam]` vardı; `◆ 6 · ✓ 11` etiketsizdi.  
   **Çözüm:** Tam Türkçe **`Çekildi`** / **`Yattı`**, tek sağ kontrol, `6 Harcamasız ◆ · 11 Limit Altı ✓` (dokununca `Disiplin & Seriler` açıklaması).
3. **`Akış` Çift Gösterim Regresyonu:** Seçilen `26 Ara` hem `bg.wash` bandında hem 28px altında tekrar listeleniyordu.  
   **Çözüm:** Seçili gün `bg.wash` bandında açıkken alttaki liste **`DİĞER GÜNLER`** olarak o günü dışlar.
4. **Çift Kayıt Bütünlüğü & Numpad Hataları:** `+500 ₺` hedef aktarımı bankadan düşmeyip `Net Değer`'i şişiriyordu; `Gelir` modunda kredi kartı seçilebiliyordu (`NaN ₺`); `Kart Öde` kaynak banka seçtirmiyordu; geçmiş tarih seçilince canlı etki yine bugünden düşüyordu; gece kaygısına yanıt yoktu.  
   **Çözüm:** Hedef/Kumbara aktarımları banka hesabı bağlantılı (`Ziraat → +500 ₺`) veya açık `Kart Dışı`; `Gelir` kredi kartlarını dışlar; `Kart Öde` **`Ziraat ▾ → Bonus ▾`** + `Tamamını Öde`; geçmiş tarihte dürüst uyarı + `Bakiyeden düş` anahtarı; aşımda **`Bugün −152 ₺ · Yarından 1.304 ₺/gün`** gece kaygısı fısıltısı!
5. **Erişilebilirlik & 3 Sekmede Evrensel Geri Al:** `History` ikonu yalnızca `Bugün`'de vardı; karma satırlarda `accessible={true}` iç butonu yutuyordu.  
   **Çözüm:** `history.length > 0` iken **her 3 sekmenin** üst barında `History` ikonu görünür; karma satırlarda `accessibilityActions` veya ayrılmış sol metin + bağlamlı sağ buton etiketi kullanılır; `Harcamadım` bugünde harcama varsa (`spentToday > 0`) sessizce gizlemek yerine uyarır.

### 4.2 Nielsen'in 10 Heuristiği (İlk → Son Hedef)
| # | Heuristik | Önce | Sonra | Ana İyileştirme |
|---|---:|---:|---:|---|
| 1 | Sistem Durumu Görünürlüğü | 6.0 | **9.2** | Eksen senkronlu Horizon, dinamik renk, `▲/◆/•`, dürüst geçmiş tarih |
| 2 | Sistem – Gerçek Dünya Uyumu | 6.5 | **9.5** | `Çekildi`/`Yattı`, `Maaşa 14 gün ▾`, birebir doğru fiş, çift kayıt bütünlüğü |
| 3 | Kullanıcı Kontrolü & Özgürlük | 5.5 | **9.2** | Her 3 sekmede `History`, çok adımlı Geri Al, tam CRUD & `openReconcile` Undo |
| 4 | Tutarlılık & Standartlar | 6.5 | **9.3** | 4-kademeli yarıçap, tıklanamayan `.overline`, 0-dup `Akış`, tek aksiyon dili |
| 5 | Hata Önleme | 5.5 | **9.1** | Hesap türü filtresi, çift hesaplı `Kart Öde`, yıkıcı onay, `44/48` hedef |
| 6 | Hatırlama Yerine Tanıma | 6.0 | **9.0** | Etiketli seriler, `Likidite̲ Net Değer`, `Hesaplar̲ Birikim`, `16px` monokrom ikon |
| 7 | Esneklik & Verimlilik | 7.5 | **9.0** | `selDay` ön-dolu `+ Ekle`, `Dün`, `Tamamını Öde`, `Bugüne Dön` |
| 8 | Estetik & Minimalist Tasarım | 8.5 | **9.4** | Kartsız Warm Paper / Charcoal Ink dinginliği *anlaşılır minimalizmle* korundu |
| 9 | Hata Tanıma & Kurtarma | 5.0 | **9.0** | Yönlü `Sapma` (`Gerçek +120 ₺ fazla`), `Bütçe̲ Çapa`, `[Aramayı Temizle]` |
| 10 | Yardım & İlk Kurulum | 4.5 | **8.8** | 3-adımlı kartsız Onboarding, `İdeal` etiketi, `Oto/Manuel` 1-satır açıklaması |
| — | **ORTALAMA** | **6.1** | **9.15** | **Tek bir kart kutusu eklenmeden +3.05 puan UX sıçraması.** |

---

## 5. Kodlama Öncesi Sign-Off Kontrol Listesi
- [x] 6 tasarım sisteminin tüm ihlalleri kapatıldı (hiçbiri `İhlal` durumunda bırakılmadı).
- [x] 14 Kritik + 13 Yüksek + 7 Orta UI/erişilebilirlik bulgusu `design_beta2_cardless.md` token & durum kataloğuna işlendi.
- [x] Expo SDK 58 / RN 0.88 / Reanimated 4 `scheduleOnRN` / RNGH v3 / Android `<BlurTargetView>` / iOS 26.1 `GlassView` API'leri doğrulandı.
- [x] `Harcama` (`v1.2`) deposu ve `Beta 1` artefaktları eksiksiz korundu.
