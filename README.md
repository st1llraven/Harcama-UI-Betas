# Harcama — UI Beta Arşivi (`Beta 1` · `Beta 2` · `Beta 3`)

Bu depo, [st1llraven/Harcama](https://github.com/st1llraven/Harcama) (`v1.2`) üretim uygulamasından **tamamen ayrı** tutulan üç farklı arayüz ve tasarım sistemi adayını içerir. Üretim deposuna hiçbir değişiklik uygulanmamıştır.

## Beta Karşılaştırma Özeti

| Özellik | Beta 1 (*Yol B+*) | Beta 2 (*Ambient Horizon*) | Beta 3 (*Sinyal Enstrüman*) |
|---|---|---|---|
| **Görsel Kimlik** | Yumuşak kartlı iOS fintech Bento | Kartsız, kesintisiz editöryal İsviçre defter | Neo-Swiss × Braun `ET66` × Florin mekanik cep enstrümanı |
| **Cam / SVG Bağımlılığı** | Liquid Glass + `expo-blur` | Layer 2 cam bar + `react-native-svg` | **Sıfır cam, sıfır SVG** — `%100` saf Fabric `<View>` |
| **Ek Native Paket** | Blur / Glass / Gradient | `react-native-svg` + Blur/Glass | **`0` yeni native paket** |
| **Hero Metaforu** | Yuvarlatılmış günlük limit kartı | Canlı eğri `Ambient Horizon` | Jet-Siyah Monolit + 31-gün çentikli şerit → Polarite Maaş Dilimi Lensi |
| **Alt Bar & FAB** | Yüzen cam bar + FAB | Yüzen `56px` cam bar + `56×56` FAB | Katı `64px` 3-sekme dock + bağımsız `56×56dp` Sinyal Sarı mekanik FAB |
| **Renk Paleti** | Nötr + Kobalt/Zümrüt | Sıcak Kağıt / Kömür (`%95` monokrom) | Kemik / Obsidyen + Sinyal Sarı (`#F5E642`) / Sıcak Okra (`#E8CE30`) |
| **WCAG 2.2 AA & Denetim** | De-cluttered `D1–D10` | 6 sistem `≥9.2/10`, Nielsen `9.15/10` | 6 sistem `9.43/10`, Nielsen `9.44/10`, **`44/44` kontrast PASS** |

---

## Klasör Yapısı ve Bağlantılar

### Ortak Araştırma Raporları (`research/`)
- [ui_design_research_report.md](research/ui_design_research_report.md) — 6 şirket tasarım sistemi (Apple HIG, M3, Fluent 2, Carbon, Atlassian, Ant Design) ve finansal UI analizi.
- [ui_benchmark_and_direction_report.md](research/ui_benchmark_and_direction_report.md) — Dribbble / fintech kıyaslamaları ve yön seçimi raporu.

### Beta 1 — Kartlı `Yol B+` (`beta-1/`)
- [design.md](beta-1/design.md) — Sadeleştirilmiş `Yol B+` tasarım spesifikasyonu (`D1–D10`).
- [harcama_beta_demo.html](beta-1/harcama_beta_demo.html) — Etkileşimli HTML önizleme.

### Beta 2 — Kartsız `Ambient Horizon & Continuous Swiss Ledger` (`beta-2/`)
- [design_beta2_cardless.md](beta-2/design_beta2_cardless.md) — Master tasarım sistemi (`Beta 2 v2.1`).
- [beta2_audit_and_compliance_report.md](beta-2/beta2_audit_and_compliance_report.md) — 6 kılavuz, WCAG 2.2 AA, 34 UI kusuru ve UX denetim raporu.
- [beta2_implementation_program.md](beta-2/beta2_implementation_program.md) — Expo SDK 58 teknik uygulama programı (Faz 0–5).
- [harcama_beta2_cardless_demo.html](beta-2/harcama_beta2_cardless_demo.html) — Denetlenmiş etkileşimli HTML önizleme (`v2.1`).

### Beta 3 — Mekanik `Sinyal Enstrüman` (`beta-3/`)
- [design_beta3_signal.md](beta-3/design_beta3_signal.md) — Master tasarım sistemi (`Beta 3 v3.1`).
- [beta3_research_and_audit_report.md](beta-3/beta3_research_and_audit_report.md) — Florin otopsisi, 10 Dribbble/endüstriyel referans, karar gerekçesi, 6 kılavuz, WCAG AA ve Nielsen UX raporu.
- [beta3_implementation_program.md](beta-3/beta3_implementation_program.md) — Sıfır-yeni-paket Expo SDK 58 teknik uygulama programı (Faz 0–5).
- [harcama_beta3_signal_demo.html](beta-3/harcama_beta3_signal_demo.html) — Denetlenmiş etkileşimli HTML önizleme (`v3.1`).

---

## Etkileşimli Demoları Önizleme

Tüm `.html` demoları tek dosya hâlindedir; herhangi bir derleme veya yerel sunucu gerekmez:
1. İlgili dosyayı indirin (ör. `beta-3/harcama_beta3_signal_demo.html`).
2. Modern herhangi bir tarayıcıda doğrudan açın (`Açık/Koyu` tema, `0₺ Gün`, `İlk Kurulum`, `Gizlilik` ve `+` uzun basma kısayolları üst çubuktan ve telefon çerçevesinden canlı denenebilir).
