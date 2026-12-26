# Harcama Beta 3 — Teknik Uygulama Programı (`Expo SDK 58` / `Harcama-UI-Beta-Signal`)

> **Durum:** İnşaya hazır teknik plan (`Beta 3 v3.1` — **`0` yeni native paket**, **%100 saf Fabric `<View>`**).  
> **Bağlı Belgeler:** [design_beta3_signal.md](design_beta3_signal.md) · [beta3_research_and_audit_report.md](beta3_research_and_audit_report.md)  
> **Doğrulanan Üretim Yığını:** `expo ~58.1.1` · `react 19.3.0` · `react-native 0.88.1` · `reanimated 4.7.1` · `worklets 0.13.0` · `rngh ~3.3.0` · `expo-router ~58.0.34` · `typescript ~6.0.3` · `typedRoutes: true` · `reactCompiler: true`.

---

## 1. Sıfır-Paket Mimarisi & Temizlik Matrisi

Beta 3, **mevcut `Harcama v1.2` bağımlılıklarıyla tek bir yeni native paket kurmadan** çalışır; hatta 7 ağır/gereksiz paketi çıkararak en hafif Expo Go ve geliştirme derlemesini üretir:

| Kategori | Paketler | Karar |
|---|---|---|
| **Zorunlu Yeni Native Paket** | *Yok* | **`0` paket** — mevcut `package.json` yeterli |
| **Çıkarılabilir Ağır Paketler** | `expo-blur`, `expo-glass-effect`, `expo-linear-gradient`, `@expo/ui`, `expo-image`, `expo-symbols`, `expo-web-browser` | **Kaldır / kullanma** (`react-native-svg` **hiç eklenmez!**) |
| **İsteğe Bağlı Expo Go Paketleri** | `expo-haptics` (Web no-op sarmalayıcı), `jest-expo` / `jest` / `@types/jest` (`devDependencies`) | Faz 0'da `npx expo install` ile eklenebilir |
| **`app.json` Düzeltmesi** | `"web": { "output": "single" }` (`server` SSR AsyncStorage çakışmasını kapatır) | Zorunlu |
| **Kaldırılacak Eski RN Kodu** | `UIManager.setLayoutAnimationEnabledExperimental(true)` (`_layout.tsx`) | New Arch `0.88.1`'de deprecated |

---

## 2. Modüler `<400 LOC` Dosya Ağacı (`Harcama-UI-Beta-Signal`)

```text
Harcama-UI-Beta-Signal/
├── app.json                          # web.output: "single", userInterfaceStyle: "automatic"
├── src/
│   ├── global.css                    # Web :focus-visible (2px/2px), scroll-padding-bottom: 152px
│   ├── app/                          # Expo Router (ekran dışı kod YOK)
│   │   ├── _layout.tsx               # Font yükleme (Plus Jakarta Sans 500–800), ThemeProvider, Store
│   │   ├── (tabs)/
│   │   │   ├── _layout.tsx           # 64px katı SignalDock + bağımsız 56×56dp mekanik FAB
│   │   │   ├── index.tsx             # Bugün (Hero Monolit + Çözüm Kutusu + Havuz + Defter)
│   │   │   ├── flow.tsx              # Akış (Takvim | Planlı | Analiz)
│   │   │   └── wallet.tsx            # Cüzdan (Net Değer Monoliti + Hesaplar | Birikim)
│   │   ├── payday-slice.tsx          # formSheet (Light #F5E642 / Dark #0C0C0B + #E8CE30)
│   │   ├── quick-entry.tsx           # formSheet Braun ET66 4-modlu mekanik tuş takımı
│   │   ├── balance-reconcile.tsx     # formSheet Bakiye Kayıtları + Bugünü İşle + Sapma
│   │   ├── account-statement.tsx     # formSheet Tekil Hesap Ekstresi (Taksit + creditPayments)
│   │   ├── reminders.tsx             # modal (0 iç içe modal — v1.2 Bug #4 kapanışı)
│   │   ├── history.tsx               # formSheet 25-adımlı Geri Al geçmişi
│   │   └── settings.tsx              # modal Tema, Alt Limit, Yedek, SIFIRLA onay sheet'i
│   ├── design/
│   │   ├── tokens.ts                 # 44-çift doğrulamalı Kemik/Obsidyen token tablosu + Increase Contrast
│   │   ├── typography.ts             # Android ağırlık dosya adı kuralı + stepped hero helper
│   │   ├── motion.ts                 # Mekanik spring {damping:26, stiffness:420, mass:0.65} + ReduceMotion
│   │   └── haptics.ts                # Light / Selection / Success / Error / Warning (Web no-op)
│   ├── domain/                       # %100 saf TypeScript (React yok, mutasyon yok)
│   │   ├── types.ts                  # v1.2 AppState / MonthData / CardItem / GoalItem uyumlu
│   │   ├── format.ts                 # tabular-nums, Unicode \u2212, %•• gizlilik maskeleme
│   │   ├── selectors.ts              # 8 saf seçici (aşağıdaki Bölüm 3)
│   │   └── validation.ts             # Kırpmasız doğrulama (Gelir kredi hariç, Kart Öde, Transfer)
│   ├── state/
│   │   ├── store.tsx                 # Context + reducer + 300ms debounced AsyncStorage
│   │   ├── undoBuffer.ts             # Bellek içi 25-adımlı UndoRingBuffer (~%96 daha küçük kayıt)
│   │   └── prefs.ts                  # Ayrı `harcama_ui_prefs_v1` (theme, privacyMode)
│   └── components/instruments/       # Tümü <300 LOC, saf Fabric <View>
│       ├── SignalDock.tsx            # 64px katı 3-sekme alt bar + 80dp NavigationRail
│       ├── SignalFab.tsx             # Bağımsız 56×56dp mekanik FAB + 350ms uzun basma menüsü
│       ├── MonolithCard.tsx          # Tier-1 Jet-Siyah / Obsidyen Monolit + stepped AmountText
│       ├── CycleStrip.tsx            # 31-gün kenarlıksız solid bloklar + Vermilion tehlike çentiği
│       ├── PaceBar.tsx               # 8px iz + 2px iğne + 1px oyuk halo + ◆ başlık
│       ├── ResolutionBox.tsx         # P1–P4 öncelik kuyruklu tek 1px kutu (+N diğer ▾)
│       ├── Keycap.tsx                # 6px Braun ET66 tuş (borderBottomWidth: 4→2, translateY: 2)
│       ├── DailyColumnChart.tsx      # Saf <View> 14G/Ay sütun grafiği + ‹ gün · tutar · Sıfırla ›
│       ├── CalendarInstrument.tsx    # Dış 1px çerçeveli Pzt–Paz + WCAG 1.4.1 şekiller
│       └── OnboardingSetup.tsx       # 3-adımlı Hızlı Başlangıç (boş durum)
```

