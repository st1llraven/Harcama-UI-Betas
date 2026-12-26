# Harcama UI Beta — Tasarım Sistemleri, Fintech UI Ekosistemi ve Kod Tabanı Denetim Raporu

> **Amaç ve Kapsam**: Bu rapor, mevcut **Harcama v1.2** sürümüne hiçbir kod değişikliği uygulamadan, ayrı hazırlanacak **UI Beta (`v2.0-beta`)** sürümü için tasarım ilkelerini, materyal ve renk mimarisini, bilgi mimarisi kararlarını ve teknik standartları kanıta dayalı olarak ortaya koyar. Tüm spesifikasyonlar bu raporun eşlikçisi olan [design.md](../beta-1/design.md) taslağında toplanmıştır.

---

## 1. Yönetici Özeti ve Stratejik Sentez

Harcama, Türkiye'deki bireysel finans alışkanlıklarına özel geliştirilmiş, **19.465 satırlık** zengin bir Expo / React Native uygulamasıdır. Mevcut teknik yığın oldukça güncel ve güçlüdür:

- **Çekirdek**: `expo ~58.1.1`, `react 19.3.0`, `react-native 0.88.1`, `expo-router ~58.0.34`, `typescript ~6.0.3` ([package.json](https://github.com/st1llraven/Harcama/blob/main/package.json#L5-L39))
- **Derleyici ve Deneyler**: `typedRoutes: true`, `reactCompiler: true` ([app.json](https://github.com/st1llraven/Harcama/blob/main/app.json#L46-L49))
- **Görsel & Etkileşim Paketleri**: `expo-glass-effect ~58.0.6`, `expo-blur ~58.0.6`, `expo-linear-gradient ~58.0.4`, `react-native-reanimated 4.7.1`, `react-native-gesture-handler ~3.3.0`, `expo-symbols ~58.0.5`, `@expo/ui ~58.1.0`, `@expo-google-fonts/plus-jakarta-sans ^0.4.2`

Bu altyapının sunduğu **fonksiyonel derinlik** (maaş/döngü gününe göre dinamik günlük harcanabilir limit, banka + kredi kartı + taksit + isteğe bağlı elden nakit cüzdanı, sapma/mutabakat sistemi, takvim ve "Harcamadım" günü alışkanlığı, mühletli düzenli gelir/abonelik, kumbara + hedefler, çoklu saatli anımsatıcılar, 25 adımlı Geri Al, Gizlilik Modu ve JSON yedekleme) sıradan bir harcama takip uygulamasının çok ötesindedir.

### Ana Tasarım Kararı: "Sakin Hassasiyet + Seçici Liquid Glass"

Altı küresel tasarım sistemi (Apple HIG, Material 3 & Expressive, Fluent 2, Carbon, Atlassian, Ant Design), Dribbble/Mobbin güncel kalıpları ve önde gelen finansal ürünler (Copilot Money, Monarch Money, Revolut, Wise, Mercury, Ramp, Apple Wallet, Monobank) incelendikten sonra Harcama UI Beta için seçilen yön:

> **Calm Precision with Selective Liquid Glass (Sakin Hassasiyet + Seçici Liquid Glass)**

**Neden bu yaklaşım?**
1. **İçerik Katmanı (Kartlar, Listeler, Grafikler, Formlar)** tamamen **opak, yüksek kontrastlı ve sakin** yüzeylerden oluşur. Kullanıcı parası ve borcuyla ilgilenirken arka plandan sızan bulanık gradyanlar değil, kristal netliğinde `tabular-nums` rakamlar görür (Copilot Money + Apple HIG katman kuralı + HorizonX 2026 Dark Mode kuralları).
2. **Kontrol ve Navigasyon Katmanı (Yüzen Tab Bar, Geri Al Toast'u, Scroll-Edge Başlık Hapları)** ise `expo-glass-effect` ile **gerçek Liquid Glass** kullanır. Böylece iOS 26+ cihazlarda modern ve akıcı yerel hissi korur, Android'de ise aynı anda en fazla 2 blur yüzeyiyle yüksek FPS sağlar.
3. **Mevcut hiçbir finansal özellik eksiltilmez**; bunun yerine tekrar eden bloklar (ör. çift kategori görselleştirmesi ve çift hızlı ekleme şeridi) birleştirilerek bilişsel yük düşürülür.

---

## 2. Altı Büyük Tasarım Sisteminin Derinlemesine Analizi

### 2.1 Apple Human Interface Guidelines (2025/2026 — iOS 26 & Liquid Glass)

- **Temel İlkeler**: *Hiyerarşi*, *Uyum (Harmony)* ve *Tutarlılık*.
- **Kritik Materyal Kuralı**: Liquid Glass **yalnızca** yüzen kontrol ve navigasyon katmanında (tab bar, toolbar, sidebar, aktif slider/toggle) kullanılır; **içerik katmanında (kartlar, listeler, uygulama arka planı) kullanılmaz**. Apple HIG, içerik katmanında standart malzemeler ve dinamik gruplanmış arka planların (`systemGroupedBackground`, `secondarySystemGroupedBackground`, `tertiarySystemGroupedBackground`) kullanılmasını şart koşar. Liquid Glass iki varyant sunar: `regular` (metin/okunabilirlik öncelikli; bulanıklık ve parlaklık dengelemeli) ve `clear` (yalnızca zengin fotoğraf/video üzeri; parlak zeminde `%35` karartma önerilir).
- **Eşmerkezli Geometri (Concentricity)**: Bir kapsayıcı içindeki alt öğenin köşe yarıçapı, dış köşe yarıçapından aradaki iç boşluk (padding) çıkarılarak belirlenir (`R_inner = max(8, R_outer - padding)`). Bu kural kart–tile, sheet–input ve toolbar–button ilişkilerini optik olarak kusursuzlaştırır.
- **Tipografi & Düzen**: Varsayılan gövde `17pt`, mutlak minimum `11pt`. `Thin` / `Ultralight` ağırlıklardan kaçınılır; `Regular`, `Medium`, `Semibold`, `Bold` tercih edilir. Dynamic Type, Safe Area / Dynamic Island, okuma düzeni ve progressive disclosure esastır.
- **Tab Bar Disiplini**: Tab bar yalnızca bölümler arası geçiş içindir (aksiyon değil); etiketler kısa/tek kelimelik olmalı ve sekme sayısı sınırlı tutulmalıdır. İçerik renkliyse tab bar monokrom veya tek belirgin vurgu renginde kalmalıdır.
- **Harcama'ya Alınacaklar**: Katman ayrımı (Liquid Glass sadece chrome'da), Concentricity formülü, dinamik gruplanmış yüzey hiyerarşisi, `11pt` alt sınırı, etiketli ve öz tab bar.
- **Harcama'ya Alınmayacaklar**: İçerik kartlarını saydam cama çevirmek, Android'de kırılan iOS'a özgü yerleşik jest/kontrol varsayımları.

### 2.2 Material Design 3 & M3 Expressive (Mayıs 2025 – Mayıs 2026)

- **Mayıs 2026 Layout Yenilikleri**: *Layout Scaffold* yapısı, yeniden adlandırılan *Breakpoints* (`compact`, `medium`, `expanded`, `large`, `extra-large`), küresel hizalama çizgileri (*Rulers*), 7 temel layout öğesi (`Column`, `Fold`, `Margin`, `Bar`, `Drag handle`, `Pane`, `Rail`) ve resmi **System Spacing Tokens** (`md.sys.measurement.space100 = 8dp`; ölçek: `0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 32, 36, 40, 48, 56, 64, 72dp`).
- **M3 Expressive Araştırma Bulguları**: 46 kullanıcı araştırması ve 18.000+ katılımcı verisine göre dışavurumcu hiyerarşi, kullanıcıların kilit UI öğelerini **4 kata kadar daha hızlı** fark etmesini sağlıyor. Beş eksen:
  1. Surface tonlarıyla net renk rolleri,
  2. Yuvarlak–köşeli bilinçli şekil kontrastı,
  3. Vurgulu tipografi (*emphasized type*),
  4. **Hareket Fiziği (Motion Physics)**: konum/boyut için *Spatial Springs*, renk/opaklık için *Effects Springs* (sıfır overshoot),
  5. **"1–2 Hero Moment" Kuralı**: Tüm ekranı gösterişli yapmak yerine ürünün kalbi olan 1–2 kritik etkileşimi öne çıkarmak.
- **Gruplama Prensibi**: *Explicit grouping* (kart, kenarlık, ayırıcı) ve *Implicit grouping* (yakınlık ve açık boşluk). Yoğun yerleşim daha ciddi/odaklı, ferah yerleşim daha sakin hissettirir.
- **Harcama'ya Alınacaklar**: Spatial vs Effects yay ayrımı, `8dp` temel birimli spacing token ölçeği, Explicit/Implicit gruplama dengesi, "en fazla 1–2 Hero Moment" disiplini (QuickNumpadSheet ve SpendingChart v2), Android `48×48dp` dokunma hedefi.
- **Harcama'ya Alınmayacaklar**: 35 soyut/organik şekilli oyuncu estetik (finansal güven algısını zayıflatır) ve tüm ekranı kapsayan aşırı canlı dinamik paletler.

### 2.3 Microsoft Fluent 2 Design System (Layout)

- **Global Spacing Ramp**: `4px` temel birimli çok platformlu skala (`sizeNone=0`, `size20=2`, `size40=4`, `size60=6`, `size80=8`, `size100=10`, `size120=12`, `size160=16`, `size200=20`, `size240=24`, `size280=28`, `size320=32`, `size360=36`, `size400=40`, `size480=48`, `size520=52`, `size560=56`). `2, 6, 10` ara değerleri ikon optik hizalaması içindir. iOS'ta `pt`, Android'de `dp`, Web'de `px` olarak aynı anlamsal değeri korur.
- **Yakınlık ve Boşluk**: Birbirine yakın öğeler ilişkili algılanır; boşluk arttıkça ilişki zayıflar. İyi kurgulanmış boşluk, ekstra çizgi ve ayırıcı ihtiyacını ortadan kaldırır.
- **Hizalama ve Grid**: 12-sütunlu esnek grid, *baseline rhythm* ve **"nesneleri (ikon/avatar) ortala, metni sola hizala"** kuralı.
- **5 Duyarlı (Responsive) Teknik**: *Reposition*, *Resize*, *Reflow*, *Show/Hide* ve *Re-architect* (geniş ekranlarda liste–detay yan yana görünümü). Minimum dokunma hedefleri: iOS ve Web `44×44`, Android `48×48`.
- **Harcama'ya Alınacaklar**: Optik ikon dolguları (`2/6/10`), çizgi yerine boşlukla gruplama, nesne-orta / metin-sol hizalama, Web/tablet için 5 responsive teknik.
- **Harcama'ya Alınmayacaklar**: Masaüstü kurumsal araç yoğunluğu ve keskin ofis çerçeveleri.

### 2.4 IBM Carbon Design System (Spacing & Foundations)

- **2x Grid ve 13 Kademeli Spacing Ölçeği**: `2, 4, 8` katlarıyla `` `$spacing-01` `` (`2px`) seviyesinden `` `$spacing-13` `` (`160px`) seviyesine uzanan disiplinli ölçek. Token değerlerinin kendisi ekran boyutuna göre değişmez; breakpoint değişimlerinde bir skala basamağı atlanır.
- **Stack Bileşeni Felsefesi**: Alt bileşenler dış `margin` tanımlamaz; öğeler arası mesafe sorumluluğu tamamen üst `Stack` (`gap`) kapsayıcısına devredilir. Bu disiplin bileşenleri taşınabilir ve öngörülebilir kılar.
- **Bilgi Yoğunluğu Dengesi**: *"UI'nin belirli bölümleri yoğun olabilir, ancak sayfanın tamamı kalabalık olmamalıdır; gözün dinleneceği boş alan (white space) şarttır."*
- **Harcama'ya Alınacaklar**: Dış marjinsiz bileşen / üst `Stack` + `gap` standardı, yoğun veri blokları (kredi kartı özeti, taksit tablosu) ile ferah bölümler arasında ritim kurma, veri görselleştirme netliği.
- **Harcama'ya Alınmayacaklar**: `0px` keskin köşeli endüstriyel B2B görünüm.

### 2.5 Atlassian Design System (Spacing)

- **8px Temel Birim ve Yüzde Tabanlı Tokenlar**: `space.100` = `8px` temel alınarak `space.0` (`0`), `space.025` (`2`), `space.050` (`4`), `space.075` (`6`), `space.100` (`8`), `space.150` (`12`), `space.200` (`16`), `space.250` (`20`), `space.300` (`24`), `space.400` (`32`), `space.500` (`40`), `space.600` (`48`), `space.800` (`64`), `space.1000` (`80`). Negatif margin yerine bilinçli `Bleed` primiti önerilir.
- **Üç Kullanım Bandı**:
  - *Small (`0–8px`)*: ikon–metin arası, rozet, input içi, sık tekrarlayan öğeler.
  - *Medium (`12–24px`)*: kart içi dikey akış, buton dolgusu, kart ve liste öğesi aralıkları.
  - *Large (`32–80px`)*: sayfa bölümleri, üst boşluklar, büyük içerik blokları.
- **5 Gestalt ve Düzen İlkesi**: Benzerlikle Gruplama, Yakınlıkla Gruplama, Düzen ve Hiyerarşi, Görsel Ritim ve **Optik Düzeltme (Optical Adjustment)** — matematiksel olarak eşit boşluk görsel ağırlık nedeniyle dengesiz duruyorsa, skala birimleri içinde kalarak optik denge kurulur.
- **Harcama'ya Alınacaklar**: Small/Medium/Large aralık bantları, 5 Gestalt kuralı, Optik Düzeltme prensibi, hero/ayırıcı taşmaları için `Bleed` yaklaşımı.
- **Harcama'ya Alınmayacaklar**: Çok yoğun metinli SaaS tablo/proje yönetimi düzenleri.

### 2.6 Ant Design (Layout)

- **Le Corbusier'den İlham Alan "Düzenin Güzelliği"**: Mekansal düzen statik grafik tasarım değil, dinamik ve sistematik bir mühendislik problemidir. Beş sütun: *Unified Canvas Dimension*, *Adaptation*, *Grid Unit (8)*, *24-Grid Raster* ve *Common Scales*.
- **Sabit Gutter / Esnek Sütun**: Viewport genişlediğinde veya daraldığında `gutter` (sütun arası boşluk) sabit kalır, sütun genişliği akıcı şekilde ölçeklenir. Bu yaklaşım tasarım–kod arasındaki piksel sapmasını minimize eder. Çift sayı kullanımı (*even numbers*) esastır.
- **İlham, Kısıtlama Değil**: 8 katlı ölçek dizileri tasarımcıyı kısıtlamak için değil, karar hızını ve tutarlı ritmi artırmak için rehberdir.
- **Harcama'ya Alınacaklar**: Sabit gutter + esnek sütun mantığı (`340dp` dar Android'den `680px–960px` Web görünümüne), çift sayı disiplini, referans kanvas (`390×844` mobil / `1440` web) standardı.
- **Harcama'ya Alınmayacaklar**: 24 sütunlu karmaşık ERP/admin paneli kalıpları.

### 2.7 Karşılaştırmalı Sistem Matrisi

| Tasarım Sistemi | Temel Birim | Token Yaklaşımı | Yüzey / Materyal | Hareket Dili | En Güçlü Yönü | Harcama UI Beta'ya Katkısı |
|---|---|---|---|---|---|---|
| **Apple HIG (iOS 26)** | Nokta (`pt`), `17pt` gövde | Semantik dinamik roller | Liquid Glass (chrome) + Gruplanmış opak içerik | Akıcı fizik, scroll-edge derinliği | Yerel zarafet, katman netliği, Concentricity | 3-katmanlı materyal ayrımı, köşe yarıçapı formülü, `11pt` alt sınırı, tab bar disiplini |
| **Material 3 / Expressive** | `8dp` (`space100`) | `md.sys.measurement.*` | Tonal yüzey kademeleri (elevation by tone) | *Spatial Springs* vs *Effects Springs* | Araştırma destekli vurgu, adaptif breakpoint | Yay fiziği tokenları, 1–2 Hero Moment, `48dp` Android dokunma standardı |
| **Fluent 2** | `4px` (+`2/6/10` optik) | `size20` – `size560` | Düz katman + gölge/boşluk ayrımı | Sade, iş odaklı geçişler | İkon optik dolgusu, 5 responsive teknik | `2/6/10` ikon aralığı, nesne-orta/metin-sol kuralı, Web uyumu |
| **IBM Carbon** | `2x Grid` (`2/4/8px`) | `` `$spacing-01` `` – `` `$spacing-13` `` | Yüksek kontrastlı veri yüzeyleri | Kontrollü, kurumsal | `Stack` (sıfır dış margin) ve yoğunluk dengesi | Dış marjinsiz bileşenler (`VStack`/`HStack`), nefes alan finansal bloklar |
| **Atlassian Design** | `8px` (`space.100`) | Yüzde çarpanlı (`space.025`–`1000`) | Sınır/boşluk tabanlı gruplama | Hafif ve bilgilendirici | 3 aralık bandı, Gestalt, Optik Düzeltme | Token adlandırması, Small/Medium/Large bantları, `Bleed` |
| **Ant Design** | `8px` + çift sayılar | Common Scales dizileri | Net raster ve temiz sınırlar | İşlevsel | Sabit gutter / esnek sütun, tasarım-kod uyumu | Çift sayı disiplini, sabit gutter ile telefon–web ölçekleme |

---

## 3. Dribbble, Mobbin ve Küresel Fintech Ürün Analizi (2025–2026)

### 3.1 Gerçek Finansal Ürün Benchmarkları

| Ürün | Öne Çıkan Tasarım Kararı | Harcama'ya Uyarlanabilir Ders |
|---|---|---|
| **Copilot Money** *(Apple Design Award Finalisti)* | Saf `#000000` yerine sıcak derin lacivert (`#000814` → `#001533` → `#00204D`); `%90–94` kırık beyaz metin; grafikler dekor değil birincil etkileşim yüzeyi; anıtsal display tipografi. | Koyu modda `#090D16` → `#111827` → `#182235` slate/lacivert kademeleri ve gözü yormayan `#EEF2F8` metin; "arayüz sessizleşir, veri parlar". |
| **Monarch Money** | Bütçe + nakit akışı + hedefler + net değerin düşük öğrenme eğrisine sahip tek çatıda buluşması. | Harcama'nın 4 sekmesinin (`Özet`, `Takvim`, `Kartlar`, `Birikim`) tutarlı, tahmin edilebilir bilgi mimarisi. |
| **Revolut** | Çok sayıda finansal özelliği (kartlar, kasa, bütçe, analiz) ana ekranda tek baskın metrik + birincil aksiyonlarla sadeleştirme; derinliği sheet/alt ekrana bırakma (*progressive disclosure*). | Ana Sayfa'yı 10+ bloktan 5 temiz bloğa indirme; işlem/kategori detaylarını `AppSheet` içinde açma. |
| **Wise** | *"Güven = Şeffaflık"*: gizlenen kesinti, ücret ve etkiyi baştan gösterme; yüksek riskli işlemlerde **amaçlı sürtünme (purposeful friction)** ve net özet makbuzları. | Harcama eklerken/borç öderken kalan bakiye ve limit etkisini işlem öncesinde canlı gösterme; silme/sıfırlamada net onay; rutin işlemlerde 25 adımlı "Geri Al". |
| **Mercury & Ramp** *(Stripe Monokültürü Eleştirisi)* | Birçok fintech sadece Stripe'ın yüzeyini (koyu zemin + Inter + mor gradyan + rastgele bento) kopyalayıp mantığını atlar. Başarılı ürünler **tek bir kullanıcı rolünün çekirdek aksiyonunu** öne çıkarır (Ramp CFO için tasarrufu öne çıkarır; Mercury kurucu için sadeleştirir). | Harcama'nın kullanıcısı şirket CFO'su değil, günlük bütçesini ve taksitlerini 5 saniyede yönetmek isteyen bireydir. Bu yüzden **Hero metrik "Bugün ne kadar harcayabilirim? / Güncel Kalan Para"** etrafında şekillenmelidir. |
| **Apple Wallet / Card & Monobank** | ISO oranlı dokunsal fiziksel kart destesi; sağlıklı finansal davranışlarda abartısız, insani pozitif geri bildirim. | Mevcut kart destesinin sadeleştirilip ISO `1.586:1` oranına oturtulması; "Harcamadım" ve "Limit Altı Gün" alışkanlıklarında ölçülü vurgu. |

### 3.2 Dribbble & Mobbin — Kalıcı Kalıplar vs "Dribbble Tuzakları"

**İşe Yarayan 6 Kalıcı Kalıp (UI Beta'da Kullanılacak):**
1. **1 Saniyelik Alt-Çekmece Numpad + Akıllı Varsayılan Kart**: Hızlı tutar çipleri (`+50 / +100 / +250 / +500`), son kullanılan kartın seçili gelmesi ve canlı kaynak bakiyesi.
2. **Bölünmüş Para Birimi Tipografisi**: Tam kısım büyük/kalın (`40pt`), kuruş ve `₺` işareti ikincil boyut ve tonda (`22pt`).
3. **Günlük Limit Çizgili Etkileşimli Bar Grafiği**: Kesikli hedef çizgisi + dokunulan günün üst şeritte okunaklı karşılaştırması.
4. **Takvim + Açılır Gün Detay Çekmecesi (`DayInspector`)**: Tüm ayı tek bakışta okuyup seçili güne tek dokunuşta inme.
5. **Yatay Kaydırmalı Kart Destesi + Kullanım Barı**: Banka/Kredi/Nakit ayrımını görsel ve dokunsal olarak netleştirme.
6. **Tek Dokunuşlu Gizlilik Maskeleme (`•••• ₺`)**: Toplu taşıma veya ortak alanda tutarları düzen sıçraması olmadan gizleme.

**Kaçınılacak 5 Dribbble Tuzağı:**
1. *Her kartta bulanık cam + arkada parlak neon küreler*: Portfolyo görselinde havalı görünür ama gerçek finans verisinde kontrastı düşürür ve Android cihazlarda scroll FPS'ini öldürür.
2. *Etiketsiz soyut ikonlu tab bar*: Kullanıcı hangi ikonun "Birikim" hangisinin "Ayarlar" olduğunu tahmin etmek zorunda kalır.
3. *İnce (`300 Light`) fontlu rakamlar*: Koyu arka planda ve düşük ekran parlaklığında ilk kaybolan öğelerdir.
4. *Yalnızca kırmızı/yeşil renk kodlaması*: Renk körlüğü olan kullanıcılar için WCAG 1.4.1 ihlalidir (`+`, `−`, ok, etiket şart).
5. *Konfeti ve aşırı zıplayan animasyonlar*: Para yönetiminde "oyuncak" hissi verir, tek elle hızlı girişte gecikme yaratır.

### 3.3 2026 Dark Mode Fintech Standartları (HorizonX & WANDR Sentezi)

- Koyu tema, açık temanın tersine çevrilmiş hali değildir; **kendi token ve kontrast testlerine sahip ikinci bir tasarım sistemidir**.
- Saf `#000000` kullanılmaz (metin parlaması/halation yapar ve aşağıya inecek koyu kademe bırakmaz). Taban `#090D16` civarı derin lacivert-slate olur.
- Gölgeler koyu zeminde görünmez; derinlik **aydınlık basamaklarıyla** (`#090D16` → `#111827` → `#182235` → `#202D45`) kurulur.
- Doygunluğu hafifçe azaltılmış ve parlaklığı ayarlanmış semantik renkler kullanılır.
- Tüm finansal sayılar `tabular-nums`, tüm negatif değerler gerçek Unicode minus `−` (`U+2212`) taşır.
- Anlam taşıyan her ikon, kontrol kenarlığı ve grafik serisi WCAG 1.4.11 uyarınca bitişiğine göre **en az `3:1`**, normal metinler WCAG 1.4.3 uyarınca **en az `4.5:1`** kontrast sağlamalıdır.

---

## 4. Harcama v1.2 Mevcut Kod Tabanı UI/UX Denetimi

Kod tabanı salt okunur incelenmiş ve aşağıdaki 8 somut bulgu tespit edilmiştir:

| # | Alan | Dosya / Satır Referansı | Tespit Edilen Durum | Şiddet |
|---|---|---|---|---|
| 1 | **Yanlış Katmanda Liquid Glass** | [styles.ts](https://github.com/st1llraven/Harcama/blob/main/src/theme/styles.ts#L210-L229), [AppBackdrop.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/AppBackdrop.tsx#L9-L69), [LiquidBackdrop.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/LiquidBackdrop.tsx#L12-L171), [GlassSurface.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/GlassSurface.tsx#L30-L108) | Apple HIG'in tersine tüm içerik kartları yarı saydam cam + web `backdropFilter` + 3 katmanlı tam ekran aurora gradyanı üzerinde duruyor. Kontrol/içerik katmanı ayrımı bulanıklaşıyor; Android'de overdraw/blur yükü artıyor. | Yüksek |
| 2 | **Açık Mod WCAG AA Kontrast Hataları** | [styles.ts](https://github.com/st1llraven/Harcama/blob/main/src/theme/styles.ts#L98-L133) | Matematiksel WCAG hesabı sonucu `LIGHT_COLORS` içinde 3 semantik renk AA `4.5:1` altında: `green` (`#059669`) canvas `#F3F6FC` üstünde **3.48:1** / kart `#F9FBFE` üstünde **3.64:1**; `noSpend` (`#0891B2`) **3.40:1 / 3.55:1**; `red` (`#DC2626`) canvas üstünde **4.46:1**. | Kritik |
| 3 | **Çiftleşmiş Tema & Keyfi Tokenlar** | [theme.ts](https://github.com/st1llraven/Harcama/blob/main/src/constants/theme.ts#L10-L65), [styles.ts](https://github.com/st1llraven/Harcama/blob/main/src/theme/styles.ts#L98-L397) | Kullanılmayan şablon `constants/theme.ts` halen repoda. Aktif bileşenlerde keyfi köşe yarıçapları (`8, 9, 10, 12, 16, 18, 20, 26, 32`) ve kesirli boşluklar (`13.5`, `15.5`, `2.5`) var; 4px/8px ritim ve Concentricity kırılmış. | Orta |
| 4 | **Dokunma Hedefleri & Erişilebilirlik** | [index.tsx](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx#L3158-L3228), [index.tsx](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx#L3528-L3541), [SpendingChart.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/SpendingChart.tsx#L351-L368), [ExpensesTab.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/ExpensesTab.tsx#L1333-L1352), [budgetUtils.ts](https://github.com/st1llraven/Harcama/blob/main/src/utils/budgetUtils.ts#L144-L152) | `monthArrow`: `34×34` / `38×38` (44pt/48dp altı). `SpendingChart` `barCol`: `24px` genişlik; `limitTagText`: `9.5pt` (`11pt` altı). Takvim hücresinde 6 mikro renk noktası (renk-körlüğü riski). Tab bar etiketsiz ve "Birikim" için `lock-closed` ikonu belirsiz. `formatTRY` ASCII `-` kullanıyor. | Yüksek |
| 5 | **Bilgi Mimarisi Tekrarı** | [OverviewTab.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/OverviewTab.tsx#L756-L1300) | Ana Sayfa'da 10+ dikey blok var. Alt barda zaten merkezi `+` Numpad varken içeride tekrar `Gelir Ekle \| ⚡ \| Gider Ekle` barı yer alıyor. Kategori dağılımı hem Baloncuklar hem 2 sütunlu Kartlar olarak arka arkaya iki kez çiziliyor. | Yüksek |
| 6 | **Atıl Animasyon Altyapısı & Ölü Modal** | [AppModal.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/AppModal.tsx#L1-L215), [index.tsx](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx#L439-L483), [index.tsx](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx#L2824-L2842) | `reanimated 4.7.1` ve `gesture-handler 3.3.0` kurulu olmasına rağmen kod eski `Animated`, `PanResponder` ve `LayoutAnimation` kullanıyor. Ayrıca `!isLoaded` yükleme ekranı içinde yanlışlıkla kalmış bir `AppModal` kopyası var. | Orta |
| 7 | **Monolitik Dosya Boyutları** | [ExpensesTab.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/ExpensesTab.tsx) (3.904 satır), [index.tsx](https://github.com/st1llraven/Harcama/blob/main/src/app/index.tsx) (3.743), [CardsTab.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/CardsTab.tsx) (3.157), [OverviewTab.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/OverviewTab.tsx) (2.868) | Stil ve alt bileşenlerin tek dosyada birikmesi, UI Beta geliştirilirken görsel tutarlılığı sürdürmeyi zorlaştırıyor. Ortak `src/ui/` primitif katmanı çıkarılmalı. | Orta |
| 8 | **Korunması Gereken Özgün Güçler** | [budget.ts](https://github.com/st1llraven/Harcama/blob/main/src/types/budget.ts#L1-L256), [QuickNumpadModal.tsx](https://github.com/st1llraven/Harcama/blob/main/src/components/QuickNumpadModal.tsx#L1-L700) | Maaş günü döngülü dinamik limit, taksit/oto-manuel limit, elden nakit, sapma/çapa mutabakatı, "Harcamadım" günü, 25 adımlı geri al, gizlilik modu, JSON yedekleme, çoklu saatli anımsatıcılar **eksiksiz korunmalıdır**. | Güçlü Yön |

### 4.1 Doğrulanmış Kontrast Denetimi Özeti (v1.2 Mevcut)

*Not: Mevcut yarı saydam kartların ortalama blended rengi Dark için `#0C1429` (`rgba(16,25,48,0.58)` / `#070E20`), Light için `#F9FBFE` (`rgba(255,255,255,0.72)` / `#EAF1FC`) olarak hesaplanmıştır.*

- **Dark Mode (Mevcut)**: Metin (`#F8FAFC` = `17.49:1`), Alt metin (`#94A3B8` = `7.14:1`), Primary (`#60A5FA` = `7.20:1`), Green (`#34D399` = `9.52:1`), Red (`#FB7185` = `6.80:1`) — kontrast olarak iyi; ancak yüksek kontrastlı saf siyah/parlak zemin geçişi ve aşırı blur/glow görsel gürültü yaratıyor.
- **Light Mode (Mevcut)**: Text (`#09111E` = `18.24:1`), Subtext (`#5B6B82` = `5.23:1`), Primary (`#1D4ED8` = `6.46:1`), **Green (`#059669` = `3.48:1` / `3.64:1` ❌)**, **NoSpend (`#0891B2` = `3.40:1` / `3.55:1` ❌)**, **Red (`#DC2626` = `4.46:1` / `4.66:1` ⚠️)**.

Bu kontrast hatalarının tamamı [design.md](../beta-1/design.md) içindeki yeni **Calm Obsidian & Porcelain** token paletinde matematiksel olarak `≥ 4.73:1` (soft-tint rozetler dahil) seviyesine yükseltilerek çözülmüştür.

---

## 5. Harcama UI Beta Tasarım Sentez Şeması

```mermaid
flowchart LR
    A["Apple HIG (iOS 26)"] --> S["Harcama Calm Precision (v2.0-beta)"]
    B["Material 3 / Expressive"] --> S
    C["Microsoft Fluent 2"] --> S
    D["IBM Carbon"] --> S
    E["Atlassian Design"] --> S
    F["Ant Design"] --> S
    G["Fintech Benchmarkları (Copilot, Wise, Revolut, Monarch)"] --> S

    A -. "3 Katmanlı Liquid Glass + Concentricity" .-> S
    B -. "Spatial/Effects Springs + 1-2 Hero Moment" .-> S
    C -. "4px Optik Dolgu + 5 Responsive Teknik" .-> S
    D -. "Stack/Gap + Yoğunluk Dengesi" .-> S
    E -. "8px Token Bandı + Optik Düzeltme" .-> S
    F -. "Sabit Gutter + Çift Sayı Disiplini" .-> S
    G -. "Deep Slate + Tabular Nums + Şeffaf Güven" .-> S
```

Bir sonraki adım ve doğrudan uygulanabilir tasarım sözleşmesi için [design.md](../beta-1/design.md) taslağını inceleyin.
