# Harcama Beta 3 — Master Tasarım Sistemi (`Sinyal Enstrüman` / `Tactile Signal Instrument`)

> **Durum:** Denetlenmiş **`design.md` Öncülü** (`Beta 3 v3.1` — Neo-Swiss Endüstriyel Cep Enstrümanı).  
> **Bağlı Belgeler:** [beta3_research_and_audit_report.md](beta3_research_and_audit_report.md) · [beta3_implementation_program.md](beta3_implementation_program.md) · [harcama_beta3_signal_demo.html](harcama_beta3_signal_demo.html)  
> **Korunan Alternatifler:** [Beta 1 Kartlı (`design.md`)](../beta-1/design.md) · [Beta 2 Kartsız (`design_beta2_cardless.md`)](../beta-2/design_beta2_cardless.md) · [Harcama v1.2](https://github.com/st1llraven/Harcama) *(dokunulmadı)*.  
> **Hedef Repo & Platformlar:** `Harcama-UI-Beta-Signal` · iOS 16+ · Android 9+ · Expo Web *(0 yeni native paket)*.

---

## 1. Kimlik ve 9 Kesin Tasarım İlkesi

*Köken: Florin Polarite Mimarisi × Dieter Rams / Braun `ET66` × Teenage Engineering `OP–XY` × Wise Fiş × Monzo Flex.*

1. **Sıfır Cam, Saf Donanım (*Pure Fabric*):** `%100` opak React Native `<View>` bileşenleri. `expo-blur`, `expo-glass-effect`, `expo-linear-gradient` ve `react-native-svg` **yasaktır**. 120fps Android/iOS/Web ve sıfır compositor hatası garanti edilir.
2. **İkili Sinyal Polaritesi:** `%92` nötr kemik/obsidyen ve karbon mürekkep. **Sinyal Sarı (`#F5E642` / `#E8CE30`)** yalnızca (a) birincil aksiyon CTA & `+` mekanik FAB, (b) aktif bugün/döngü çubuğu ve (c) `Payday Slice Lensi` için ateşlenir. **Güvenlik Vermilion (`#B8250F` / `#FF6B52`)** yalnızca aşım, negatif `Sapma` ve bekleyen ödeme tehlike çentikleri içindir.
3. **Gece Polaritesi (*Nocturnal Discipline*):** Koyu modda **asla** tam ekran parlak sarı yüzey gösterilmez. `Payday Slice Lensi` açık modda tam ekran `#F5E642`, koyu modda **Obsidyen `#0C0C0B` + Sıcak Okra `#E8CE30` (`12.40:1`)** olur.
4. **Sıkı Çerçeve Kotası (*Anti-"Grid Prison"*):** Tek ekranda en fazla **2 adet `1px` çerçeveli Tier-1 enstrüman** (Monolit + maks. 1 Satır İçi Çözüm Kutusu). Tüm tekrarlayan listeler (hareketler, kategoriler, hesaplar, takvim hücreleri, hedefler) açık kanvasta `hairlineWidth` çizgilerle ayrılır.
5. **Tartışmasız Mekanik Affordance:** Açık zemindeki her Sinyal Sarı buton/FAB **`1px solid #111110`** çevre ve **`4px` alt etek** (`borderBottomWidth: 4` → basımda `2px` + `translateY: 2`) taşır. Açık zeminde sarı **metin** yasaktır. Tüm gezilebilir satırlarda `›`, açılırlarda `▾`, gerçek `disabled` durumu bulunur.
6. **Dürüst TR Matematiği & `360dp` Dayanıklılığı:** Sahte kategori tavanı yoktur. `"Çizgi bugün"` iğnesi yalnızca Aylık Havuz çubuğunda ve önceki ayı olan MoM kategori çubuklarında çizilir. `tabular-nums`, Unicode `−` (`\u2212`), üstte etiket ve `44/38/32px` kademeli hero ile `−124.850,50 ₺` taşmadan sığar.
7. **Tek El, `56×56dp` FAB Hızı:** Bağımsız **Sinyal Sarı `56×56dp` mekanik FAB** sağ başparmak bölgesindedir (`1-FAB olacak` kuralı + M3 ayrım kuralı). Uzun basma hızlı menüsü (`Harcamadım` korumalı, `Transfer`, `Kart Öde`, `Bugünü İşle`) sunar.
8. **Satır İçi Çözüm Önceliği:** Geciken ödeme, günlük aşım, düşük bakiye ve `Sapma` tek bir öncelik kuyruklu `1px` **Çözüm Kutusu** içinde (`P1 > P2 > P3 > P4`, `+N diğer ▾`) toplanır; sağlıklı günde gizlenir.
9. **`%100` `Harcama v1.2` Sıfır Fonksiyon Kaybı:** 3 sekme (`Bugün · Akış · Cüzdan`) + 2 ana sheet (`Payday Slice`, `Braun ET66 QuickNumpad`) + `Bakiye Kayıtları` + `Ayarlar` + `Tekil Hesap Ekstresi` ile tüm 10 alan ve `harcama_budget_app_v1` JSON şeması eksiksiz korunur.

---

## 2. Sıfır-Cam 3-Katmanlı Yüzey ve Yarıçap Dilbilgisi

```mermaid
flowchart TD
    T0["Tier 0: Acik Kanvas (0px yaricap, hairline ayirici — Tum listeler ve takvim)"]
    T1["Tier 1: Cerceveli Enstrumanlar (10px yaricap, 1px kenarlik — Maks 2/ekran)"]
    T2["Tier 2: Dokunsal Kontroller (2px segment/igne, 6px ET66 tus, 12px 56x56 FAB, 24px formSheet)"]
    T0 --> T1
    T1 --> T2
```

| Katman / Yarıçap | Kullanım Alanı | Yasak |
|---|---|---|
| **`0px` (Tier 0)** | `canvas` zemini, `hairline` satır ayırıcılar, bare Aylık Havuz çubuğu, tüm listeler | Satır başı dış kutu / kart gölgesi |
| **`2px` (Atomik)** | 31-gün şeridi çubukları, `"Çizgi bugün"` iğnesi, `8px` tempo/kullanım izleri, taksit/maaş blokları | `< 3:1` kontrastlı soluk segment |
| **`6px` (Mekanik)** | Braun `ET66` tuşları, `Çekildi`/`Yattı`/`Tamam` aksiyonları, 2/3/4'lü seçici raylar, `Kaydet` barı | `borderBottomWidth: 3` (yalnız **`4px → 2px`**) |
| **`10px` (Tier 1)** | Hero Monolit (`Bugün`, `Cüzdan`), **en fazla 1** Satır İçi Çözüm Kutusu, Seçili Gün Denetçisi | Tek ekranda `>2` çerçeveli büyük blok |
| **`12px` (FAB)** | Bağımsız **`56×56dp` Sinyal Sarı `+` FAB** (`right: 16`, `bottom: 64 + safeBottom + 16`) | Alt bar içine gömülü küçük `+` tuşu |
| **`24px` (Üst Sheet)** | Native `formSheet` (`Payday Slice`, `Braun ET66 QuickNumpad`, `Tekil Ekstre`, `Bakiye`) | `BlurView` veya `GlassView` katmanı |

---

## 3. 44-Çift Python-Doğrulamalı WCAG 2.2 AA Token Sözlüğü (`FAILS=0`)

### 3.1 Ana Yüzey, Mürekkep, Sinyal ve Kontrol Tokenları
| Token | Light (*Kemik & Karbon + Sinyal Volt*) | Dark (*Obsidyen & Sıcak Okra*) | Doğrulanan Kontrast (`L` / `D`) |
|---|---|---|---|
| `surface.canvas` | `#F4F2EC` | `#0C0C0B` | Ana zemin |
| `surface.raised` | `#FFFFFF` | `#171715` | Sheet / seçili yüzey |
| `surface.recessed` | `#EAE7DF` | `#232320` | Pasif / devre dışı zemin |
| `surface.dock` | `#FAF8F4` | `#141413` | `64px` katı alt navigasyon |
| `surface.monolith` | `#111110` | `#181816` (`1px #6E6C64`) | Daima koyu hero (`D` çerçeve **`3.72:1`**) |
| `signal.primary` | `#F5E642` (`1px #111110`!) | `#E8CE30` (etek `#78670A`) | Mürekkep **`14.65:1`** / **`12.40:1`** · Etek **`3.49 / 3.55:1`** |
| `ink.primary` | `#111110` | `#F4F2EC` | **`16.88:1`** / **`17.48:1`** |
| `ink.secondary` | `#595750` | `#A8A59C` | **`6.46:1`** / **`7.22:1`** (`monolith`) |
| `ink.disabled` | `#65625A` | `#8E8B82` | **`4.93:1`** / **`4.63:1`** (`recessed`) |
| `monolith.ink` / `ink2` | `#FAFAF7` / `#B5B2A8` | `#F4F2EC` / `#A8A59C` | **`18.07 / 8.91:1`** / **`15.4+ / 7.22:1`** |
| `monolith.elapsed` | `#767670` | `#767670` | **`4.13:1`** / **`3.89:1`** (`SC 1.4.11`) |
| `monolith.future` | `#D8D6CE` (`1px` boş) | `#D8D6CE` (`1px` boş) | **`12.98:1`** (`SC 1.4.11`) |
| `onYellow.sub` / `future` | `#4A4414` / `#635910` | `#E8CE30` / `#E8CE30` (`Obsidyen`) | **`7.65:1` / `5.49:1`** (`L`) · **`12.40:1`** (`D`) |
| `border.control` / `frame` | `#76736A` / `#111110` | `#6E6C64` / `#75736B` | **`4.23:1`** / **`3.72 / 4.12:1`** (`SC 1.4.11`) |
| `border.dockRule` / `track` | `#8A867C` / `#878378` | `#6A6860` / `#6A6860` | **`3.24 / 3.38:1`** (`L`) · **`3.51:1`** (`D`) |
| `keycap.bg` / `border` / `skirt` | `#FFFFFF` / `#76736A` / `#111110` | `#262623` / `#7A7870` / `#8E8B82` | `D`: Border **`4.17:1`**, Skirt **`5.41:1`** |
| `border.hairline` | `rgba(17,17,16,0.14)` | `rgba(244,242,236,0.14)` | *Yalnız dekoratif satır ayırıcı* |
| `focus.ring` | `#111110` (`2px`, offset `2px`) | `#E8CE30` (`2px`, offset `2px`) | Web `:focus-visible` & klavye |

### 3.2 Semantik Renkler (Renk-Dışı İkinci İşaret Zorunlu)
| Rol | Light (`canvas` / `signal` / `resTint`) | Dark (`surface` / `resTint`) | Daima-Koyu Monolit | İkincil İşaret |
|---|---|---|---|---|
| **Vermilion (`neg`/tehlike)** | `#B8250F` (**`5.67 / 4.92 / 5.53`**) | `#FF6B52` (**`6.39 / 6.18`**) | **`#FF6B52` (`6.73:1`)** | `−` / `▲` |
| **Emerald (`pos`/onay)** | `#146C43` (**`5.76 / 5.00`**) | `#4ADE80` (**`10.30`**) | **`#4ADE80` (`10.84:1`)** | `+` / `✓` |
| **No-Spend (`noSpend`)** | `#0B6285` (**`6.05`**) | `#52C4F0` (**`8.99`**) | **`#52C4F0` (`9.46:1`)** | `◆` |
| **Caution (`caution`)** | `#8A4B00` (**`6.08`**) | `#FBBF24` (**`10.75`**) | `#FBBF24` | `!` |
| **Reminder (`rem`)** | `#6832B5` (**`6.92`**) | `#BCA0F5` (**`8.11`**) | `#BCA0F5` | Zil / `○` |

*Koyu mod dolu semantic CTA metin rengi daima **`#0C0C0B`** (`6.97:1` Vermilion, `11.23:1` Emerald).*  
*`Increase Contrast` override:* Açık `#B8250F → #8F1808` (`7.07:1` sarı üstü), `#146C43 → #0B4D2E` (`7.70:1`), `border.control` → `#111110` (`2px`), `onYellow.future` → `#111110`.

---

## 4. Tipografi, `%55` Bölünmüş `₺` & Çift-Sayı 2/4/8px Grid

- **Font:** `Plus Jakarta Sans` (`500/600/700/800`), Android'de `fontWeight` prop'u verilmeden doğrudan ağırlık dosya adı (`PlusJakartaSans_800ExtraBold`) + `includeFontPadding: false`. Türkçe büyütmede `.toLocaleUpperCase('tr-TR')`.
- **Çift-Sayı Tipografi Skalası:** `numpad: 48/40/32` · `hero: 44/38/32` (`≤8 krk: 44`, `9–11: 38`, `≥12: 32`) · `statement: 32` · `sheetTitle: 20` · `screenTitle: 16` · `rowTitle/Value: 14` (Bold `700` tutar) · `body: 14` · `sub: 12` · `overline: 11` (tracked `+0.9px`, **asla tıklanmaz**). `13px`, `15px`, `12.5/13.5/15.5` **yasaktır**.
- **Spacing:** `2 / 4 / 6 / 8 / 10 / 12 / 16 / 20 / 24 / 32 / 40 / 48 / 64`; alt elemanlarda dış margin yerine ebeveyn `gap`.
- **Dokunma Hedefleri:** Tüm aksiyonlar **`≥ 48×48dp` Android / `≥ 44×44pt` iOS-Web** (`hitSlop` dâhil). Evrensel TopBar'da `48×48dp` hit alanları (`36×36` görsel kutu ortalı).
- **Dynamic Type (`fontScale ≥ 1.35`):** Sabit `height` yasak (`minHeight` yalnız); Hero üst/alt satırları, kategori çubukları ve `2×2` ızgaralar tek sütuna yığılır.
- **Window Size Classes:** `<360dp` (`padH: 12`, Hero `32px`), `360–599dp` (`padH: 16`, `64px` dock + `56×56` FAB), `600–839dp` (`80dp` sol Navigation Rail + `680px` ortalı kanvas), `≥840dp` (`80dp` Rail + **2-Pane**: sol `400dp` Monolit/Çözüm/Havuz, sağ `flex:1` Defter/Analiz/Ekstre).
- **Scroll Clearance (`WCAG 2.4.11`):** `paddingBottom: 64 + insets.bottom + 88` (Web `scroll-padding-bottom: 152px`).

---

## 5. Ekran Bazlı Master Yerleşim Şemaları

### 5.1 `Bugün` (`src/app/(tabs)/index.tsx`)
```text
  [‹ Ara 2026 ›]                           [↺]  [Eye]  [Gear•]   48×48dp hedefler (3 sekmede)
  ┌───────────────────────────────────────────────────────────┐
  │ BUGÜN HARCANABİLİR · MAAŞA 14 GÜN               [Döngü ›] │  Jet-Siyah Monolit (10px)
  │ 936 ₺                                                     │  (%55 bölünmüş kuruş/₺, tabular)
  │ 380 / 1.316 ₺ · %29                                       │  (limit=0 → "LİMİT TÜKENDİ")
  │ ▓▓▓▓▓▓▓▓▓◆▓▓▓▓▓▓▓█ □ □ [□!] □ [□!] □ □ □ □ □              │  31-gün şeridi (sade <View>)
  │ 1 Ara · 26. gün / 31 · 31 Ara                             │  (! = #FF6B52 tehlike çentiği)
  │ ┌───────────────────────────────────────────────────────┐ │
  │ │        [ 2 bekleyen işlemi incele ]                   │ │  #F5E642 / #E8CE30 (4→2px etek)
  │ └───────────────────────────────────────────────────────┘ │
  └───────────────────────────────────────────────────────────┘
  ┌───────────────────────────────────────────────────────────┐  Tier-1 (Yalnız aktifse, maks 1!)
  │ P1 · Spotify Duo · 99 ₺ · Bonus          [+1 diğer ▾]    │  1px #111110 (#75736B D)
  │ [Çekildi]                                                 │  (P1>P2>P3>P4 tek kuyruk)
  └───────────────────────────────────────────────────────────┘

  AYLIK HAVUZ                                    ◆ Çizgi bugün   Kutusuz bare şerit (0px)
  ███████████████████████┃◆░░░░░░░                               2px iğne + 1px oyuk halo
  ───────────────────────────────────────────────────────────    %64 · 11.420 / 18.430 ₺

  BUGÜN                                                −380 ₺    Açık Defter (hairline)
  [ikon] Öğle Yemeği · Ziraat                         −240 ₺ ›
  [ikon] Su & ilaç · 21:00                            [Tamam]    6px, 4px→2px etek

  KATEGORİLER (İLK 4 · MoM TEMPO)            Analiz'e git ›
  Yemek          ▲ +%12         2.950 ₺
  ██████████████████┃◆░░░░░░                                     (prev=0 → iğnesiz salt pay)
  ───────────────────────────────────────────────────────────
  [  Bugün̲  |   Akış   |  Cüzdan  ]                  ┌───────┐   64px katı dock (0 blur)
                                                     │   +   │   56×56dp FAB (12px, 4px etek)
                                                     └───────┘
```

### 5.2 `Payday Slice Lens`, `Akış`, `Cüzdan` & `Braun ET66 QuickNumpad`
- **`Payday Slice Sheet` (`24px` üst radius):**
  - Açık mod tam ekran **`#F5E642`** (`#111110` ink); Koyu mod **Obsidyen `#0C0C0B` + Okra `#E8CE30`**.
  - `MAAŞA N GÜN KALDI` + canlı **`Maaş Günü: [−] 10 [+]`** stepper.
  - **Uyarlanabilir Blok Izgarası:** `≤14` gün → uzun dikey çerçeveli bloklar; `≥15` gün → **7-sütunlu matris (`≥40dp` blok)**. Tehlike çentikli güne dokununca tek satır denetçi (`28 Ara · Spor Salonu −1.106 ₺`).
  - **Wise 3-Satırlı Likidite Fişi:** `Banka & Nakit (Gün başı)` → `− Kesin Ödemeler (N)` → `= Net Havuz ÷ Kalan Gün = X ₺/gün` + `"Yatmamış gelirler dahil edilmez."` + 1-tık `Ödendi` listesi.
- **`Akış` (`Takvim | Planlı | Analiz` + `Ara` + `Bakiye (N)`):**
  - **`Takvim`:** Canlı aramada takvim ilk karakterde gizlenir (`Aramayı Temizle`). Tek dış `1px` çerçeveli `Pzt–Paz` ızgarası (`▲ ◆ •` WCAG 1.4.1). Altında `1px` **Seçili Gün Denetçisi** (`+ Ekle` `selDay` ön-dolu, `◆ Harcamadım`, hatırlatıcı tikleri, bakiye kaydı) + **0-tekrar `DİĞER GÜNLER`**.
  - **`Planlı`:** Yatay `Yaklaşan 7 Gün` `1px` bilet şeridi + `Abonelik | Gelir | Hatırlatıcı` + tam Türkçe **`Çekildi` / `Yattı`** + `Durdurulanlar` (**`Sürdür`**) + `Süresi Bitenler (N)` + `paymentTiming`.
  - **`Analiz`:** Saf-`<View>` `14G/Ay` günlük sütun enstrümanı (çubuğa tek-tık sabitleme + `‹ gün · tutar · Sıfırla ›`) + 8 kategori tam liste + cezasız `Harcamasız` blok şeridi.
- **`Cüzdan` (`Net Değer` Monoliti + `Hesaplar | Birikim`):**
  - Monolit: **`NET DEĞER`** (`Banka & Nakit + Birikim − Borç`) + 4-sütun (`Banka & Nakit`, `Kredi Borcu`, `Kalan Limit`, `Birikim`) + `[Transfer] [Bakiye Kaydı] [Sapma: +120 ₺ ▾]`.
  - `Hesaplar`: Banka, Nakit (pasifse `Etkinleştir`), Kredi Kartları (`%` kullanım + `Kesim/Son`). Satıra dokununca **Tekil Hesap Ekstresi** (`2×2` ızgara, `Borç Öde` [0 borçta `disabled`], `+ Taksit`, segmentli `5/12` `Taksitler`, `Son Ödemeler` [`creditPayments` iptal/düzenle]).
  - `Birikim`: Varsayılan `Ziraat` kaynaklı çift kayıtlı `Kumbara` & `Hedefler` (`"Net değer değişmez"` / `"Kart Dışı · Net değer artar"` canlı fısıltı, `25/50/75%` çentikleri, `%100` `Tamamlandı ✓`).
- **`Braun ET66 QuickNumpadSheet` (4 Mod: `Gider | Gelir | Kart Öde | Transfer`):**
  - `0 ₺`: `Gider` şablon çipleri (`Kahve 145 ₺`, `Market 380 ₺`, `Ulaşım 65 ₺`), `Kart Öde` **`Tamamını Öde`**.
  - `>0 ₺`: **Gece Kaygısı Fısıltısı** (`daysRemaining === 1` → `"Döngünün son günü"`, kredi kartı → `"Bonus borcu +X ₺ · Banka değişmez"`, banka → `"Bugün K ₺ · Yarından Y ₺/gün"`).
  - `Gelir`/`Transfer`: kredi kartı kesin dışlanır (`bankCards[0]` oto-yedek); `Kart Öde`/`Transfer` çift `Kaynak ▾ → Hedef ▾` (`⇄` yer değiştir); `Bugün | Dün | Tarih ≤ bugün` + geçmişte oto-KAPALI `Bakiyeden düş`; kırpmasız Vermilion doğrulama (`[Tümünü kullan]`); katlanır `+ Not`; `4×3` `ET66` mekanik tuş takımı (`4px→2px`) + gerçek `disabled` sarı CTA.

---

## 6. 11 Zorunlu Durum & 0-Sızıntılı Gizlilik Modu

**11 Durum:** (1) `3-Adımlı İlk Kurulum` (`Maaş Günü → Banka & Nakit → Rezerv & Hazır`), (2) Statik iskelet yüklenme, (3) `0 ₺` gün (`◆ Harcamadım`), (4) Limit aşımı (kısıtsız `%142 ▲`, çubuk `%100`), (5) **`dailyLimit === 0`** (`spentPct: null`, `"LİMİT TÜKENDİ"`, asla `%100/NaN`), (6) Alt limit `< 4.000 ₺`, (7) Geçmiş/Gelecek ay (`Bugüne Dön` + `+` FAB toasta `"Bugüne geçildi"`), (8) Kırpmasız satır içi doğrulama (`assertive`), (9) **`SIFIRLA` yazma onaylı** yıkıcı sıfırlama, (10) Arama 0 sonuç (`Filtreleri Temizle`), (11) `%100` Hedef / `0 ₺` Borç (`Borç Öde` disabled) / Durdurulan `Sürdür`.

**0-Sızıntılı Gizlilik Modu (7 Kilit):** (1) 31-gün şeridi yalnız takvim zamanını gösterir (Vermilion çentik ve yeşil kapak gizli); (2) `Payday Slice` Wise fişi `•••• ₺` ve bloklar nötr takvim günü; (3) Aylık Havuz dolgu `%0` (`◆ Çizgi bugün` tarih iğnesi kalır, `%••`); (4) Kategoriler `%0` dolgu, MoM gizli ve **sabit kanonik sıra** (`Yemek → Market → Ulaşım → Alışveriş → Faturalar → Eğlence → Sağlık → Diğer`); (5) Kredi & taksit blokları `%0` ve `• / •`; (6) Hedefler `%0` ve `%••`; (7) Numpad/hata metinleri/Çözüm Kutusu/`accessibilityLabel` dahil tüm tutarlar `•••• ₺`.

*Uygulama planı:* [beta3_implementation_program.md](beta3_implementation_program.md) · *Denetim raporu:* [beta3_research_and_audit_report.md](beta3_research_and_audit_report.md).