---

## 3. Saf Seçiciler & Kapatılan `v1.2` + Denetim Hataları

```mermaid
flowchart LR
    S["AppState (harcama_budget_app_v1)"] --> D["selectDailySpendable"]
    S --> C["selectCycleSegments"]
    S --> P["selectCategoryPace"]
    S --> R["selectPriorityResolution"]
    S --> W["selectWhisperImpact"]
    P --> PRIV["Gizlilik: Kanonik Sıra + %0 + ••"]
```

| Saf Seçici | Sorumluluk & Kapatılan Hata |
|---|---|
| **`selectDailySpendable`** | `startOfDayBankBalance − committedPayments ÷ daysRemaining`. **`dailyLimit === 0` iken `spentPct: null` ve `isZeroLimit: true` döndürür** *(v1.2 `budgetUtils.ts:517` sahte `%100` hatasını kapatır!)*. |
| **`selectCycleSegments`** | `daysInCycle` adet segment (`elapsed`, `today`, `future`, `noSpend`, `hazardItems`). `privacyMode` açıkken `hazardItems: []` ve `noSpend: false` (0 sızıntı!). |
| **`selectCategoryPace`** | Önceki ay harcaması varsa `current / prevMonth` + `showTodayTick: true`; yoksa `showTodayTick: false` salt `%` pay. **`privacyMode` açıkken kanonik sabit sıra** (`Yemek → Market → Ulaşım → Alışveriş → Faturalar → Eğlence → Sağlık → Diğer`). |
| **`selectPriorityResolution`** | Tek kuyruk: **`P1`** vadesi gelen/geçen ödeme (`+N diğer ▾`) → **`P2`** günlük limit aşımı → **`P3`** düşük bakiye (`bankCards.length > 0 && liquid < threshold`) → **`P4`** `Sapma ≠ 0`. |
| **`selectWhisperImpact`** | `daysRemaining === 1` → `"Döngünün son günü"`; kredi kartı → `"Kart borcu +X ₺ (Banka değişmez)"`; banka/nakit → `"Bugün K ₺ · Yarından Y ₺/gün"`; `dateKey < latestBalanceDateKey` → `deductBalance: false` uyarısı. |
| **`selectReconciliationDrift`** | Canlı ay `Bütçe` / `Çapa` sapması; v1.2 Bug #3 (geçmiş ay kilidi) kapalıdır. |
| **`UndoRingBuffer`** | Bellek içi 25 snapshot, AsyncStorage'a **yalnızca güncel veri** (`300ms` debounce) yazılır; `quickSyncTodayBalance`, `saveCardSnapshot`, `applyAnchor` ve `deleteCreditDebtPayment` **tamamı** snapshot üretir. |

