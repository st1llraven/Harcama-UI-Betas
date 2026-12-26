# Harcama — Tasarım Sistemi ve UI Beta Spesifikasyonu (`design.md`)

> **Durum:** Kesinleşmiş Tasarım & Mimari Plan (`Yol B+ — "Harcama OS"`). Mevcut [Harcama](https://github.com/st1llraven/Harcama) (`v1.2`) üretim koduna uygulanmamıştır.  
> **Hedef Sürüm:** `v2.0-beta` (ayrı izole GitHub reposu — `Harcama-UI-Beta`)  
> **Dayanaklar:** [ui_design_research_report.md](../research/ui_design_research_report.md) · [ui_benchmark_and_direction_report.md](../research/ui_benchmark_and_direction_report.md)  
> **Hedef Platformlar:** iOS 16+ (iOS 26+ Native Liquid Glass), Android 9+ (API 31+ kısmi blur), Web (Expo Web).

---

## 1. Kimlik, Tasarım Felsefesi ve 5 Çekirdek İlke

### Tasarım Dili: **Harcama Calm Precision — Harcama OS (`Yol B+`)**
*Zihinsel hesap yaptırmayan Safe-to-Spend odağı, sıcak nötr opak içerik katmanı, seçici Liquid Glass kontrol katmanı ve hassas Türk lirası tipografisi.*

1. **Veri & Karar Kahraman, Arayüz Sakin (*Safe-to-Spend & Content Over Chrome*)**  
   Harcama'nın süper gücü olan `Banka & Nakit − Kesin Sabitler (Abonelik + Taksit) ÷ Maaşa Kalan Gün` motoru doğrudan **`Bugün Harcayabilirsin`** metriğine dönüşür. Arka plan ve kartlar geri çekilir; neon glow, gereksiz çerçeve ve çiftlenen özet kutuları kullanılmaz.
2. **Kesin Katman Ayrımı (*Layered Material Discipline*)**  
   Apple HIG *Materials* kuralı gereği **Liquid Glass yalnızca yüzen kontrol ve navigasyon katmanında** kullanılır. Tüm içerik kartları, grafikler, takvim, kart destesi ve form sheet'leri yüksek okunabilirlik için **%100 opak** yüzeylerdir.
3. **Tek El, 1 Saniye Hızı (*Thumb-Zone First*)**  
   En sık yapılan kayıt akışı sağ başparmak erişimindeki ayrık **`+` FAB** üzerinden tek dokunuşla açılır; otomatik öğrenilen sık harcama şablonları, görünür kategori şeridi ve 4-modlu (`Gider | Gelir | Kart Öde | Transfer`) numpad ile 2–3 dokunuşta tamamlanır.
4. **Güven = Canlı Etki + Geri Alınabilirlik (*Trust Through Live Impact & Undo*)**  
   Kayıt öncesinde tutarın günlük limite ve hedef kart bakiyesine etkisi canlı fısıltı satırıyla gösterilir (`Bugün kalan: 448 ₺ → 188 ₺`). Günlük işlemlerde hız korunur, 25 adımlı **Geri Al** hem `UndoToast` hem `history.tsx` üzerinden erişilebilir; yıkıcı işlemlerde açık onay ile *amaçlı sürtünme* uygulanır.
5. **Herkes İçin Erişilebilir Hassasiyet (*Inclusive Precision*)**  
   WCAG 2.2 AA (`≥ 4.5:1` metin/rozet, `≥ 3:1` grafik), zorunlu `tabular-nums`, gerçek Unicode minus `−` (`\u2212`), renk-dışı ikinci işaret (`+`, `−`, ok, `▲`, `◆`, ikon, durum metni), minimum `11pt`, `7–11` haneli TR tutar güvenliği (`124.850,00 ₺`), Dynamic Type, *Reduce Motion* ve *Reduce Transparency* uyumu pazarlık dışıdır.

---

## 2. Mekânsal Katman ve Materyal Mimarisi (3-Layer Spatial Model)

```mermaid
flowchart TD
    L0["Layer 0: Canvas (bg.canvas — Sıcak tek ton + Hero üstünde hafif atmosferik ışık)"]
    L1["Layer 1: Content Layer (bg.surface1 / surface2 / surface3 — %100 Opak, SIFIR Blur)"]
    L2["Layer 2: Control & Navigation Chrome (GlassChrome — Seçici Liquid Glass)"]

    L0 --> L1
    L1 --> L2

    L1 -. "İçerir: SafeSpendHero, TodayAgenda, SpendingChart, CategoryBreakdown, Calendar, BoundCardDeck, Goals, Form Sheets" .-> L1Note["Okunabilirlik ve Android FPS Öncelikli"]
    L2 -. "İçerir (Maks. 2 Eşzamanlı Yüzey): FloatingTabBar, UndoToast / FAB Hızlı Menü" .-> L2Note["Light modda net border.glass dış çerçevesi"]
```

### Materyal ve Platform Düşüş (Fallback) Matrisi

| Katman / Durum | iOS 26+ | iOS 16–25 | Android API 31+ | Android <31 / Web / Reduce Transparency |
|---|---|---|---|---|
| **Layer 0 (Canvas)** | Opak `bg.canvas` | Opak `bg.canvas` | Opak `bg.canvas` | Opak `bg.canvas` |
| **Layer 1 (Kartlar & Sheetler)** | Opak `bg.surface1..3` / `bg.sheet` | Opak `bg.surface1..3` / `bg.sheet` | Opak `bg.surface1..3` / `bg.sheet` | Opak `bg.surface1..3` / `bg.sheet` |
| **Layer 2 (`GlassChrome`)** | `expo-glass-effect` (`GlassView`, `regular`) | `expo-blur` (`systemChromeMaterialDark/Light`) | `expo-blur` (`dimezisBlurViewSdk31Plus`, yalnızca Tab Bar & Toast) | `%92` opaklıklı `bg.chromeFallback` + net `1px` `border.glass` (Web'de opsiyonel CSS `backdrop-filter: blur(20px)`) |

> [!IMPORTANT]
> **Yasak Kuralı & Light Mode Cam Düzeltmesi:** İçerik kartları (`Surface`), `DayInspector`, `CategoryBreakdownCard`, `SpendingChart`, `BoundCardDeck` ve form sheet'leri içinde `BlurView` veya `GlassView` **kullanılmayacaktır**. Light modda beyaz kartlar üzerinde kaybolan beyaz kenarlık yerine **`border.glass: rgba(17, 19, 24, 0.09)`** dış hairline çizgisi zorunludur.

---

## 3. Renk Sistemi — *Obsidian Graphite & Alabaster Porcelain + Aegean Cobalt* (WCAG 2.2 AA)

Stok Tailwind mavisinden (`#090D16 / #111827 / #60A5FA`) çıkılarak Harcama'ya özgü sıcak nötr yüzeyler ve finansal semantiklerle sıfır çakışma yaşayan **Aegean Indigo-Cobalt** vurgu paletine geçilmiştir. Tüm oranlar Python WCAG bağıl parlaklık formülüyle `bg.canvas`, `bg.surface1`, `bg.surface2` ve soft-tint rozet dolgularına karşı **doğrulanmıştır**.

### 3.1 Yüzey, Metin, Kenarlık ve CTA Tokenları

| Semantik Token | Dark (*Obsidian Graphite*) | Light (*Alabaster Porcelain*) | Kullanım Alanı | Doğrulanmış Kontrast (Dark / Light) |
|---|---|---|---|---|
| `bg.canvas` | `#0A0B0F` | `#F5F4F0` | Ana sayfa zemini (saf siyah `#000000` yasak) | — |
| `bg.surface1` | `#12141B` | `#FFFFFF` | Birincil opak kartlar (Dark: elevation by lightness) | Dark step `1.07:1` |
| `bg.surface2` | `#1A1D27` | `#ECEAE3` | İç kontrol, input, segment tabanı, çipler | Dark step `1.09:1` |
| `bg.surface3` | `#232735` | `#E2DFD6` | Basılı (`pressed`) / aktif ikincil yüzeyler | — |
| `bg.sheet` | `#101218` | `#FFFFFF` | Native `formSheet` / `modal` gövdesi | — |
| `bg.chromeFallback` | `rgba(18, 20, 27, 0.92)` | `rgba(255, 255, 255, 0.92)` | Blur kapalı / Reduce Transparency chrome | — |
| `bg.scrim` | `rgba(3, 5, 10, 0.72)` | `rgba(17, 19, 24, 0.44)` | Modal karartma örtüsü | — |
| `text.primary` | `#F2F3F7` | `#111318` | Başlıklar, ana tutarlar | **15.16–17.74:1** / **15.44–18.58:1** |
| `text.secondary` | `#9DA3B4` | `#4D5260` | Kart adları, tarihler, alt başlıklar | **6.67–7.80:1** / **6.48–7.80:1** |
| `text.tertiary` | `#81889B` | `#606573` | Overline etiketleri, grafik eksenleri *(Dark'ta `soft16` içinde kullanılmaz: `4.22:1`)* | **4.75–5.55:1** / **4.84–5.82:1** |
| `border.subtle` | `rgba(242, 243, 247, 0.08)` | `rgba(17, 19, 24, 0.08)` | Kart kenarlığı, hairline liste ayırıcısı | Dekoratif |
| `border.strong` | `rgba(242, 243, 247, 0.22)` | `rgba(17, 19, 24, 0.22)` | Yüksek kontrast modu ve odak kenarlığı | Focus halkasıyla desteklenir |
| `border.glass` | `rgba(242, 243, 247, 0.14)` | `rgba(17, 19, 24, 0.09)` | Yüzen `GlassChrome` dış sınırı (Light erime fix) | — |
| `border.topHighlight` | `rgba(255, 255, 255, 0.10)` | `#FFFFFF` | Dark kartlarda `1px` üst speküler çizgi | — |
| `cta.bg` / `cta.text` | `#F2F3F7` / `#0A0B0F` | `#111318` / `#FFFFFF` | Ana kaydet/onayla birincil butonu | **17.74:1** / **18.58:1** |

*Light Mode Gölge Tokenı (`shadow.card`):* `shadowColor: '#111318'`, `shadowOpacity: 0.04`, `shadowRadius: 12`, `shadowOffset: { width: 0, height: 4 }`, `elevation: 2`. Dark Mode'da kart gölgesi **kullanılmaz**.

### 3.2 Semantik Finansal Renk Tokenları

| Semantik Rol | Dark FG (`canvas..s2`) | Dark Soft Fill (`16%`) | Light FG (`canvas..s2`) | Light Soft Fill (`10%`) | Zorunlu Renk-Dışı İşaret |
|---|---|---|---|---|---|
| `accent.primary` | `#7D91FF` (**5.90–6.90:1**) | `rgba(125,145,255,0.16)` (**5.09:1**) | `#2E43D6` (**6.04–7.27:1**) | `rgba(46,67,214,0.10)` (**6.19:1**) | Kalın ağırlık / aktif kapsül |
| `accent.fab` | `#3449DE` (`#FFF`: **6.66:1**) | — | `#2E43D6` (`#FFF`: **7.27:1**) | — | Ayrık dairesel `+` ikonu |
| `semantic.income` | `#36D69E` (**9.02–10.55:1**) | `rgba(54,214,158,0.16)` (**7.25:1**) | `#046C4E` (**5.35–6.44:1**) | `rgba(4,108,78,0.10)` (**5.54:1**) | `+` öneki + yukarı ok (`arrow-up`) |
| `semantic.expense` | `#FB7185` (**6.25–7.31:1**) | `rgba(251,113,133,0.16)` (**5.42:1**) | `#BE123C` (**5.22–6.29:1**) | `rgba(190,18,60,0.10)` (**5.28:1**) | Gerçek eksi `−` (`U+2212`) + `▲` / aşağı ok |
| `semantic.warning` | `#FBBF24` (**10.07–11.78:1**) | `rgba(251,191,36,0.16)` (**7.93:1**) | `#A14A07` (**4.99–6.00:1**) | `rgba(161,74,7,0.10)` (**5.20:1**) | Saat / uyarı ikonu + durum metni |
| `semantic.noSpend` | `#38BDF8` (**7.85–9.18:1**) | `rgba(56,189,248,0.16)` (**6.47:1**) | `#0369A1` (**4.93–5.93:1**) | `rgba(3,105,161,0.10)` (**5.13:1**) | Elmas `◆` / kalkan + `✓` rozeti |
| `semantic.reminder` | `#B392F0` (**6.63–7.76:1**) | `rgba(179,146,240,0.16)` (**5.61:1**) | `#6D28D9` (**5.90–7.10:1**) | `rgba(109,40,217,0.10)` (**6.04:1**) | Alarm / zil ikonu |

### 3.3 Harcama Kategorisi Renk ve İkon Sözlüğü (`36×36` Tinted Squircle, `radius: 12`)

| Kategori | Ionicons / SF Symbol | Dark Accent | Light Accent | Kullanım Notu |
|---|---|---|---|---|
| **Yemek** | `restaurant-outline` | `#FB923C` | `#C2410C` | Turuncu — yeme-içme |
| **Market** | `cart-outline` | `#36D69E` | `#046C4E` | Zümrüt — temel ihtiyaç |
| **Ulaşım** | `bus-outline` | `#38BDF8` | `#0369A1` | Gökyüzü mavisi — hareket |
| **Alışveriş** | `bag-handle-outline` | `#F472B6` | `#BE185D` | Pembe — perakende |
| **Faturalar** | `receipt-outline` | `#FBBF24` | `#A14A07` | Amber — sabit / zamanlı |
| **Eğlence** | `game-controller-outline` | `#B392F0` | `#6D28D9` | Mor — keyif / medya |
| **Sağlık** | `medkit-outline` | `#FB7185` | `#BE123C` | Mercan — acil / sağlık |
| **Diğer** | `pricetag-outline` | `#9DA3B4` | `#4D5260` | Nötr grafit |

*Tema & Yüksek Kontrast:* `themeMode: 'system' | 'light' | 'dark'` korunur (`system` varsayılan). `AccessibilityInfo` yüksek kontrast algılandığında `border.subtle` otomatik `border.strong` değerine yükselir.

---

## 4. Tipografi ve Finansal Sayı Standardı

- **Yazı Tipi:** **`Plus Jakarta Sans`** (`500 Medium`, `600 SemiBold`, `700 Bold`, `800 ExtraBold`). `300/400` ince ağırlıklar finansal rakamlarda kullanılmaz. Android'de `includeFontPadding: false` zorunludur.

| Token | Boyut (`pt`/`dp`) | Satır Yüksekliği | Ağırlık | Tracking | Kullanım |
|---|---|---|---|---|---|
| `type.heroInt` | `40` *(dar `<360dp`: `34`)* | `44` | `800 ExtraBold` | `-1.2` | `Bugün Harcayabilirsin` tam kısmı (`tabular-nums`) |
| `type.heroDec` | `22` *(dar: `19`)* | `26` | `700 Bold` | `-0.4` | Kuruş + `₺` (`%68` ikincil ton) |
| `type.numpad` | `52 → 40 → 32` | `1.1×` | `800 ExtraBold` | `-1.2` | Uzunluğa göre dinamik ölçeklenen giriş tutarı |
| `type.metricLg` | `24` | `30` | `800 ExtraBold` | `-0.6` | Net Değer / Toplam Birikim |
| `type.metricMd` | `18` | `24` | `700 Bold` | `-0.4` | KPI şerit rakamları |
| `type.title1` | `22` | `28` | `800 ExtraBold` | `-0.5` | Modal / formSheet başlığı |
| `type.section` | `17` | `22` | `700 Bold` | `-0.3` | Kart bölüm başlıkları |
| `type.bodyStrong` | `15` | `20` | `600 SemiBold` | `-0.2` | Satır başlıkları, CTA metni |
| `type.body` | `15` | `22` | `500 Medium` | `-0.1` | Form input, açıklama |
| `type.subhead` | `13` | `18` | `500 Medium` | `0` | Alt metin, kart adı, tarih, canlı etki fısıltısı |
| `type.caption` | `12` | `16` | `600 SemiBold` | `0` | Çipler, rozetler, MoM delta |
| `type.overline` | `11` | `14` | `700 Bold` | `+0.8` | Üst etiketler (`UPPERCASE`), eksenler, tab etiketleri |

### `<AmountText>` ve TR Tutar Kuralları
1. **Kesin `11pt` alt sınırı:** Uygulamanın hiçbir yerinde `11pt` altında metin kullanılmaz (takvim, grafik `▲`, ISO kart ve hedef halkaları dâhil).
2. **Zorunlu `tabular-nums` & Unicode minus `−` (`\u2212`):** ASCII `-` kaldırılır; liste tutarları sağa hizalı ve `flexShrink: 0` olur, **tutar asla kesilmez**.
3. **Canlı `.` binlik biçimleme & otomatik ölçek:** `7–11` haneli TR tutarları (`124.850 ₺`) için `type.heroInt` tracking `-1.2`'ye dengelendi; `quick-entry.tsx` yazarken binlik nokta (`.`) koyar ve `52 → 40 → 32pt` otomatik küçülür.
4. **Akıllı tam sayı kuralı (D6):** Tam sayılarda `,00` gizlenir (`448 ₺` ✅, `448,00 ₺` ❌; kuruş ≠ `0` ise `448,50 ₺` gösterilir). Oranlarda çift `₺` yazılmaz (`380 / 828 ₺`).
5. **Gizlilik Modu (`privacyMode`):** Sabit genişlikli **`•••• ₺`** maskesi (yerleşim zıplamaz; `CardsTab` dâhil tek bileşen üzerinden sızıntısız).
6. **Dynamic Type:** Varsayılan açık; dar KPI kutularında `maxFontSizeMultiplier={1.25}` ve `XL` boyutunda dikey yığılma.

---

## 5. Grid, Spacing ve Eşmerkezli Köşe (*Concentricity*)

### 5.1 Spacing Ölçeği (`8px` Temel Birim + `2/6/10` Optik)

| Token | Değer | Kullanım |
|---|---|---|
| `space.0` / `025` / `050` / `075` | `0 / 2 / 4 / 6` | Optik hizalama, başlık–alt başlık, ikon–etiket |
| `space.100` / `125` / `150` | `8 / 10 / 12` | Temel birim, çip arası, `FAB` boşluğu, ilişkili öğeler |
| `space.200` / `250` / `300` | `16 / 20 / 24` | Ekran kenarı, kart padding, bölüm aralığı, tablet kenar |
| `space.400` / `500` / `600` / `800` | `32 / 40 / 48 / 64` | Boş durum nefesi, ikon boyutu, Android hedef, alt güvenli pay |

### 5.2 Yerleşim Disiplini
- **Dış margin yok:** Aralıklar üst `VStack` / `HStack` container `gap` prop'uyla yönetilir; ondalıklı padding (`13.5`, `15.5`, `2.5`) yasaktır.
- **Kutu İçinde Kutu Yok (*Zero Nested Box Clutter*):** Kartların içine çerçeveli alt kutular gömülmez; ayrım `border.subtle` hairline çizgiler, tipografi ve `16–20px` bölüm boşluklarıyla sağlanır.
- **Çerçevesiz Üst Hiyerarşi:** `TopHeader` ikonları ve `HeroSafeSpend` üst alanı doğrudan `bg.canvas` üzerinde nefes alır.
- **Eşmerkezli Köşe Formülü:** `R_inner = max(8, R_outer - padding)` (`sheet: 32`, `card: 24`, `md: 16`, `control: 14`, `squircle: 12`, `sm: 10`, `pill: 999`).

### 5.3 Responsive Breakpointler ve Dokunma Hedefleri

| Sınıf | Genişlik | Kenar Payı | Gutter | Yerleşim |
|---|---|---|---|---|
| `compact-narrow` | `< 360dp` | `12px` | `10px` | Tek sütun, `heroInt: 34pt` *(3 sekme ≈ `84–88px`/sekme)* |
| `compact` | `360–599dp` | `16px` | `12px` | Tek sütun *(3 sekme ≈ `90–96px`/sekme)* |
| `medium` | `600–839dp` | `24px` | `16px` | Ortalanmış `maxWidth: 680px` |
| `expanded` | `≥ 840dp` | `24px` | `20px` | Faz 5: `maxWidth: 960px`, 2-pane kanonik düzen |

*Her tıklanabilir eleman:* iOS/Web **`≥ 44×44pt`**, Android **`≥ 48×48dp`** (`hitSlop` ile garanti).

### 5.4 Metin Yoğunluğu ve Görsel Sakinlik Bütçesi (*Hard Density Guardrails*)

| Kural | Kapsam | Kesin Sınır | Yasak / Zorunlu Örnek |
|---|---|---|---|
| **D1 · Sıfır Öğretici & Teknik Metin** | Tüm ekranlar ve sheet'ler | **0 öğretici cümle, 0 teknik terim** | `"Karta dokun → ..."`, `"Kayıt öncesi anlık önizleme"`, `"● Canlı Ay"`, `"balance-reconcile.tsx"`, `"Ayrı rota"` **yasaktır**. |
| **D2 · Liste Satırı Bütçesi** | Tüm liste satırları | **Maks. 2 satır; alt satırda maks. 2 metadata öğesi (≤1 `·`)** | `Ziraat` ✅ · `Bonus · 99 ₺` ✅ · `Abonelik · Garanti Bonus · 99 ₺` ❌. Satırlarda daima `card.short` kullanılır. |
| **D3 · Satır İçi Aksiyon Sınırı** | Liste satırları | **Sağda maks. 1 öğe (tutar VEYA tek durum kontrolü)** | Satırlarda görünür `🗑️` silme ikonu **yasaktır**; düzenleme, silme ve saat detayı satır dokunuşuyla açılan detay sheet'indedir. |
| **D4 · Kart Başlığı & Toggle Sınırı** | Her `Surface` kart & üst bar | **Maks. 1 başlık satırı, 1 sağ kontrol; üst üste 2 toggle çubuğu YASAK** | `[Günlük\|Tempo]` + `[14G\|Ay]` çift satır ❌; `3 hareket`, `8 kayıt`, `2 aktif`, `Akışta ›` gereksiz sayaç/link ❌. |
| **D5 · Sıfır Çift Gösterim** | Aynı ekran görünümü | **Aynı veri aynı ekranda 2 kez gösterilmez** | ISO karttaki ad/bakiye altında tekrarlanmaz; `Akış`'ta `DayInspector` + `İşlem Geçmişi` çakışmaz; 3-metrik cüzdan özeti `Bugün`'e kopyalanmaz. |
| **D6 · Akıllı Tutar Sadeleştirmesi** | Tüm `<AmountText>` | **Tam sayılarda `,00` gizlenir; oranlarda çift `₺` yazılmaz** | `448 ₺` ✅ (`448,00 ₺` ❌), `448,50 ₺` ✅, `380 / 828 ₺` ✅. |
| **D7 · İlk Ekran & Rozet Bütçesi** | Varsayılan (kapalı) ekran | **İlk ekranda ≤ 35 kelime/token; maks. 2 renkli rozet; Hero→İlk Kart arası 0 ara kutu** | Hero ile `Bugün` arasına seri hapı veya içgörü kutusu **konmaz**. Bildirim noktası yalnızca uyarı aktifken görünür. |
| **D8 · Sheet Bant Sınırı** | `QuickNumpadSheet` & formlar | **Maks. 5 dikey bant (kaydırmasız tek ekran)** | Boşken Şablonlar ↔ yazarken Canlı Etki tek dinamik yuvayı paylaşır; `[Kaynak ▾]` `[Tarih ▾]` `[Not]` tek satırda toplanır. |
| **D9 · Nefes Payı & Font Tabanı** | Tüm düzenler | **Bölümler arası min `20px` (`space.250`); kesin `11pt` font tabanı** | `8/9/10/10.5pt` metin (takvim, grafik `▲`, ISO kart, hedef halkası) **yasaktır**. |
| **D10 · Aşamalı Açılım** | İkincil metrik & ayarlar | **Varsayılan görünümde kapalı, 1 dokunuşta tam erişim** | Şelale (`14 gün ▾`), kategori MoM (`↓%8`), işlem saati/silme, `Taksitler (2) ▾`, durdurulanlar, arama çubuğu ve limit modu varsayılanda kapalıdır. |

---

## 6. Hareket Fiziği ve Dokunsal Geri Bildirim (`Reanimated 4` + `expo-haptics`)

Tüm animasyonlar UI thread üzerinde **`react-native-reanimated 4.7.1`** ve **`react-native-gesture-handler 3.3.0`** worklet'leriyle çalışır (`Animated`, `PanResponder` ve `LayoutAnimation` tamamen kaldırılır).

| Token | Tip | Parametre | Kullanım |
|---|---|---|---|
| `motion.spring.snappy` | Spatial | `{ damping: 22, stiffness: 380, mass: 0.7 }` | Numpad tuşu, çip, `CheckToggle`, FAB basışı |
| `motion.spring.standard` | Spatial | `{ damping: 24, stiffness: 280, mass: 0.85 }` | Aktif sekme kapsülü, sheet, katlanır takvim, `Nasıl? ▾` |
| `motion.spring.gentle` | Spatial | `{ damping: 26, stiffness: 180, mass: 1.0 }` | Runway barı, grafik bar geçişi, kart snap |
| `motion.timing.fast` | Effects | `140ms`, `Easing.out(Easing.cubic)` | Opaklık, scrim kapanışı |
| `motion.timing.standard` | Effects | `200ms`, `Easing.out(Easing.cubic)` | Scrim açılışı, tema geçişi |

| Etkileşim | Görsel Hareket | Haptic (`src/ui/haptics.ts` — Web'de no-op) |
|---|---|---|
| Numpad tuşu | `scale: 0.94` (`spring.snappy`) + `surface3` | `ImpactFeedbackStyle.Light` |
| Sekme değişimi / `Günlük\|Tempo` | Kapsül kayması (`spring.standard`) | `SelectionAsync` |
| **`SpendingChart` Pan Scrub** | Sürüklenen sütun vurgusu + üst başlık güncelleme | Her gün geçişinde `SelectionAsync` |
| **`BoundCardDeck` Snap** | Kart odak geçişi + alttaki detay cross-fade | Snap anında `SelectionAsync` |
| **`+` FAB Uzun Basış Menüsü** | `GlassChrome` hızlı kısayol popover açılımı | `ImpactFeedbackStyle.Medium` |
| Kayıt / `Harcamadım ✓` / `Borç Öde` | `UndoToast` yukarı kayma + Faz 5 odometer rakam geçişi | `NotificationFeedbackType.Success` |
| Silme / Sıfırlama onayı | Standart onay (amaçlı sürtünme) | `NotificationFeedbackType.Warning` |

*Erişilebilirlik:* `useReducedMotion()` açıkken tüm yay/kayma ve Faz 5 `RollingAmountText` animasyonları anlık geçiş veya `120ms` cross-fade'e indirgenir.

---

## 7. Expo Router Mimarisi ve Çekirdek Bileşenler (`src/ui/`)

### 7.1 Rota Ağacı — `27` JS `<AppModal>` Yerine `7` Native `expo-router` Rotası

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

### 7.2 Yeniden Kullanılabilir Primitif ve Ekran Bileşenleri (`src/ui/`)

1. **`Surface`**: Opak Layer 1 içerik kabı (`level: 1|2|3`, `radius`, `padding`, sıfır blur).
2. **`GlassChrome`**: Yalnızca Layer 2 kontrol kabı (`bar|pill|toast|menu`), `border.glass` dış çerçevesi ve platform fallback matrisi.
3. **`AmountText`**: Tek merkezli para/oran bileşeni (`tabular-nums`, Unicode `−`, `privacyMode`, `variant: default|split|compact`, `flexShrink: 0`). *(Faz 5: opsiyonel `RollingAmountText` odometer).*
4. **`VStack` / `HStack`**: Carbon disiplini dış marjinsiz `gap` yerleşim primitifleri.
5. **`TopHeader` (`52px`, çerçevesiz):**
   - `Bugün`: Sol `26 Ara, Cmt` | Sağ koşullu `Geçmiş` *(yalnızca `history.length > 0` iken)* + `Gizlilik (eye)` + `Ayarlar (sliders; uyarı noktası yalnızca alt limit aktifken)`.
   - `Akış`: Sol satır içi `‹ Aralık 2026 ›` *(farklı aydaysa `Bugün` hapı)* | Sağ `Ara (search)` + `Gizlilik` + `Ayarlar`.
   - `Cüzdan`: Sol `Cüzdan` *(daima güncel canlı aya kilitli)* | Sağ `Gizlilik` + `Ayarlar`.
6. **`FloatingTabBar` (`GlassChrome` — 3 Sekme + Ayrık `+` FAB):**
   - Solda **3 etiketli sekme kapsülü**: **`Bugün`** · **`Akış`** · **`Cüzdan`** (`11pt` etiket, sakin `accent.soft` + `accent.primary` aktif vurgu, `88–96px` genişlik).
   - Sağda `10px` boşlukla **Ayrık `+` FAB (`52×52`, `accent.fab`)**: Tek dokunuş → `quick-entry.tsx`; **Uzun basış** → hızlı menü (`Bugün Harcamadım ✓`, `Gelir Ekle`, `Kart Öde`, `Transfer`).
7. **`HeroSafeSpend` (Çerçevesiz Hero + Tek Tık `14 gün ▾` Nakit Şelalesi):**
   - **`BUGÜN KALAN`** *(aşım varsa `▲ LİMİT AŞILDI`)* → canlı kalan **`448 ₺`** (tam sayılarda `,00` yok).
   - `4px` runway çubuğu + tek satır **`380 / 828 ₺`** (sol) | **`14 gün ▾`** (sağ — satır içi 3-satır **Nakit Şelalesi**'ni açar: `Banka & Nakit 24.850 ₺`, `Sabitler −6.420 ₺`, `÷ 14 gün → 828 ₺`).
   - Altında tek yalın bağlantı: **`Bakiye 24.850 ₺ ›`** (`Cüzdan`'a geçer; 3-metrik özet kopyalanmaz). Hero ile ilk kart arasında **0 ara kutu**.
8. **`TodayCard` (`Bugün` — Tek Sakin Liste):**
   - Header: **`Bugün`** | **`−380 ₺`**. Satırlarda `card.short` kullanılır, **görünür `🗑️` silme ikonu ve saat yok** (satıra dokununca `ExpenseDetailSheet`: saat, kart, kategori, `[Düzenle]`, `[Sil]`).
   - Vadesi gelen abonelik (`Spotify Duo` / `Bonus · 99 ₺`) ve takip edilen anımsatıcı (`Su & ilaç takibi` / `21:00`) sağda sade `○` / `✓` dairesiyle işaretlenir.
9. **`SpendingChart` v2 (Tek Satır Başlık, `Günlük | Tempo`):**
   - **Tek başlık satırı:** Sol = **`24 Ara · −610 ₺`** *(Tempo'da `+640 ₺ önde`)* + tıklanabilir **`14G ▾`** (`14G ↔ Ay`); Sağ = **`[Günlük | Tempo]`**.
   - `Günlük`: `≥ 28px` dokunmatik sütunlar, `Gesture.Pan()` sürükle-tara + `SelectionAsync`, kesikli limit ucunda doğrudan **`828`** etiketi, seyrek x-ekseni (her 3–4 günde bir + seçili gün). `Tempo`: SVG kümülatif eğri + sade `5.575 / 11.592 ₺` alt bilgi.
10. **`CategoryBreakdownCard` (Tek Satır, Top 3 + `Tümü`):**
    - Başlık: **`Kategoriler`** | **`11.420 ₺`** + `6px` yuvarlatılmış segmentli çubuk.
    - Varsayılan **ilk 3** tek satırlık sade satır (`[36×36 ikon]` `Market` `%36` | **`4.100 ₺`**) + `Tümü (6)`. **MoM delta (`↓%8`)** varsayılanda gizlidir, kategoriye dokununca detay sheet'te görünür.
11. **`CollapsibleCalendar` & `Akış` (`Hareketler | Düzenli | Bakiye`):**
    - Arama çubuğu varsayılanda gizlidir (`TopHeader` **`Search`** ikonuyla açılır).
    - **3 birbirini dışlayan görünüm (`Hareketler | Düzenli | Bakiye`) — 0 çift liste:**
      - `Hareketler`: Tek satır gün başlığı (`Pt Sa Ça Pe Cu Ct Pz`) + yalnızca `13pt` gün numarası & `6px` işaret içeren katlanır takvim (aşım mercan `▲`, harcamasız buz mavisi `◆`, limit altı yeşil `✓`; açılınca `6 ◆ · 11 ✓` seri fısıltısı) + altında **tarih gruplu tek işlem listesi**. Güne dokununca ayrı `DayInspector` açılmaz; listeyi `24 Ara ×` hapıyla filtreler.
      - `Düzenli`: Yatay `Yaklaşan` şeridi + `Abonelik | Gelir` (sağa hizalı kalın tutar + `○`/`✓` + kapalı `Durdurulanlar (1) ▾`).
      - `Bakiye`: Temiz `Bakiye Kayıtları` listesi + `+ Güncelle`.
12. **`WalletHeader`, `BoundCardDeck` & `BalanceReconcileSheet`:**
    - Çerçevesiz Hero: dokun-değiştir **`Nakit ▾` (`24.850 ₺`) ↔ `Net Değer ▾` (`81.650 ₺`)** + tek alt satır (`Borç 7.900 ₺ · Limit 42.100 ₺`).
    - Tek alt segment: **`[Kartlar | Birikim]`**. ISO `1.586:1` bağlı deste (`≥ 11pt`, EMV çip, temassız dalga) + sağ üstte tek kelimelik `Liste` / `Deste`.
    - **Çiftsiz detay:** ISO karttaki ad/bakiye aşağıda tekrarlanmaz (Kredi: `Borç 7.900 ₺ / 50.000 ₺ | Borç Öde`, bar, `Kesim 5 · Son 15`, **kapalı** `Taksitler (2) · 1.900 ₺/ay ▾`; Banka: `Son İşlemler | Transfer`; Nakit: `[Çek] [Yatır]`). Tek satır **`Bakiye Sapması +120 ₺ | Düzelt ›`** → `balance-reconcile.tsx`.
13. **`GoalsSection` (`Birikim`):**
    - **`Kumbara`** (`18.500 ₺` + `[+500]` `[−500]`) + **`Hedefler`** (2 satır: `44px` SVG halka `≥ 11pt`, `Yeni Bilgisayar` / `30.000 / 44.000 ₺ · Eki 2027` | `[+500]`).
14. **`QuickNumpadSheet` (`quick-entry.tsx` — 5 Bant, Kaydırmasız):**
    - **Bant 1:** Alt çizgili `Gider | Gelir | Kart Öde | Transfer`.
    - **Bant 2:** Dinamik ölçeklenen tutar (`50 → 40 → 32pt`) + **tek dinamik alt yuva** (tutar `0` iken 3 hızlı şablon `Kahve 140 · Öğle 260 · Market 450`; yazarken kısa canlı etki `Bugün 188 ₺ · Ziraat 21.090 ₺`).
    - **Bant 3:** Tek dengeli satır: **`[Ziraat ▾]` `[Bugün ▾]` `[Not]`** (Gelir'de `[Detay]`).
    - **Bant 4:** Çerçevesiz kategori şeridi (Gider'de her zaman görünür; yalnızca aktif seçili kategori boyanır).
    - **Bant 5:** Düz 3×4 numpad (`48px` tuşlar) + tek kelimelik CTA (`Kaydet` / `Ekle` / `Öde` / `Transfer`).
15. **`AppSheet`, `UndoToast`, `ExpenseDetailSheet` & `history.tsx`:**
    - `UndoToast`: `FloatingTabBar`'ın `12px` üstünde `GlassChrome` kapsül (`4 sn`, `Geri Al`). Tüm ikincil sheet'ler teknik/öğretici metinsiz sade hairline listeler kullanır.

---

## 8. Ekran Yerleşimleri ve Sıfır Fonksiyon Kaybı Kanıtı

### 8.1 Ana Ekran (`Bugün` — `src/app/(tabs)/index.tsx`, ~34 token · 4 ferah bant)

```text
  26 Ara, Cmt                                Eye  Sliders    TopHeader (çerçevesiz)

                     BUGÜN KALAN                             Çerçevesiz Hero
                        448 ₺                                (40pt, tam sayıda ,00 yok)
              [==========>---------------]                   (4px runway bar)
            380 / 828 ₺             14 gün ▾                 (Şelale 1 dokunuşla açılır)
                    Bakiye 24.850 ₺ ›                        (Tek bağlantı → Cüzdan)

  +----------------------------------------------------+
  |  Bugün                                    −380 ₺   |     Band 2: Birleşik liste
  |  [İkon] Öğle Yemeği · Ziraat              −240 ₺   |     (Dokun → Saat/Düzenle/Sil)
  |  [İkon] Migros · Bonus                    −140 ₺   |
  |  [İkon] Spotify Duo · Bonus · 99 ₺          [○]    |
  |  [İkon] Su & ilaç takibi · 21:00            [○]    |
  +----------------------------------------------------+

  +----------------------------------------------------+
  |  24 Ara · −610 ₺  [14G ▾]      [Günlük | Tempo]    |     Band 3: Tek satır başlık
  |  _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _  828      |     (Seyrek x-eksen, scrub)
  +----------------------------------------------------+

  +----------------------------------------------------+
  |  Kategoriler                             11.420 ₺  |     Band 4: Top 3 + Tümü (6)
  |  [========|======|====|===|==]                     |     (MoM delta detayda)
  |  [İkon] Market     %36                    4.100 ₺  |
  |  [İkon] Yemek      %26                    2.950 ₺  |
  |  [İkon] Faturalar  %21                    2.400 ₺  |
  |                     Tümü (6)                       |
  +----------------------------------------------------+

       ( [Bugün]*    Akış    Cüzdan )    (+)                 FloatingTabBar (soft accent)
```

### 8.2 Diğer Sekmeler ve Kanonik Formlar
- **`Akış` (`flow.tsx`):** Ay seçici + `Search` ikonu → `[Hareketler | Düzenli | Bakiye]` → Katlanır takvim + tarih gruplu tek liste (`24 Ara ×` filtresi) / `Yaklaşan` + `Abonelik | Gelir` (kapalı `Durdurulanlar`) / `Bakiye Kayıtları`.
- **`Cüzdan` (`wallet.tsx`):** Çerçevesiz `Nakit ▾ ↔ Net Değer ▾` Hero → `[Kartlar | Birikim]` → `BoundCardDeck` (+ `Liste`) → Çiftsiz kart detayı (kapalı `Taksitler`) → `Bakiye Sapması | Düzelt ›` / `Birikim`: `Kumbara` + 2 satırlı SVG halkalı `Hedefler`.
- **`settings.tsx`:** Görünüm · `Maaş Günü` · `Alt Limit` · `Anımsatıcılar` (`reminders.tsx`) · `Yedekleme` · `Geçmiş` (`history.tsx`) · `Tüm Verileri Sıfırla` (sıfır geliştirici metni, yalın `›` göstergeleri).

### 8.3 Sıfır Fonksiyon Kaybı Eşleme Tablosu (v1.2 → `Yol B+`)

| v1.2 Fonksiyon Alanı | `Yol B+` Konumu | Durum |
|---|---|---|
| Günlük Limit, Maaş Günü (`targetDay`), gelecek ay öngörüsü | `Bugün` (`HeroSafeSpend` + `Nasıl? ▾` + tek `selectDailyBudgetSnapshot()`) | **%100 Korundu + İyileştirildi** |
| Harcama / Gelir / Kart Öde / Transfer CRUD, 8 kategori, geriye dönük koruma, `Kart Dışı` | `quick-entry.tsx` (4 mod + şablon + görünür kategori + `Bugün ▾` + `+ Not/Detay`) | **%100 Korundu + Birleştirildi** |
| Takvim (`Pzt–Paz`), arama & filtre, bakiye kayıtları, çift yönlü senkron | `Akış` (`CollapsibleCalendar` + satır içi arama + `Bakiye`) & `history.tsx` | **%100 Korundu + İyileştirildi** |
| Düzenli gelir/abonelik, ay devri, Mühlet, Durdurulanlar, `Yattı/Çekildi`, 7G yaklaşan | `Akış` (`Yaklaşan 7 Gün` + `Düzenli`) & `Bugün` (`Bugünün Gündemi`) | **%100 Korundu** |
| Banka, Kredi (oto/manuel limit, kesim/son ödeme), Taksit (özel vade), Nakit | `Cüzdan` (`BoundCardDeck` + `Tümünü Listele` + `card-form.tsx`) | **%100 Korundu + Çift Render Giderildi** |
| `Sapma` (`budget`/`anchor`), `baselineAnchor`, `Bugünü İşle` | `Cüzdan` üst şerit → tek kanonik `balance-reconcile.tsx` (kredi borcu dahil!) | **%100 Korundu + Bug Düzeltildi** |
| Harcamasız / Limit Altı serisi, `autoCountPastNoSpendDays`, grafik, kategori drilldown | `Bugün` (seri hapları, `Günlük\|Tempo`, `CategoryBreakdownCard` `%`+`₺`+MoM) | **%100 Korundu + Geliştirildi** |
| Kumbara (`savingsLogs`, 50 kayıt) & Hedefler (`targetMonths`) | `Cüzdan → Birikim` + `goal-form.tsx` + `Net Değer` Hero | **%100 Korundu + ETA & `+500 ₺`** |
| Abonelik & özel anımsatıcılar (çoklu saat, erteleme, `trackOnCalendar`) | `reminders.tsx` (iç içe modal yok!) + `Bugün` / `Akış` günlük tik | **%100 Korundu + Bug Düzeltildi** |
| Gizlilik, 25-adım Geri Al, Alt Limit, Tema, JSON Yedek/Import/Sıfırla, İlk Kurulum, `schoolMealDays` uyumu | `TopHeader`, `UndoToast`, `history.tsx`, `settings.tsx`, `budgetStorage.ts` | **%100 Korundu + Bellek İçi Undo** |

---

## 9. Erişilebilirlik, Performans Bütçesi ve Düzeltilecek 8 Zorunlu Hata

### Erişilebilirlik (WCAG 2.2 AA) & Performans Kontrol Listesi
- [ ] Normal metin ve soft-tint rozetlerde kontrast `≥ 4.5:1` (`text.tertiary` koyu modda soft rozet içinde kullanılmaz).
- [ ] Tüm durumlarda renk-dışı ikinci işaret (`+`, `−`, ok, `▲`, `◆`, `✓`, etiket).
- [ ] Minimum font `11pt`; her dokunmatik hedef `≥ 44×44pt` (iOS/Web) / `≥ 48×48dp` (Android).
- [ ] Tüm özel buton, sekme, grafik, kart destesi ve toggle'larda `accessibilityRole`, `accessibilityState`, `accessibilityLabel`.
- [ ] `useReducedMotion()`, `isReduceTransparencyEnabled` ve Dynamic Type (`Default` & `XL`) doğrulanmış.
- [ ] Eşzamanlı Blur / `GlassView` sayısı **`≤ 2`**; tüm animasyonlar `Reanimated 4` worklet üzerinde; 25 adımlı Undo bellek içinde tutulur (AsyncStorage JSON şişmesini önler).

### Beta İçinde Kapatılacak 8 Somut v1.2 Hatası
1. Çelişen `"Günlük Limit"` hesabı (`OverviewTab` vs `ExpensesTab`) → tek `selectDailyBudgetSnapshot()` seçicisi.
2. `QuickNumpadModal.tsx:502` Gelir modunda `"Düşülecek"` etiketi → mod bazlı canlı etki fısıltısı (`Eklenecek`).
3. `CardsTab` geçmiş ayda `Sapma` kilitlenmesi & eksik kredi borcu → canlı aya kilitli `Cüzdan` + `balance-reconcile.tsx`.
4. `Ayarlar → Anımsatıcılar → Özel Anımsatıcı` 3 katman iç içe modal → bağımsız `reminders.tsx`.
5. `CardsTab.tsx:1572, 1731` Gizlilik Modu sızıntıları → zorunlu `AmountText`.
6. `src/app/index.tsx:2824` ölü loading `AppModal` kopyası & kullanılmayan `src/constants/theme.ts` temizliği.
7. Kök yatay `ScrollView` pager jest çakışması → gerçek `expo-router` `<Tabs>`.
8. `formatTRY` ASCII `-` tire kullanımı → Unicode `−` (`\u2212`).

---

## 10. UI Beta Uygulama Yol Haritası (`Harcama-UI-Beta` Ayrı Reposu)

> [!NOTE]
> Mevcut [Harcama](https://github.com/st1llraven/Harcama) (`v1.2`) üretim reposuna **hiçbir şekilde dokunulmaz**. Tüm beta geliştirme ayrı bir GitHub reposunda (`Harcama-UI-Beta`) yan yana kurulabilir uygulama adı ve bundle/package kimliğiyle yürütülür.

| Faz | Kapsam | Ana Çıktılar | Kabul Kriteri |
|---|---|---|---|
| **Faz 0 — İzole Repo, Paket & Temizlik** | `Harcama-UI-Beta` reposu, v1.2 kopyası, ayrı bundle ID, ölü kod temizliği | `npx expo install expo-haptics react-native-svg`, `<GestureHandlerRootView>`, `theme.ts` ve ölü modal temizliği | `Harcama` üretim reposu temiz; yeni repoda `tsc --noEmit` & `expo lint` temiz |
| **Faz 1 — Design Tokens & Veri Seçicileri** | Yeni marka token katmanı ve merkezi seçiciler | `src/theme/tokens.ts` (*Obsidian & Alabaster + Aegean Cobalt*), `formatTRY` (`−`), `selectDailyBudgetSnapshot()`, Net Değer, tempo ve şablon türeticileri | Tüm renk çiftleri WCAG AA geçer; çelişen günlük limit biter |
| **Faz 2 — `src/ui/` Primitifleri & Router Kabuğu** | Modüler primitifler ve 3-sekme Expo Router | `Surface`, `GlassChrome` (`border.glass`), `AmountText`, `VStack`/`HStack`, `TopHeader`, `FloatingTabBar` (`Bugün·Akış·Cüzdan` + ayrık `+` FAB uzun basış), `AppSheet`, `UndoToast`, `haptics.ts` | Maks `≤ 2` blur/glass; jest çakışması `0`; Web haptic no-op |
| **Faz 3 — Hero Moments & `Bugün` Sekmesi** | En yüksek etki yaratan günlük deneyim | `quick-entry.tsx` (4-mod, şablonlar, görünür kategori, canlı etki), `HeroSafeSpend` (`Nasıl? ▾`), `TodayAgendaCard`, `SpendingChart` (`Günlük\|Tempo` SVG + Pan Scrub), `CategoryBreakdownCard` (`36×36` squircle + MoM) | 0 fonksiyon kaybı, `11pt` taban, 2–3 dokunuş kayıt |
| **Faz 4 — `Akış`, `Cüzdan` & Native Modal Rotaları** | Kalan ekran ve tüm sheet'lerin taşınması | `flow.tsx` (katlanır takvim, düzeltilmiş polarite, arama, 7G, düzenli), `wallet.tsx` (`Likidite\|Net Değer`, `BoundCardDeck`, `Tümünü Listele`, `Birikim` SVG halkaları), `balance-reconcile.tsx`, `card-form.tsx`, `goal-form.tsx`, `reminders.tsx`, `settings.tsx`, `history.tsx` | 27 JS modal → 7 native route; tüm v1.2 verileri eksiksiz |
| **Faz 5 — Geniş Ekran, Cila & Beta QA** | Web/tablet & duyusal cila | `≥ 840dp` 2-pane kanonik düzen, `RollingAmountText` odometer (`useReducedMotion`), "What-If" maaş simülatörü, Dark/Light + Dynamic Type + Reduce Transparency testi | `tsc --noEmit`, `expo lint`, gerçek iOS/Android yan yana onay |

---

### Kesinleşmiş Karar Kaydı

- [x] **1. Alt Navigasyon:** **`3 Sekme (Bugün · Akış · Cüzdan) + Ayrık + FAB`** (`52×52`, uzun basış kısayol menüsüyle).
- [x] **2. Ana Hero Önceliği:** **`Bugün Harcayabilirsin` Öncelikli Eşleşmiş Hero** (`Nasıl? ▾` Nakit Şelalesi + sabit `Kalan Bakiye · Limit · Borç ›` şeridi).
- [x] **3. Marka Renk Kimliği:** **Sıcak *Obsidian Graphite / Alabaster Porcelain* + *Aegean Indigo-Cobalt*** (`#7D91FF` / `#2E43D6`) + Light mod `border.glass` düzeltmesi.
- [x] **4. Paket Bağımlılıkları:** **`expo-haptics` + `react-native-svg`** *(Skia yok — %100 Expo Go & Web uyumlu)*.
- [x] **5. `Cüzdan` Kart Sunumu:** **Bağlı Yatay ISO `1.586:1` Kart Destesi** (EMV çip, temassız dalga, sheen) + **`Tümünü Listele`** geçişi.
- [x] **6. Zero-Feature-Loss Birleştirmeleri:** Ara `Gelir | ⚡ | Gider` şeridi kaldırıldı; `quick-entry.tsx` 4-mod + genişletilebilir `Bugün ▾` / `+ Not / Detay`; `CategoryBreakdownCard` `8px` bar + `36×36` squircle + tüm kategorilerde `%`/`₺`/MoM.
- [x] **7. Beta İzolasyon Yöntemi:** Ayrı izole GitHub reposu (`Harcama-UI-Beta`).
- [x] **8. Haptic Sarmalayıcı:** `src/ui/haptics.ts` (Web'de sessiz no-op).
- [x] **9. Mimari Refactor:** 27 JS `<AppModal>` → 7 tipli `expo-router` native rota/sheet + bellek içi 25 adımlı Undo (`history.tsx`).
