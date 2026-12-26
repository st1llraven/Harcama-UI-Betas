# Harcama Beta 2 — Master Tasarım Sistemi (`Ambient Horizon & Continuous Swiss Ledger`)

> **Durum:** Denetlenmiş ve Kesinleştirilmiş **`design.md` Öncülü** (Kartsız Mimari — `Beta 2 v2.1`).  
> **Bağlı Belgeler:** [beta2_audit_and_compliance_report.md](beta2_audit_and_compliance_report.md) · [beta2_implementation_program.md](beta2_implementation_program.md) · [harcama_beta2_cardless_demo.html](harcama_beta2_cardless_demo.html)  
> **Korunan Alternatifler:** [Beta 1 Kartlı Spec (`design.md`)](../beta-1/design.md) ve [Harcama](https://github.com/st1llraven/Harcama) (`v1.2`) üretim deposu değiştirilmeden korunur.  
> **Hedef Repo & Platformlar:** `Harcama-UI-Beta-Editorial` · iOS 16+ (iOS 26+ Native Liquid Glass), Android 9+ (API 31+ `BlurTargetView`), Expo Web.

---

## 1. Kimlik ve 9 Kesin Tasarım İlkesi

*Köken: Robinhood + Apple Stocks + Tide Guide (ADA 2026) + Things 3 + Cash App + Braun / İsviçre Tipografik Defter.*

1. **Sıfır Kart Kutusu (*Continuous Canvas*):** Layer 1 içerikte yuvarlatılmış kutu, kart gölgesi ve gökkuşağı kategori squircle'ı yoktur. Bölgeler `32px` nefes, fiziksel `hairlineWidth` çizgiler ve yalnızca yapısal odak anlarında `0px` yarıçaplı `bg.wash` bantlarıyla ayrılır.
2. **Önce Monokrom Mürekkep (*%95 Neutral Ink*):** Sıcak Kağıt / Kömür zemin üzerinde renk yalnızca anlam taşır (gelir/tempo içi, gider/aşım, uyarı, harcamasız, anımsatıcı).
3. **Eksen Senkronlu Canlı Ufuk (*Synchronized Ambient Horizon*):** Hero rakamı ve tam genişlik SVG eğri birbirine dürüstçe bağlıdır; `Tempo` sürüklenince Hero kümülatif harcamayı, `Günlük` sabitlenince günlük tutarı gösterir; aşım anında eğri renk değiştirir.
4. **İsviçre Hairline & Çift Sayı Ritmi:** Tüm boşluklar çift sayı skalasından gelir, çocuk elemanlarda dış margin yerine `VStack/HStack gap` kullanılır; tutarlar sağ eksende jilet gibi hizalıdır.
5. **Tartışmasız Flat 2.0 Tıklanabilirlik (*Zero Click Uncertainty*):** `.overline` başlıklar **asla tıklanabilir yapılmaz**; tüm gezilebilir satırlarda `›`, açılırlarda `▾`, sekme geçişlerinde `2px` alt çizgi, aksiyonlarda `border.control` (`≥3.12:1`) veya `accent.ink` dolgu bulunur.
6. **Anlaşılır Minimalizm (*≤30 Statik Krom Kelimesi*):** *"Düşman minimalizm"* yasaktır — `Çek`/`Yat` gibi belirsiz kısaltmalar yerine tam Türkçe **`Çekildi`** / **`Yattı`**, etiketli seriler ve `16px` monokrom çizgi ikonlar kullanılır.
7. **Tek El, 1 Saniye Hızı:** Alt başparmak erişiminde 3 etiketli sekme (`Bugün · Akış · Cüzdan`) + ayrık `56×56` monokrom `+` FAB (uzun basma + `accessibilityActions`).
8. **Canlı Etki, Çift Kayıt Bütünlüğü & Evrensel 25-Adım Geri Al:** Her transfer/birikim kaynağına bağlıdır (hayali `Net Değer` artışı yok), bakiye/borç aşımında sessiz kırpma yapılmaz, `History` ikonu **her 3 sekmede** koşullu olarak erişilebilirdir.
9. **%100 Sıfır Fonksiyon Kaybı:** `Harcama v1.2` içindeki 10 TR kişisel finans alanının tamamı ve `harcama_budget_app_v1` JSON uyumluluğu eksiksiz korunur.

---

## 2. 3-Katmanlı Materyal Mimarisi & 5-Platform Fallback Matrisi

```mermaid
flowchart TD
    L0["Layer 0: Continuous Canvas (bg.canvas — Opak, 0px radius, SIFIR blur)"]
    L1["Layer 1: Editorial Content (bg.wash 0px band + bg.sheet #FFFFFF / #1B1B19 — %100 Opak)"]
    L2["Layer 2: Floating Control Chrome (GlassChrome — Maks. 2 Eşzamanlı Yüzey)"]
    L0 --> L1
    L1 --> L2
    L1 -. "Horizon, Ledger, Takvim, Ekstre, Form Sheets" .-> N1["60/120fps Android & AAA Okunabilirlik"]
    L2 -. "Yalnızca: FloatingTabBar, UndoToast / FAB Menüsü" .-> N2["Light 0.88 / Dark 0.86 + border.glass"]
```

| Durum / Platform | Layer 0 & 1 | Layer 2 (`GlassChrome`, `≤2` eşzamanlı) |
|---|---|---|
| **iOS 26+** (`isLiquidGlassAvailable() && isGlassEffectAPIAvailable() && !reduceTransparency`) | Opak `bg.canvas` / `bg.wash` / `bg.sheet` | `<GlassView colorScheme={isDark?'dark':'light'} glassEffectStyle="regular" />` *(opaklık animasyonlu yüzeylerde `AnimatedGlassView` `glassEffectStyle: 'none'` geçişi)* |
| **iOS 16–25** | Opak | `<BlurView tint={isDark?'systemChromeMaterialDark':'systemChromeMaterialLight'} />` |
| **Android API 31+** | `<BlurTargetView ref={blurTargetRef}>` içinde opak | `<BlurView blurTarget={blurTargetRef} blurMethod="dimezisBlurViewSdk31Plus" />` + `overflow: 'hidden'` |
| **Android <31 / `isReduceTransparencyEnabled`** | Opak | `%100` opak `bg.glassOpaque` (`#FAF8F4` / `#1B1B19`) + `1px border.control` (`≥3.12:1`) |
| **Expo Web** | Opak | `backdropFilter: 'blur(22px) saturate(145%)'` + `bg.glass` (`0.88` Light / `0.86` Dark) + `border.glass` |

---

## 3. Tam Python-Doğrulamalı WCAG 2.2 AA Token Sözlüğü

### 3.1 Yüzey, Metin, Kenarlık, State Layer ve Kontrol Tokenları

| Token | Light (*Warm Paper & Carbon Ink*) | Dark (*Charcoal Ink & Warm Bone*) | Doğrulanan Kontrast (`Light` / `Dark`) |
|---|---|---|---|
| `bg.canvas` | `#FAF8F4` | `#10100F` | Ana kanvas *(saf `#000000` yasak)* |
| `bg.wash` | `#F0EDE5` | `#1B1B19` | `1.10:1` / `1.10:1` *(0px ton bandı)* |
| `bg.sheet` | `#FFFFFF` | `#1B1B19` | **`1.06:1`** / **`1.10:1`** *(yükseltilmiş sheet)* |
| `bg.glass` | `rgba(250,248,244,0.88)` | `rgba(20,20,18,0.86)` | En kötü zeminde `text.secondary`: **`5.85:1` / `5.08:1`** |
| `bg.glassOpaque` | `#FAF8F4` | `#1B1B19` | Reduce Transparency / Android `<31` |
| `bg.scrim` | `rgba(22,22,20,0.38)` | `rgba(0,0,0,0.68)` | Modal örtü |
| `bg.pressed` | `rgba(22,22,20,0.10)` | `rgba(244,242,236,0.12)` | M3 state layer (`hover: 0.05 / 0.07`, `focus: 0.10`) |
| `bg.disabled` | `#F0EDE5` | `#1B1B19` | Pasif buton zemini |
| `bg.track` | `rgba(22,22,20,0.22)` | `rgba(244,242,236,0.22)` | İlerleme çubuğu izi *(her zaman `%` etiketiyle birlikte)* |
| `text.primary` | `#161614` | `#F4F2EC` | **`17.08 / 15.49:1`** / **`17.01 / 15.41:1`** |
| `text.secondary` | `#53514B` | `#A7A49B` | **`7.48 / 6.78:1`** / **`7.64 / 6.92:1`** *(bölünmüş `₺` & kuruş)* |
| `text.tertiary` | `#67645C` | `#8E8B82` | **`5.57 / 5.05:1`** / **`5.59 / 5.06:1`** *(overline, placeholder)* |
| `text.disabled` | `#67645C` | `#8E8B82` | **`5.05:1`** / **`5.06:1`** (`bg.wash` üzerinde) |
| `accent.ink` / `fg` | `#161614` / `#FAF8F4` | `#F4F2EC` / `#10100F` | **`17.08:1`** / **`17.01:1`** |
| `border.hairline` | `rgba(22,22,20,0.10)` | `rgba(244,242,236,0.10)` | *Yalnız dekoratif satır ayırıcı* |
| `border.control` | `rgba(22,22,20,0.48)` | `rgba(244,242,236,0.38)` | **`3.17 / 3.12 / 3.24:1`** / **`3.32:1`** *(SC 1.4.11 ✅)* |
| `border.focus` | `#161614` (`2px`) | `#F4F2EC` (`2px`) | Web `:focus-visible`, `outlineOffset: 2px` |
| `border.glass` | `rgba(22,22,20,0.12)` | `rgba(244,242,236,0.14)` | Yüzen `GlassChrome` dış sınırı |
| `svg.refLine` | `text.tertiary @ 0.80` | `text.tertiary @ 0.80` | **`3.63:1`** / **`3.97:1`** *(SC 1.4.11 ✅)* |

*High Contrast (`Increase Contrast`) Override:* `border.hairline` → `0.32 / 0.30`; `border.control` → `0.78 / 0.72` (`>7:1`); `text.tertiary` → `text.secondary` (`AAA`); `bg.wash` → `#E8E4DA` / `#222220` + `1px` kenarlık; aktif alt çizgi `3px`.

### 3.2 Semantik Renkler (Renk-Dışı İkinci İşaret Zorunlu)

| Rol | Light FG (`canvas / wash / soft10`) | Dark FG (`canvas / wash / soft15`) | İkincil İşaret |
|---|---|---|---|
| `semantic.positive` | `#0B694B` (**6.31 / 5.72 / 5.46**) | `#47D69F` (**10.32 / 9.35 / 7.82**) | `+` / `✓` / tempo önde |
| `semantic.negative` | `#BE1E36` (**5.77 / 5.24 / 4.90**) | `#FB7185` (**7.07 / 6.41 / 5.74**) | Unicode `−` (`\u2212`) / `▲` |
| `semantic.caution` | `#994805` (**6.03 / 5.47 / 5.19**) | `#FBBF24` (**11.40 / 10.33 / 8.50**) | `!` / `Sapma` / yaklaşan |
| `semantic.noSpend` | `#0B6285` (**6.39 / 5.79 / 5.51**) | `#52C4F0` (**9.53 / 8.64 / 7.33**) | Elmas `◆` |
| `semantic.reminder` | `#6832B5` (**7.30 / 6.62 / 6.22**) | `#BCA0F5` (**8.60 / 7.79 / 6.67**) | Zil ikonu / `○` |

*Soft dolgular:* Light `10%`, Dark `15%` (`positiveSoft`, `negativeSoft`, `cautionSoft`, `noSpendSoft`, `reminderSoft`).

---

## 4. Tipografi Ölçeği, `%55` Bölünmüş `₺` ve Dynamic Type

- **Aile:** `Plus Jakarta Sans` (`500 / 600 / 700 / 800`). **Android Kuralı:** `fontFamily` ağırlıkla eşleşen özel dosya adıdır (`PlusJakartaSans_700Bold`), **ek `fontWeight` prop'u verilmez**, `includeFontPadding: false` zorunludur.
- **Türkçe `uppercase`:** `textTransform: 'uppercase'` yerine `.toLocaleUpperCase('tr-TR')` (`KATEGORİLER`, `LİKİDİTE`).

| Token | Boyut | Çift `lineHeight` | Ağırlık | Tracking | Kullanım |
|---|---|---|---|---|---|
| `type.numpad` | `52 → 40 → 32` | `56 / 44 / 36` | `800` | `-1.4` | Uzunluğa göre ölçeklenen giriş |
| `type.hero` | `44` *(dar `<360dp`: `38`)* | `48 / 42` | `800` | `-1.4` | `≤9` krk `44`, `10–12` krk `38`, `≥13` krk `32` (`−1.250.000,50 ₺`) |
| `type.statement` | `34` | `38` | `800` | `-1.0` | Tekil hesap / Kumbara tutarı |
| `type.screenTitle` | `18` | `24` | `700` | `-0.4` | **3 kök sekmede eşit TopBar başlığı** |
| `type.sheetTitle` | `20` | `26` | `800` | `-0.4` | Sheet / modal başlık |
| `type.rowTitle` | `15` | `20` | `600` | `-0.2` | Defter satır başlığı |
| `type.rowValue` | `15` | `20` | `700` | `-0.2` | Sağ sütun `tabular-nums` tutar |
| `type.body` | `14` | `20` | `500` | `-0.1` | Form input, açıklama |
| `type.sub` | `12` | `16` | `500` | `0` | Alt bilgi, chip, buton |
| `type.overline` | `11` | `14` | `700` | `+0.9` | Bölüm başlığı *(**asla tıklanmaz**)*, kesin alt sınır |

- **`<AmountText>` Disiplini:** `tabular-nums`, Unicode `−` (`\u2212`), tam sayıda `,00` gizli (`448 ₺` / `448,50 ₺`), Hero'da `%55` boyutlu `₺`/kuruş (`color: text.secondary`, **sıfır `opacity: 0.5`**), `flexShrink: 0`.
- **Dynamic Type Kırılma Kuralları:** `fontScale ≥ 1.35` → Hero alt satırı, `Bakiye/Seri`, formül 3. satır, Numpad kontrol satırı `flexWrap`/`column`; `fontScale ≥ 1.40` → `LedgerRow`, `Kategoriler` ve Kredi `2×2` ızgarası tek sütuna düşer; sabit krom (`TopBar`, alt bar, takvim sayıları, numpad modları) `maxFontSizeMultiplier={1.3}`.

---

## 5. Birleştirilmiş 6-Sistem Spacing, 4-Kademeli Yarıçap & Responsive 2-Pane

### 5.1 Çift-Sayı Spacing Tablosu (*Sıfır Dış Margin — `VStack/HStack gap`*)
- **Small:** `space.025 (2)`, `space.050 (4)`, `space.075 (6)`, `space.100 (8)`, `space.125 (10 — optik)`
- **Medium:** `space.150 (12)`, `space.200 (16)`, `space.250 (20)`, `space.300 (24)`
- **Large:** `space.400 (32 — standart bölüm nefesi)`, `space.500 (40 — geniş/Hero altı)`, `space.600 (48)`, `space.800 (64)`
- **Yasak:** Tek/kesirli ölçüler (`3px`, `13px`, `1.5px`) ve alt bileşenlerde dış `margin` / negatif `margin-bottom: -1px`.

### 5.2 4-Kademeli Yarıçap Dilbilgisi (*Radius Grammar*)
- **`0px`:** `bg.canvas`, `bg.wash` bantları, hairline ayırıcılar, `2px` sekme alt çizgisi, `3px/4px` ilerleme çizgileri.
- **`8px`:** Satır içi Swiss aksiyon çipleri (`Çekildi`, `Yattı`, `Tamam`, `+500`), Numpad şablon çipleri, tuş basım yüzeyi.
- **`28px`:** Native `formSheet` üst köşeleri (`padding: 20px` → iç blok `8px`).
- **`999px`:** Layer 2 yüzen `GlassChrome`, `UndoToast`, `56×56` `+` FAB, primary `InkButton`, seçili takvim günü dairesi.

### 5.3 Dokunma Hedefleri & Window Size Classes (M3 + Fluent 2 + Ant Design)
- **Zorunlu Hedef:** Tüm etkileşimli öğelerde iOS/Web **`≥ 44×44pt`**, Android **`≥ 48×48dp`** (`hitSlop` dâhil), komşu butonlar arası **`≥ 8dp`** boşluk.

| Sınıf | Genişlik | Kenar Payı | Sabit Gutter | Düzen |
|---|---|---|---|---|
| `compact-narrow` | `< 360dp` | `16px` | `12px` | Tek sütun, Hero `38pt`, `7G` yatay ticker |
| `compact` | `360–599dp` | `20px` | `12px` | Tek sütun (`~320px` iç genişlik), `56px` alt `GlassChrome` + `56×56` FAB |
| `medium` | `600–839dp` | `24px` | `16px` | Ortalanmış `maxWidth: 680px` defter (sol/sağ `1px` hairline) |
| `expanded` | `≥ 840dp` | `32px` | `24px` | `maxWidth: 1040px`, sol `72px` kartsız `NavigationRail` + `1px` dikey ayrımlı **2-Pane** (`Bugün`: Hero+Horizon `%45` │ Defter `%55`; `Akış`: Takvim `%42` │ Hareketler `%58`; `Cüzdan`: Özet+Hesaplar `%38` │ Ekstre `%62`) |

---

## 6. Hareket Fiziği (`Reanimated 4` + `RNGH v3`) & Haptics

- **Spatial Springs** *(konum/boyut)*: `snappy { damping: 22, stiffness: 380, mass: 0.7 }` · `standard { damping: 24, stiffness: 280, mass: 0.85 }` · `gentle { damping: 26, stiffness: 180, mass: 1.0 }`.
- **Effects Timing** *(opaklık/renk, sıfır overshoot)*: `fast 140ms`, `standard 200ms` (`Easing.out(Easing.cubic)`). **`transition: all` yasaktır.**
- **Worklet & Jest:** `scheduleOnRN` (`react-native-worklets`) + RNGH v3 `usePanGesture({ activeOffsetX: [-8, 8], failOffsetY: [-10, 10] })`.
- **Haptics (`src/ui/haptics.ts`, Web no-op):** Tuş `Light`, sekme/Horizon günü `Selection`, FAB uzun basma `Medium`, kayıt/`Harcamadım` `Success`, hata `Error`, yıkıcı onay `Warning`.
- **`useReducedMotion()`:** Tüm ölçek/yay/odometer animasyonları anlık geçiş veya `100ms` cross-fade'e indirgenir.

---

## 7. Ekran Bazlı Master Yerleşim Şemaları

### 7.1 `Bugün` (`src/app/(tabs)/index.tsx`)

```text
  26 Ara, Cmt                               ↺   Eye   Sliders    TopBar (48px, 44/48 hedef)

  BUGÜN KALAN                                                    11pt tracked (tr-TR)
  1.316 ₺                                                        44pt (38/32 uzun tutarda)
  380 / 1.696 ₺                                Maaşa 14 gün ▾    (Gerçek fiş matematiği)
  [Alt Limit bandı — yalnızca < 4.000 ₺ ise: ▲ 2.850 ₺]

  · · · · · · · · · · · · · · · · · İdeal                        0px-margin SVG Horizon
                        ╭──────────●   +4.031 ₺ önde ✓           (Tempo: kümülatif / Günlük:
              ╭─────────╯                                         tek-tık sabitleme + step bar)
  ────────────╯
  Tempo̲   Günlük                                     14G   Ay    (44pt hedef, 2px alt çizgi)
  ───────────────────────────────────────────────────────────    1px full hairline
  Bakiye 24.850 ₺ ›          6 Harcamasız ◆ · 11 Limit Altı ✓    (2 ayrı 48dp dokunma alanı!)
  ───────────────────────────────────────────────────────────

                         [ 32px nefes ]

  BUGÜN                                                −380 ₺    Monokrom 16px çizgi ikonlu
  ───────────────────────────────────────────────────────────    (0 squircle, 0 çift kontrol)
  [ikon] Öğle Yemeği                                   −240 ₺ ›  Dokun → Detay / Düzenle / Sil
         Yemek · Ziraat
  ───────────────────────────────────────────────────────────
  [ikon] Spotify Duo · Bonus · 99 ₺                 [Çekildi]    8px border.control buton
  ───────────────────────────────────────────────────────────
  [ikon] Su & ilaç · 21:00                            [Tamam]    (Tek sağ kontrol!)

                         [ 32px nefes ]

  KATEGORİLER                                        11.420 ₺    Sabit sütun: tutar 96px
  ───────────────────────────────────────────────────────────
  [ikon] Market                            %36        4.100 ₺
  ━━━━━━━━━━━━━━━━━━─────────────────────────────────────────    3px dolgu + bg.track + %
  Tüm kategoriler (6) ›                                          (MoM delta detayda)

        ( Bugün̲    Akış    Cüzdan )             ( + )            56px GlassChrome + 56×56 FAB
```

### 7.2 `Akış`, `Cüzdan` & `quick-entry.tsx`
- **`Akış` (`flow.tsx`):** `‹ Aralık 2026 ›` (`44/48` oklar + farklı ayda `Bugüne Dön`) + `History` + `Eye` + `Sliders` → Alt çizgili **`Hareketler̲  Düzenli  Bakiye`** + **`Ara`** satır içi açılımı (arama aktifken takvim gizlenir, 0 sonuçta `[Aramayı Temizle]`).
  - `Hareketler`: Kenardan kenara katlanır `Pzt–Paz` takvim (**WCAG 1.4.1 şekiller: `▲` aşım, `◆` harcamasız, `•` limit altı** — seçili dairede de korunur!). Güne dokununca `bg.wash` Odak Bandı (`+ Ekle` **`selDay` ön-dolu**, `0 ₺` günde `◆ Harcamadım`, `×` kapat) açılır ve **o gün alttaki `DİĞER GÜNLER` listesinden çıkarılır (sıfır çift gösterim!)**.
  - `Düzenli`: Yatay kaydırılabilir **`Yaklaşan 7 Gün` Hairline Ticker (`minW: 136px`, dikey `│`)** + alt çizgili **`Abonelik̲  Gelir`** + `+ Ekle` + tam Türkçe **`Çekildi`** / **`Yattı`** (sabit `minW: 76px`) + satır içi düzenle/durdur + kapalı `Durdurulanlar` (**`Sürdür`** & `Sil` dahil) ve `Süresi Bitenler`.
- **`Cüzdan` (`wallet.tsx`, canlı aya kilitli):** Alt çizgili **`Likidite̲  Net Değer`** (`44pt`) + `Sapma` yönlü satırı (`Gerçek +120 ₺ fazla | Eşitle ›` → `balance-reconcile.tsx`: `Bütçe̲  Çapa`, çapa tarihi, borç/limit düzenleme, Undo'ya bağlı!) → **Sabit 2'li üst ray: `Hesaplar̲  Birikim`** *(Birikim asla ekran dışına itilmez!)*.
  - `Hesaplar`: `Banka & Nakit`, `Kredi Kartları` (`3px` kullanım + `%` + `Kesim/Son`), `Elden Nakit · Kapalı [Etkinleştir]` (pasifse), **`+ Kart / Hesap`**. Karta dokununca **Tekil İsviçre Banka Ekstresi** (`‹ Hesaplar`, `Düzenle`, **2×2 hairline ızgara**: `Limit | Kalan`, `Kesim/Son | Oto/Manuel`, `Borç Öde`, `+ Taksit`, etkileşimli `Taksitler`, `Son Ödemeler` / `creditPayments`).
  - `Birikim`: `Kumbara` (`+ Ekle` / `− Çek` → **banka bağlantılı çift kayıt**, `Geçmiş (50) ›`) + `Hedefler` (`+ Hedef`, `4px` `%25/50/75` çentikli çizgi + `%`, banka bağlantılı `+500`, `%100`'de `Tamamlandı ✓`).
- **`quick-entry.tsx` (5 Bant, Kaydırmasız):** `Gider̲  Gelir  Kart Öde  Transfer` → Otomatik ölçekli tutar + **tek dinamik yuva** (`0 ₺`: `8px` çerçeveli şablonlar / `Tamamını Öde`; `>0 ₺`: **Gece Kaygısı Fısıltısı** `Bugün −152 ₺ · Yarından 1.304 ₺/gün`, geçmiş tarihte dürüst uyarı + `Bakiyeden düş` anahtarı, bakiye aşımında sessiz kırpma yerine kırmızı hata!) → Tek satır **`Kaynak ▾`** *(Gelir'de kredi kartları dışlanır! `Kart Öde`'de `Ziraat ▾ → Bonus ▾`!)* · **`Bugün ▾`** *(`Dün` kısayolu + `≤ bugün`)* · **`Not`/`Detay`** → Alt çizgili kategori → `48px` düz tuş takımı + gerçek `disabled` `Kaydet`/`Ekle`/`Öde`/`Transfer`.

---

## 8. Eksiksiz Durum Kataloğu (11 Zorunlu Durum)

1. **İlk Açılış (0 kart/gelir/harcama):** Kartsız `bg.wash` 3-adımlı kurulum (`1. İlk Hesap`, `2. Maaş Günü`, `3. Hazır` + `Yedekten Geri Yükle` / `Demo`).
2. **Yüklenme (`!isLoaded`):** Splash + `>300ms` statik `bg.wash` iskelet çubukları.
3. **Bugün `0 ₺` Harcama:** `noSpend` vurgu + `◆ Harcamadım` (tıklayınca UndoToast).
4. **Limit Aşımı (`> %100`):** Horizon eğrisi `semantic.negative`, kısıtsız `%275 · ▲`.
5. **Sıfır Limit (`dailyLimit === 0`):** `caution` `"LİMİT TÜKENDİ"` (yanlış `Harcamadım` sevinci yok).
6. **Alt Limit Uyarısı (`< lowBalanceThreshold`):** `48px` hairline uyarı bandı (`Bugün` ve `Cüzdan`).
7. **Geçmiş Boş / Dolu & Gelecek Ay:** `Bugüne Dön` + `Öngörülen Net Bakiye & Günlük Limit`.
8. **6 Satır İçi Doğrulama Hatası:** `2px` kırmızı alt çizgi + `Error` haptic + `assertive` duyuru.
9. **Yıkıcı Onay Sheet'i:** `SIFIRLA` yazma onaylı geri alınamaz sıfırlama, taksitli kart silme onayı.
10. **Arama 0 Sonuç:** Takvim gizli, `[Aramayı Temizle]`.
11. **`%100` Hedef / `0 ₺` Borç / Pasif Nakit / Durdurulan `Sürdür`:** Tüm uç kayıt durumları eksiksiz.

---

## 9. Erişilebilirlik, Klavye/Web Odak & Sıfır Sızıntılı Gizlilik

- **Horizon Erişimi:** Tek-dokunuş sabitleme + `‹ 24 Ara · −610 ₺ · Sıfırla ›` adım çubuğu + `role="slider"` / `adjustable` (`ArrowLeft/Right`, `Escape`) + `<title>/<desc>`.
- **Karma Satırlar & Semantik:** `accessibilityActions` ile iç butonları yutmayan VoiceOver odakları; tüm başlıklarda `header`; sekmelerde `tablist/tab/selected`; tiklerde `checkbox/checked`; Toast'ta `role="status" aria-live="polite"`; Sheet'lerde `role="dialog" aria-modal="true"` + `Escape` + kapatma düğmesi.
- **Gizlilik Modu (0 Sızıntı):** Tutar → `•••• ₺` (`"Tutar gizli"`), `%` → `%••`, MoM gizli, Horizon düz maskeli çizgi, çubuklar `%0` nötr iz, `0px` yerleşim kayması.

---

## 10. 10-Alan Sıfır Fonksiyon Kaybı Kanıtı & Korunan Betalar

Tüm 10 v1.2 alanı (`calculateDailySpendable`, 4-mod CRUD + `Kart Dışı` + geçmiş koruması, `Pzt–Paz` takvim + arama + bakiye senkronu, düzenli gelir/abonelik + Mühlet + Durdurulanlar + `Yattı/Çekildi`, banka/kredi oto-manuel limit + taksit + nakit, `Sapma`/`anchor`/`Bugünü İşle`, seriler + Horizon + kategori MoM, çift kayıtlı Kumbara + Hedefler, abonelik/özel anımsatıcılar + `trackOnCalendar`, Gizlilik + evrensel 25-adım Undo + Alt Limit + Tema + JSON yedek + `schoolMealDays`) **%100 korunur**.

*Teknik uygulama için:* [beta2_implementation_program.md](beta2_implementation_program.md) · *Kartlı alternatif:* [design.md](../beta-1/design.md).