**Kapatılan Ek `v1.2` Hataları:**
- `QuickNumpadModal.tsx:140-147` (`Gelir`'de kredi kartının `Kart Dışı`'na düşmesi) → `Gelir` ve `Transfer` modlarında `kind === 'credit'` kesin dışlanır, `bankCards[0]?.id` oto-yedeği atanır.
- `QuickNumpadModal.tsx:233-279` (hata mesajlarında bakiye/limit sızıntısı) → tüm hata dizgelerinde `formatMaskedTRY(val, privacyMode)`.
- `src/app/index.tsx:750` (tek-tık `Alert.alert` tam sıfırlama) → exact **`SIFIRLA`** yazma onaylı sheet (`disabled={!matches}`).
- `src/app/index.tsx:631` (geçmiş/gelecek ayda sessiz bugüne atlama) → `"Bugüne geçildi"` toast'ı ile şeffaf geçiş.
- `reminders.tsx` (iç içe modal) → ayrı tam `modal` rotası + SDK 58 `shouldShowBanner` / `shouldShowList`.

---

## 4. Expo Router Rotaları, Jestler & Mekanik Fizik

- **Native Sheetler:** `presentation: 'formSheet'`, `sheetAllowedDetents: [0.6, 0.92]`, `sheetCornerRadius: 24`, `sheetGrabberVisible: true`, `headerShown: false`. Web'de `transparentModal` + `role="dialog"` + `Escape` tuşu (`EXPO_UNSTABLE_WEB_MODAL` SDK 58'de kaldırılmıştır).
- **RNGH v3 + Reanimated 4 Worklets:** `DailyColumnChart` tek konteynerde `usePanGesture({ activeOffsetX: [-8, 8], failOffsetY: [-10, 10] })` + `scheduleOnRN` (`react-native-worklets`, düz argüman — kaldırılan `runOnJS` yok) + `48dp` `‹ gün · tutar · Sıfırla ›` adım çubuğu (`WCAG 2.5.7`).
- **Mekanik Hareket:** `{ damping: 26, stiffness: 420, mass: 0.65 }` yüksek sönümlü yay (aşırı sekme yok!), etek sıkıştırması `100–140ms`, tümü `useReducedMotion()` ile anlık/cross-fade'e iner.
- **React Compiler Güvenliği:** Render sırasında `SharedValue.value` yazılmaz; seçiciler daima immutable (`[...arr].sort()`).

---

## 5. Faz 0–5 İnşa Programı & Doğrulama Kapıları

| Faz | Kapsam | Kabul / Doğrulama Kapısı |
|---|---|---|
| **Faz 0 — Temel & Testler** | `Harcama-UI-Beta-Signal` reposu, `app.json` (`web.output: 'single'`), `tokens.ts`, `domain/*` saf seçiciler, `UndoRingBuffer`, `prefs.ts` | `npx tsc --noEmit`, `jest` (`dailyLimit=0`, çift kayıt `Net Değer` değişmezliği, `Gelir` kart filtresi, `Privacy` kanonik sıra) |
| **Faz 1 — İskelet, Dock, FAB & Hero** | `_layout.tsx`, `SignalDock` (`64px`), `SignalFab` (`56×56dp` + uzun basma koruması), `Bugün` (`MonolithCard`, `CycleStrip`, `ResolutionBox`, `PaceBar`), `payday-slice.tsx` | Light/Dark `44/44` kontrast, `360dp` `−124.850,50 ₺` taşmasızlık, `daysRemaining=31` 7-sütun matris |
| **Faz 2 — `Braun ET66 QuickNumpad`** | `quick-entry.tsx` (4 mod: `Gider · Gelir · Kart Öde · Transfer`, `Tamamını Öde`, `Bakiyeden düş`, kırpmasız doğrulama, *Gece Kaygısı* fısıltısı) | `<667pt` kaydırmasız sığma, `48dp` tuşlar, `daysRemaining=1` & kredi kartı fısıltısı testi |
| **Faz 3 — `Akış` & `Bakiye`** | `flow.tsx` (`Takvim` 0-tekrar + canlı arama + `Bakiye (N)`, `Planlı` `Çekildi/Yattı` + `Sürdür` + `Süresi Bitenler`, `Analiz` `DailyColumnChart`), `reminders.tsx`, `balance-reconcile.tsx` | `selDay` çift gösterim `0`, `0` sonuçta `Filtreleri Temizle`, RNGH v3 çubuk seçimi |
| **Faz 4 — `Cüzdan` & Çift Kayıt** | `wallet.tsx` (`Net Değer` monoliti, `Hesaplar` + `account-statement.tsx` `2×2`/taksit/`creditPayments`, `Birikim` çift kayıt + `%100`) | `Kumbara`/`Hedef` `+500` sonrası `Net Değer` değişimi `=== 0 ₺`, `0 ₺` borçta `Borç Öde` disabled |
| **Faz 5 — 11 Durum, A11y & Çıkış** | `OnboardingSetup` (3 adım), typed `SIFIRLA`, `fontScale 1.35×`, `medium/expanded` 2-pane, Web `:focus-visible`, Gizlilik 0-sızıntı denetimi | `npx expo lint`, `npx tsc --noEmit`, `npx expo-doctor`, Android/iOS/Web cihaz smoke test |
