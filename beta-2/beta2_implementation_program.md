# Harcama Beta 2 — Mühendislik Mimarisi & Faz 0–5 Uygulama Programı

> **Hedef Repo:** `Harcama-UI-Beta-Editorial` (İzole CNG projesi; [Harcama](https://github.com/st1llraven/Harcama) `v1.2` deposuna dokunulmaz).  
> **Eşleşen Tasarım Sistemi:** [design_beta2_cardless.md](design_beta2_cardless.md) · **Denetim Kaydı:** [beta2_audit_and_compliance_report.md](beta2_audit_and_compliance_report.md)  
> **Doğrulanmış Yığın:** Expo SDK `~58.1.1` · React `19.3.0` · React Native `0.88.1` · `typedRoutes: true` · `reactCompiler: true` · Hermes / New Architecture.

---

## 1. Doğrulanmış Expo SDK 58 / RN 0.88 Yığını & `app.json` (CNG)

### 1.1 Paket Fark Tablosu ([package.json](https://github.com/st1llraven/Harcama/blob/main/package.json) Denetimi)

| Paket | `v1.2` Durumu | `Beta 2` Kararı | Doğrulanmış SDK 58 Notu |
|---|---|---|---|
| `expo` / `react` / `react-native` | `58.1.1` / `19.3.0` / `0.88.1` | Koru | `reactCompiler: true` SDK 54+'da `babel-preset-expo` ile otomatik |
| `expo-router` | `58.0.34` | Koru | SDK 58'de `EXPO_UNSTABLE_WEB_MODAL` kaldırıldı → `transparentModal` Web |
| `expo-glass-effect` | `58.0.6` | Koru | `isLiquidGlassAvailable() && isGlassEffectAPIAvailable()` çift guard! |
| `expo-blur` | `58.0.6` | Koru (`--fix` → `~58.0.7`) | **Android zorunlu `<BlurTargetView>` + `blurTarget` ref** |
| `react-native-reanimated` / `worklets` | `4.7.1` / `0.13.0` | Koru | `runOnJS` yerine **`scheduleOnRN`** (`react-native-worklets`, düz argüman) |
| `react-native-gesture-handler` | `3.3.0` | Koru | **RNGH v3 hook API**: `usePanGesture`, `useLongPressGesture` (`onActivate`/`onDeactivate`) |
| `react-native-screens` / `safe-area-context` | `4.30.1` / `~5.11.1` | Koru | `formSheet` sayısal detents (`≤3` Android) |
| `@react-native-async-storage/async-storage` | `2.2.0` | Koru | `harcama_budget_app_v1` + ayrı `harcama_ui_prefs_v1` |
| `expo-notifications` | `58.1.11` | Koru | `shouldShowAlert` deprecated → **`shouldShowBanner` & `shouldShowList`** |
| **`expo-haptics`** | *Yok* | **Ekle (`npx expo install expo-haptics`)** | Expo Go uyumlu, `src/ui/haptics.ts` Web no-op |
| **`react-native-svg`** | *Yok* | **Ekle (`npx expo install react-native-svg`)** | Expo Go + Web uyumlu, Skia gerekmez |
| **`jest-expo`, `jest`, `@types/jest`** | *Yok* | **Ekle (`--dev`)** | Saf seçici, mutasyon ve JSON uyumluluk testleri |
| `eslint-config-expo` | `npx expo lint` | Yapılandır | React Compiler kuralları gömülü; `max-lines: 400` + `no-restricted-imports` |
| `@expo/ui`, `expo-linear-gradient`, `expo-image`, `expo-symbols`, `expo-web-browser` | Kullanılmıyor | **Kaldır** | `HorizonChart` SVG `<LinearGradient>` kullanır |

### 1.2 `app.json` (Yan Yana Kurulum — `ios/` veya `android/` Klasörü Yok!)

```json
{
  "expo": {
    "name": "Harcama Beta 2",
    "slug": "harcama-beta-2",
    "version": "2.0.0-beta.2",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "scheme": "harcamabeta2",
    "userInterfaceStyle": "automatic",
    "ios": {
      "bundleIdentifier": "com.arday.harcama.beta2",
      "infoPlist": { "ITSAppUsesNonExemptEncryption": false }
    },
    "android": {
      "package": "com.arday.harcama.beta2",
      "adaptiveIcon": {
        "backgroundColor": "#FAF8F4",
        "foregroundImage": "./assets/images/android-icon-foreground.png",
        "backgroundImage": "./assets/images/android-icon-background.png",
        "monochromeImage": "./assets/images/android-icon-monochrome.png"
      },
      "predictiveBackGestureEnabled": false
    },
    "web": { "output": "single", "favicon": "./assets/images/favicon.png" },
    "plugins": [
      "expo-router",
      "expo-notifications",
      ["expo-splash-screen", { "backgroundColor": "#FAF8F4", "image": "./assets/images/splash-icon.png", "imageWidth": 76, "dark": { "backgroundColor": "#10100F" } }]
    ],
    "experiments": { "typedRoutes": true, "reactCompiler": true }
  }
}
```
*Neden `"web.output": "single"`?* Harcama `%100` yerel/çevrimdışı (`AsyncStorage`) çalışır; `"single"` SSR hydration uyumsuzluklarını tamamen önler.

---

## 2. Modüler Hedef Dosya Ağacı (`< 400 LOC` ESLint Tavanı)

`v1.2`'deki 5 monolit (`21.049` satır) yerine her dosyası `< 400` satır olan modüler mimari:

```mermaid
flowchart TD
    Root["src/app/_layout.tsx (GestureHandlerRootView + Theme + BudgetProvider + Root Stack)"]
    Tabs["(tabs)/_layout.tsx (BlurTargetView + FloatingTabBar + UndoToast)"]
    Root --> Tabs
    Tabs --> T1["index.tsx — Bugün"]
    Tabs --> T2["flow.tsx — Akış"]
    Tabs --> T3["wallet.tsx — Cüzdan (Hesaplar | Birikim)"]
    Root --> M1["quick-entry.tsx (formSheet: 4-Mod + Edit)"]
    Root --> M2["subscription-form.tsx (formSheet)"]
    Root --> M3["balance-reconcile.tsx (formSheet)"]
    Root --> M4["card-form.tsx (formSheet: Kart/Nakit/Taksit)"]
    Root --> M5["goal-form.tsx (formSheet: Kumbara/Hedef)"]
    Root --> M6["expense-detail.tsx & category-detail.tsx"]
    Root --> M7["reminders.tsx & settings.tsx (modal, 0 iç içe)"]
    Root --> M8["history.tsx (formSheet: 25-Adım Undo & Bakiye)"]
```

```text
src/
├── global.css                         # Web font + :focus-visible temel stili
├── types/
│   ├── budget.ts                      # %100 korunan v1.2 AppState şeması
│   └── ui.ts                          # Tipli route param parser'ları & UI enum'ları
├── theme/
│   ├── tokens.ts                      # Doğrulanmış Warm Paper & Charcoal Ink tokenları (border.control, bg.sheet, State Layers, High Contrast)
│   ├── typography.ts                  # Plus Jakarta Sans Android/Web çözücü + tr-TR uppercase helper
│   └── ThemeProvider.tsx              # themeMode + AccessibilityInfo (reduceTransparency/Motion, highContrast)
├── utils/
│   ├── dateUtils.ts · format.ts · durationUtils.ts · cardMath.ts · confirm.ts · notificationUtils.ts
├── storage/
│   ├── budgetStorage.ts               # harcama_budget_app_v1 hydration/normalizasyon (history strip)
│   ├── persistenceQueue.ts            # 300ms debounce + AppState background / web pagehide flush
│   ├── uiPrefsStorage.ts              # harcama_ui_prefs_v1 (privacyMode, horizonMode, horizonRange)
│   └── demoData.ts                    # __DEV__ gerçekçi TR demo verisi
├── state/
│   ├── undoBuffer.ts                  # Bellek içi 25-adımlı UndoRingBuffer (structuredClone)
│   ├── BudgetProvider.tsx · useBudget.ts
│   ├── mutations/                     # expense · recurring · card · balance · savings
│   └── selectors/                     # dailyBudget · pace · feed · category · wallet
├── ui/
│   ├── haptics.ts · BlurTargetContext.tsx · Canvas.tsx · WashBand.tsx · Hairline.tsx
│   ├── AmountText.tsx · LedgerRow.tsx · UnderlineRail.tsx · Buttons.tsx · ProgressRule.tsx
│   ├── GlassChrome.tsx · TopBar.tsx · FloatingTabBar.tsx · HorizonChart.tsx
│   ├── UndoToast.tsx · SheetFrame.native.tsx · SheetFrame.web.tsx · DestructiveConfirmSheet.tsx
│   └── RollingAmountText.tsx          # Faz 5 opsiyonel odometer (useReducedMotion saygılı)
├── features/
│   ├── today/                         # HeroHorizonSection · LowBalanceBand · TodayLedgerSection · CategoriesSection · OnboardingEmptyState · StreakInfoSheet
│   ├── flow/                          # FlowCalendarBand · FlowMovesList · FlowRecurringSection · FlowBalanceSection
│   ├── wallet/                        # WalletWealthHero · WalletAllStatement · AccountStatementView · SavingsStatementView
│   ├── quick-entry/                   # NumpadKeypad · QuickEntryControls · QuickEntryImpactSlot
│   └── reminders/                     # SubscriptionRulesList · CustomReminderEditor (satır içi değişim, 0 iç içe modal!)
└── app/                               # Yukarıdaki Mermaid ağacı (10 modal/formSheet + 3 tab)
```

---

## 3. Veri Güvenliği, 8 Saf Seçici, Undo Ring Buffer & 8 `v1.2` Hata Çözümü

### 3.1 `%100` `harcama_budget_app_v1` Geriye Dönük Uyumluluk
- **`MonthData.schoolMealDays`:** Yükleme ve dışa aktarımda birebir korunur.
- **Tek-girişli eski `DailyExpenseEntry`:** `items[]` içine normalize edilir; kayıtta toplam alanlar da senkron yazılır.
- **`selectedSubscriptionIds` & `CustomReminder.hour/minute`:** Okumada eski alanlara fallback, yazmada hem yeni hem eski alan doldurulur.
- **`SavingsLog.accountId` & `cardId`:** Her iki alan da yazılır (`banka` veya `null` = `Kart Dışı`).
- **Ayrı UI tercih anahtarı:** `privacyMode`, `horizonMode`, `horizonRange` **`harcama_ui_prefs_v1`** içinde saklanır → dışa aktarılan JSON `v1.2` ile %100 uyumludur.

### 3.2 8 Saf Türetilmiş Seçici (`(state, ...args) => Result`, Deterministik `now: Date`)
1. **`selectDailyBudgetSnapshot`:** `Bugün`, `HorizonChart`, `Akış` takvimi, `quick-entry` canlı etki ve `dailyLimitSnapshots` için **tek kaynak** *(Hata #1 kapatılır!)*. Ayrı ayrı `mode: 'live' | 'past' | 'future'`, `dailyLimit`, `remainingToday`, `spentPct` (**kısıtsız**!), `isZeroLimit`, `waterfall.committedItems`, `streaks` üretir.
2. **`selectNetWorth`:** `liquid`, `bankBalance`, `cashBalance`, `creditDebt`, `availableCreditLimit`, `totalSavings`, `netWorth`, `isLowBalance`.
3. **`selectCyclePace`:** `14d` / `month` için her gün `spent`, `dayLimit`, `cumulativeSpent`, `idealCumulative`, `paceDelta`, `isOverPace`, `isNoSpend`, `isUnderLimit`, `isOverLimit`.
4. **`selectFrequentTemplates`:** Son 60 gün `dailyExpenses` kayıtlarından gerçek frekans+güncellik sıralı ilk `3` şablon (yoksa `[]`).
5. **`selectTodayAgenda`:** Bugünkü harcamalar + vadesi bugün/gecikmiş abonelikler (`isOverdue`) + `trackOnCalendar` anımsatıcılar (`reminderLogs`).
6. **`selectMonthFeed`:** `dailyExpenses` + `creditPayments` birleşimi, `.toLocaleLowerCase('tr-TR')` arama, tarih gruplama, `excludeDateKey` (`Akış` **0-dup**!).
7. **`selectCategoryBreakdownWithMoM`:** Tüm 8 kategori + önceki ay `momDeltaPct` (`totalSpent > 0` koruyuculu, `0/0 = NaN` yok!).
8. **`selectReconciliationDrift`:** **Daima canlı aya (`getCurrentMonthKey()`) kilitli** *(Hata #3 kapatılır!)* — `budgetDeviation`, `anchorDeviation`, `recordedBalanceList`.

### 3.3 Bellek İçi 25-Adım Undo (`UndoRingBuffer`) & 8 `v1.2` Hata Haritası
- **`UndoRingBuffer`:** `history` dizisini AsyncStorage'dan çıkarır (~`%96` daha küçük JSON!), `structuredClone` ile 25 adım bellek içi tutar, **`history.tsx`** üzerinden herhangi bir adıma geri dönüş sağlar; `persistenceQueue.ts` `300ms` debounce + `AppState background/inactive` & Web `pagehide` anında senkron yazar.
- **Kapatılan 8 `v1.2` Hatası:**
  1. Çelişen `"Günlük Limit"` ([`OverviewTab.tsx`](https://github.com/st1llraven/Harcama/blob/main/src/components/OverviewTab.tsx#L232) vs [`ExpensesTab.tsx`](https://github.com/st1llraven/Harcama/blob/main/src/components/ExpensesTab.tsx#L215)) → `selectDailyBudgetSnapshot()`.
  2. [`QuickNumpadModal.tsx#L502`](https://github.com/st1llraven/Harcama/blob/main/src/components/QuickNumpadModal.tsx#L502) Gelir modunda `"Düşülecek"` → mod-duyarlı `QuickEntryImpactSlot`.
  3. [`CardsTab.tsx#L170`](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx#L170) geçmiş ay `Sapma` kilitlenmesi & eksik kredi borcu → canlı aya kilitli `wallet.tsx` + `balance-reconcile.tsx`.
  4. 3 katmanlı iç içe `<AppModal>` ([`RemindersSection.tsx#L608`](https://github.com/st1llraven/Harcama/blob/main/src/components/RemindersSection.tsx#L608)) → bağımsız `reminders.tsx` + satır içi editor değişimi.
  5. Gizlilik sızıntıları ([`CardsTab.tsx#L1572`](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx#L1572), [`#L1731`](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx#L1731)) → zorunlu `<AmountText>` + ESLint `no-restricted-imports`.
  6. Ölü loading modal ([`src/app/index.tsx#L2824`](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx#L2824)) & kullanılmayan `src/constants/theme.ts` → temiz repoda yok.
  7. Kök yatay `ScrollView` pager jest savaşı ([`index.tsx#L2954`](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx#L2954)) → gerçek `expo-router` `<Tabs>`.
  8. ASCII `-` tire ([`budgetUtils.ts#L151`](https://github.com/st1llraven/Harcama/blob/main/src/utils/budgetUtils.ts#L151)) → Unicode `−` (`\u2212`) + `parseAmount` çift karakter desteği.

---

## 4. Çekirdek Kartsız Bileşen Kontratları (Denetim Sonrası Uzlaştırılmış API)

- **`AmountText`:** `variant: 'hero'|'statement'|'row'|'sub'|'caption'`, `signed`, `forceDecimals`, `splitScale` (`%55` kuruş/`₺`, **`text.secondary`**, sıfır `opacity: 0.5`), `44/38/32pt` basamaklama, `•••• ₺` (`"Tutar gizli"`).
- **`LedgerRow`:** `minHeight: 56`, `padding: 12px 20px`, `leading` (`16px` monokrom ikon veya `null`), `trailing` (maks 1 öğe), `chevron?: boolean`, `compoundActions?: AccessibilityActionInfo[]` (iç butonların VoiceOver'da yutulmasını önler!).
- **`UnderlineRail`:** `minHeight: 44/48`, `2px` mutlak alt çizgi (sıfır negatif margin), `tablist`/`tab`/`selected`, opsiyonel `scrollable` (`maxWidth: 128dp` + fade).
- **`InkButton` / `OutlineButton`:** `minHeight: 44/48` (`sm` + `hitSlop`), `border.control` (`≥3.12:1`), `8px` veya `999px`, gerçek `disabled` (`bg.disabled` + `text.disabled` `5.05:1`), `pressed` zemin tonu (sıfır `opacity: 0.75`).
- **`GlassChrome`:** `__DEV__` `≤2` eşzamanlı sayaç, `bg.glass` (`0.88`/`0.86`), iOS 26 çift guard + `colorScheme` + iOS 26.1 opacity fix, Android `<BlurTargetView>`.
- **`FloatingTabBar`:** `56px` kapsül (`48px` sekmeler) + `56×56` monokrom `+` FAB (`useLongPressGesture` + `accessibilityActions` 4 kısayol; `Harcamadım` `spentToday > 0` ise uyarı/disable!).
- **`HorizonChart`:** `react-native-svg` (`useId()` gradient ID, `onLayout` genişlik, `Math.max(1, maxY)`), `Tempo`/`Günlük` eksen senkronlu, **tek-dokunuş sabitleme** + `‹ 24 Ara · −610 ₺ · Sıfırla ›` adım çubuğu, `role="slider"` / `adjustable`, `svg.refLine @ 0.80`, gizlilikte düz maskeli çizgi.
- **`ProgressRule`:** `3px` (kategori/kredi) / `4px` (`%25/50/75` çentikli hedef) + zorunlu `%` etiketi + `bg.track`.
- **`UndoToast`:** `role="status"`, `aria-live="polite"`, `minHeight: 48`, `6000ms` (veya hover/focus duraklatma), tüm mutasyonlarda zorunlu tetikleme.

---

## 5. 10 Native `expo-router` Rotası & Tipli Parametreler

| Rota | Sunum (`iOS / Android / Web`) | Detents | Tipli Parametreler & Sorumluluk |
|---|---|---|---|
| `(tabs)/index.tsx` | Tab `/` | — | `Bugün`: Hero+Horizon, Alt Limit bandı, Onboarding, `TodayLedger`, `Categories` |
| `(tabs)/flow.tsx` | Tab `/flow` | — | `Akış`: `{ view?, monthKey?, dateKey? }` |
| `(tabs)/wallet.tsx` | Tab `/wallet` | — | `Cüzdan`: `{ section?: 'accounts' \| 'savings', accountId? }` *(canlı aya kilitli)* |
| `quick-entry.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.84, 0.95]` | `{ mode?, editType?, itemId?, dateKey?, cardId?, toCardId?, creditCardId?, category? }` |
| `subscription-form.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.78, 0.92]` | `{ subscriptionId?, monthKey? }` |
| `balance-reconcile.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.74, 0.92]` | `{ dateKey?, tab?: 'reconcile' \| 'drift' }` |
| `card-form.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.78, 0.94]` | `{ mode: 'card' \| 'cash' \| 'installment', cardId?, kind?, installmentId? }` |
| `goal-form.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.68, 0.90]` | `{ mode: 'kumbara' \| 'goal' \| 'fund-goal', goalId?, action? }` |
| `expense-detail.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.50, 0.68]` | `{ kind: 'expense' \| 'credit-payment', dateKey, itemId }` |
| `category-detail.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.70, 0.92]` | `{ category, monthKey }` |
| `reminders.tsx` | `modal` / `modal` / `transparentModal` | Tam modal | `{ editReminderId? }` *(satır içi editor — 0 iç içe modal!)* |
| `settings.tsx` | `modal` / `modal` / `transparentModal` | Tam modal | Tema, Maaş Günü, Alt Limit, `autoCountPastNoSpendDays`, JSON yedek/içe aktar, `SIFIRLA` |
| `history.tsx` | `formSheet` / `formSheet` / `transparentModal` | `[0.72, 0.92]` | `{ tab?: 'undo' \| 'balances' }` *(çok adımlı geri alma + bakiye arşivi)* |

---

## 6. Adım Adım Faz 0 → Faz 5 Uygulama Programı

### Faz 0 — İzole Repo, Paketler & Kalite Kapısı
- **WP-0.1:** Ayrı `Harcama-UI-Beta-Editorial` reposunu aç; `assets/`, `tsconfig.json`, `eas.json`, `budget.ts`, `budgetStorage.ts`, `demoData.ts`, `notificationUtils.ts` kopyala; Beta 2 `app.json` uygula.
- **WP-0.2:** `npx expo install expo-haptics react-native-svg` · `npx expo install jest-expo jest @types/jest --dev` · 5 ölü paketi temizle · `npx expo install --fix` · `npx expo lint` (`max-lines: 400`, `no-restricted-imports`).
- **WP-0.3:** `GestureHandlerRootView` + `SplashScreen.preventAutoHideAsync()` iskeleti.
- **Çıkış Kapısı:** `npx expo-doctor && npx tsc --noEmit && npx expo lint && npx jest --passWithNoTests` = **0 hata**.

### Faz 1 — Tokenlar, Storage Güvenliği, Mutasyonlar & Saf Seçiciler
- **WP-1.1:** `tokens.ts`, `typography.ts`, `ThemeProvider.tsx` (`AccessibilityInfo` dinleyicileri).
- **WP-1.2:** `dateUtils`, `format` (Unicode `−`, akıllı `,00`), `durationUtils`, `cardMath`, `confirm`, `notificationUtils` (`shouldShowBanner/List`).
- **WP-1.3:** `undoBuffer.ts` (25 adım, bellek içi), `persistenceQueue.ts` (300ms + flush), `uiPrefsStorage.ts`, `src/state/mutations/*`.
- **WP-1.4:** 8 saf seçici + `BudgetProvider.tsx` (kök bildirim senkronu + `dailyLimitSnapshots` otomatik kilitleme).
- **WP-1.5:** Unit test paketi (`format.test.ts`, `storageCompat.test.ts`, `selectors.test.ts`, `undoBuffer.test.ts`, `mutations.test.ts`).
- **Çıkış Kapısı:** `npx jest` >%90 kapsama (`src/state/` & `src/storage/`), `tsc` & `lint` temiz.

### Faz 2 — Kartsız `src/ui/` Primitifleri & 3-Sekme Kabuğu
- **WP-2.1:** `haptics`, `Canvas`, `WashBand`, `Hairline`, `AmountText`, `LedgerRow`, `UnderlineRail`, `Buttons`, `ProgressRule`, `TopBar`, `DestructiveConfirmSheet`.
- **WP-2.2:** `BlurTargetContext`, `GlassChrome` (5 platform + `≤2` guard), `UndoToast`, `SheetFrame.native/web.tsx`.
- **WP-2.3:** `_layout.tsx` (`unstable_settings.anchor = '(tabs)'`) + `(tabs)/_layout.tsx` (`BlurTargetView` + `FloatingTabBar` + `UndoToast`).
- **WP-2.4:** `HorizonChart.tsx` (`usePanGesture` + `scheduleOnRN` + sticky single-tap + `adjustable` + adım çubuğu).
- **Çıkış Kapısı:** `AmountText` gizlilik & `GlassChrome ≤2` testleri yeşil; iOS/Android/Web jest çakışması `0`.

### Faz 3 — `Bugün` Sekmesi & 5-Bantlı `quick-entry.tsx`
- **WP-3.1:** `quick-entry.tsx` (4 mod, şablon, gece kaygısı fısıltısı, çift hesaplı `Kart Öde`, `Gelir` kredi filtresi, `Dün` + dürüst geçmiş tarih, satır içi hata doğrulama, **Edit modu**).
- **WP-3.2:** `HeroHorizonSection` (senkron Tempo/Günlük + birebir doğru fiş), `LowBalanceBand`, `TodayLedgerSection`, `CategoriesSection`, `OnboardingEmptyState`, `StreakInfoSheet`.
- **WP-3.3:** `expense-detail.tsx` & `category-detail.tsx` (MoM delta).
- **Çıkış Kapısı:** Hata #1/#2/#5/#7/#8 kapalı; `Bugün` krom kelime `≤30`; `tsc`, `lint`, `jest` temiz.

### Faz 4 — `Akış`, `Cüzdan` & Tüm Kalan Native Rotalar
- **WP-4.1:** `flow.tsx` (0-dup `bg.wash` Odak Bandı, `▲/◆/•` takvim, geçmiş/gelecek ay bantları, yatay `7G` ticker, tam Türkçe `Çekildi`/`Yattı`, `Sürdür`) + `subscription-form.tsx`.
- **WP-4.2:** `wallet.tsx` (`Likidite̲ Net Değer`, sabit `Hesaplar̲ Birikim`, `AccountStatementView` `2×2` ızgara + `creditPayments`, çift kayıtlı `Birikim` + `savingsLogs`, pasif Nakit).
- **WP-4.3:** `balance-reconcile.tsx` (Hata #3 + Undo fix), `card-form.tsx`, `goal-form.tsx`, `reminders.tsx` (Hata #4), `settings.tsx` (yıkıcı `SIFIRLA`), `history.tsx` (çok adımlı geri al).
- **Çıkış Kapısı:** 10/10 sıfır fonksiyon kaybı + tüm dosyalar `<400 LOC` + tüm 8 `v1.2` hatası kapalı.

### Faz 5 — Responsive `2-Pane`, Duyusal Cila & Yayın QA
- **WP-5.1:** `≥840dp` sol `72px` `NavigationRail` + `1px` dikey ayrımlı `2-Pane` Web/tablet düzeni.
- **WP-5.2:** `RollingAmountText.tsx` odometer (`useReducedMotion()` kapalı), `What-If` maaş günü önizleme.
- **WP-5.3:** Tam QA matrisi (iOS 26+, iOS 16–25, Android 31+ `BlurTargetView`, `<360dp` `124.850,50 ₺`, Web `Escape`+`:focus-visible`, VoiceOver/TalkBack, Dynamic Type `XL`, Reduce Motion/Transparency, High Contrast, gerçek `v1.2` JSON import→export turu).
- **WP-5.4:** `npx eas-cli@latest build --profile preview --platform all` yan yana kurulum.

---

## 7. İlk 10 Expo SDK 58 Mühendislik Tuzağı & Önlemleri
1. **React Compiler Saflığı:** Seçiciler girdi dizilerini `.sort()` ile mutasyona uğratmaz; `SharedValue.value` render'da yazılmaz.
2. **Reanimated 4 `runOnJS` Kalktı:** Daima `import { scheduleOnRN } from 'react-native-worklets'` (düz argüman) ve yalnızca gün indeksi değişince çağır.
3. **RNGH v3 `usePanGesture` vs `ScrollView`:** `activeOffsetX: [-8, 8]`, `failOffsetY: [-10, 10]`, Web'de `touchAction: 'pan-y'`.
4. **Android `expo-blur` `<BlurTargetView>`:** `(tabs)` içeriği tek `BlurTargetView` içinde, `FloatingTabBar`/`UndoToast` sibling olarak sonra çizilir + `overflow: 'hidden'`.
5. **iOS 26 `GlassView` Çökme & 26.1 Opaklık:** Çift API guard + `!reduceTransparency` + `colorScheme` + `opacity <= 0.02` anında `glassEffectStyle: 'none'`.
6. **`formSheet` Çapraz Platform:** `≤2` sayısal detent, `headerShown: false`, Web'de `transparentModal` + `SheetFrame.web.tsx` (`Escape` + `role="dialog"`).
7. **`react-native-svg` Başlangıç Boyutu & Gradient ID:** `onLayout` genişlik (seed `windowWidth`) + `useId()` benzersiz gradient ID.
8. **Android `Plus Jakarta Sans` Ağırlık Sıfırlaması:** Native'de `fontWeight` prop'u gönderme, yalnız ağırlık dosyasını seç + `includeFontPadding: false`.
9. **`expo-notifications` Dinleyici Sızıntısı:** `shouldShowBanner/List`; listener kök `BudgetProvider` `useEffect` içinde temizlenir.
10. **Gizlilik Sızıntısı & Arka Plan Veri Kaybı:** ESLint `no-restricted-imports` + `privacyMode` `harcama_ui_prefs_v1` + `AppState`/`pagehide` senkron `flushNow()`.
