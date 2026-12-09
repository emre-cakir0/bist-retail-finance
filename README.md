# RetailFinance: BIST Perakende Finansal Performans Analizi (SQL Server ve Power BI)

Borsa İstanbul'daki dört perakende şirketi üzerine uçtan uca bir finansal veri projesi: **BİM (BIMAS), Migros (MGROS), Şok (SOKM) ve CarrefourSA (CRFSA)**, yedi yıllık çeyreklik mali tablolar (2019/3 – 2025/12, 28 dönem).

### Canlı pano
[📊 BIST Perakende Finansal Analiz sayfasını aç](https://emre-cakir0.github.io/bist-retail-finance/RetailFinance_Dashboard.html)

Ham mali tablolar Python ile çekilir, SQL Server'a yüklenir, yıldız şemaya dönüştürülür, oran view'ları ve stored procedure'lerle analiz katmanına taşınır, otomatik veri kalitesi testleriyle doğrulanır (381 kontrol, açıklanmamış hata yok) ve üç sayfalık bir Power BI raporunda sunulur.

**Power BI raporu**, üç sayfa:

**Sektör özeti**: KPI kartları, marj karşılaştırması, FAVÖK marjı trendi, öne çıkanlar, şirket tablosu ve hasılat payları.

![Power BI: sektör özeti](docs/img/dashboard_overview.png)

**Şirket detayı**: seçilen şirket için marj trendi, ROE ayrıştırması (DuPont), çalışma sermayesi günleri ve nakit üretimi.

![Power BI: şirket detayı](docs/img/dashboard_company.png)

**Likidite ve borç**: cari oran ve net borç / FAVÖK trendleri, kaldıraç ve ROE karşılaştırması, likidite tablosu.

![Power BI: likidite ve borç](docs/img/dashboard_liquidity.png)

<sub>Panonun HTML sürümü ([canlı panoyu aç](https://emre-cakir0.github.io/bist-retail-finance/RetailFinance_Dashboard.html)); kaynak dosya: `docs/RetailFinance_Dashboard.html`.</sub>

Bu projede benim için en önemli kısım araçlar değil, ortaya çıkardığı veri sorunları: tabloların **kümülatif (yılbaşından itibaren)** raporlanması ve dönemler arasında neyin karşılaştırılabileceğini değiştiren **TMS 29 enflasyon muhasebesi geçişi**. Ayrıntılar: [Bilinen veri sorunları](#bilinen-veri-sorunları-ve-nasıl-ele-alındıkları).

## Veri hattı

```mermaid
flowchart LR
    A["isyatirimhisse<br/>fetch_financials"] --> B["data/raw/*.csv"]
    B --> C[("stg.raw_financials<br/>16.464 satır")]
    C --> D[("dw yıldız şema<br/>dim_company, dim_date,<br/>dim_account, fact_financials")]
    D --> E["View ve stored procedure'ler<br/>marjlar, likidite, kaldıraç,<br/>çalışma sermayesi, DuPont"]
    D --> F["dw.dq_results<br/>381 kontrol"]
    G["dw.known_data_issues"] -.-> E
    E --> H["Power BI<br/>3 sayfa"]
```

Varlık-ilişki diyagramı: [docs/ER_diagram.md](docs/ER_diagram.md).

## Kapsam

| Konu | Değer |
|---|---|
| Şirketler | BIMAS, MGROS, SOKM, CRFSA (reel sektör perakende; bankalar farklı tablo formatı kullandığı için kapsam dışı) |
| Dönemler | 2019/3 – 2025/12, çeyreklik (28 dönem) |
| Kaynak | `isyatirimhisse` Python kütüphanesi üzerinden İş Yatırım (resmî değil, kişisel kullanım). Doğrulama için resmî kaynak KAP'tır |
| Hacim | 147 kalem × 28 dönem × 4 şirket = 16.464 staging satırı; 16.448 fact satırı (kaynakta 16 boş hücre) |
| Standart kalemler | 147 kaynak kodundan eşlenen 36 anahtar (Revenue, COGS, TotalAssets, ...) |

## Temel tasarım kararları

1. **Uzun formatlı fact tablosu, değerler raporlandığı gibi saklanır.** Gelir tablosu ve nakit akış kalemleri yılbaşından itibaren kümülatif gelir. Raporlandığı gibi saklanır; çeyreklik değerler bir view'da türetilir (`dw.vw_fact_quarterly`).
2. **Oranlar tek bir dönem kolonu içinde hesaplanır.** Böylece pay ve payda aynı fiyat bazındadır; bu TMS 29 döneminde önemlidir. Akış kalemleri yıllıklandırılır (`YTD × 12 / ay`); bilanço kalemlerinde dönem sonu bakiyeleri kullanılır (dönemler arası ortalama alınmaz).
3. **FAVÖK = net faaliyet kârı (`3H`) + amortisman.** `3H`, brüt kârdan pazarlama ve genel yönetim giderlerinin düşülmesiyle bulunur. Daha geniş tanımlı esas faaliyet kârı (`3DF`), TMS 29 döneminde kur ve parasal etkilerle dalgalanan "esas faaliyetlerden diğer gelir/giderleri" içerir (Migros 2025: `3DF` −9,7 milyar TL iken `3H` +13,2 milyar TL).
4. **Anlamsız oranlar uç değer değil, boş gösterilir.** FAVÖK marjı %1'in altındaysa net borç/FAVÖK, FNA/FAVÖK ve FAVÖK/finansman gideri NULL olur; özkaynak pozitif değilse ROE NULL olur.
5. **Finansman satırı işaretli net tutardır.** Kaynaktaki `3HC` satırı net finansman gelir/gideridir: vergi öncesi kâr = FVÖK (`3HACA`) + `3HB` + `3HC` eşitliği her dönemde tam olarak sağlanır. TMS 29 parasal kazançlarıyla pozitife (net gelire) döner; bu yüzden faiz karşılama oranı yalnızca satır net gider olduğunda hesaplanır, aksi hâlde NULL'dır.
6. **Kaynak veriyle ilgili her iddia test edilir ya da kayda geçirilir.** Testler `dw.dq_results` tablosunda, istisnalar kanıtlarıyla birlikte `dw.known_data_issues` tablosunda tutulur.

## Veri kalitesi

`EXEC dw.usp_run_quality_checks` her kontrol için bir satır yazar (test, şirket, dönem, sonuç, ayrıntı).

| Test | Neyi kontrol eder | Kontrol | Geçti | Açıklandı | Hata |
|---|---|---:|---:|---:|---:|
| `BS_BALANCE` | Toplam varlıklar = toplam kaynaklar (varlık ve yükümlülük kırılımları da), tolerans 1.000 TL | 112 | 112 | 0 | 0 |
| `IDENTITIES` | Brüt kâr = hasılat + satışların maliyeti; toplam özkaynak = ana ortaklık + azınlık payları | 112 | 112 | 0 | 0 |
| `QUARTER_SUM` | Türetilen dört çeyreğin toplamı yıllık değere eşit, eksik çeyrek yok | 28 | 28 | 0 | 0 |
| `QUARTER_PLAUSIBILITY` | Türetilen çeyreklik hasılat pozitif ve bir önceki çeyreğin 0,5 ile 2,0 katı arasında | 112 | 102 | 10 | 0 |
| `MISSING_PERIODS` | Her şirket için beklenen 28 dönemin tamamı mevcut | 4 | 4 | 0 | 0 |
| `DUPLICATES_STG` / `DUPLICATES_FACT` | Şirket, dönem ve kalem başına tek satır | 5 | 5 | 0 | 0 |
| `MAPPING_COVERAGE` | Her standart anahtar dört şirketin 28 döneminin tamamında dolu | 4 | 4 | 0 | 0 |
| `TMS29_FLAG` | TMS 29 başlangıç tarihi ve kaynağı kayıtlı; işaretli dönemler beklentiyle uyumlu | 4 | 2 | 2 | 0 |
| **Toplam** | | **381** | **369** | **12** | **0** |

*Açıklandı*, kontrolün geçmediği ama istisnanın `dw.known_data_issues` tablosunda kanıtıyla belgelendiği anlamına gelir. Açıklanmamış hata yoktur.

Oran view'ları ayrıca ham CSV'lerden bağımsız olarak elle yapılan hesaplarla karşılaştırıldı (üç örnek, 12 değer, virgülden sonra 9 haneye kadar eşit). Bu kontrol gerçek bir hatayı yakalayıp düzeltti: SQL Server'da `12.0 / 9` bir DECIMAL bölmesidir ve 9 aylık dönemlerin yıllıklandırma katsayısını kırpıyordu.

## Bilinen veri sorunları ve nasıl ele alındıkları

**1. Kümülatif raporlama.** Gelir tablosu ve nakit akış tablosu yılbaşından itibaren kümülatiftir. Çeyreklik rakamlar fark alınarak türetilir.

**2. TMS 29 (enflasyon muhasebesi).** 31.12.2023 tarihli yıllık tablolardan itibaren uygulanır (SPK kararı 28.12.2023, sayı 81/1820). Bu tarihten sonra her dönem kolonu o dönem sonunun satın alma gücüyle ifade edilir. Sonuçları:
- Kümülatif rakamlardan doğrudan fark almak sonraki çeyreklerin akışlarını olduğundan yüksek gösterir. Örnek: BİM'in 2024 3. çeyrek hasılatı veri setinden 190,3 milyar TL çıkarken, şirketin açıkladığı çeyreklik hasılat 167,9 milyar TL'dir.
- Kaynak kolonlarından doğrudan hesaplanan dönemler arası büyüme reel değil **nominaldir** (reel büyümeyi mümkün kılan yeniden ifade için 3. maddeye bakın).
- Tek bir kolon içindeki oranlar (marjlar, likidite, kaldıraç, DuPont) bundan etkilenmez; analiz katmanının bu oranlar üzerine kurulmasının nedeni budur.

**3. Kaynak kolonlarının fiyat bazı (çözüldü).** Şirketlerin kendi raporlarıyla yapılan karşılaştırma, kaynaktaki her yıllık kolonun o yıl için ilk açıklanan rakam değil, **bir sonraki raporda yeniden ifade edilen karşılaştırmalı rakam** olduğunu gösterdi:

| Kolon | Fiyat bazı | Kanıt |
|---|---|---|
| 2022/12 | Aralık 2023 satın alma gücü | BİM'in 2023 yılı raporunda 2022 hasılatı 279.252.910 bin TL; veri setiyle aynı |
| 2023/12 | Aralık 2024 | BİM'in ilk açıkladığı 2023 hasılatı 328.441.924 bin TL; veri setindeki 474.200 milyon TL = 328.442 × 1,4438 (Aralık 2024 yıllık TÜFE: %44,38) |
| 2024/12 | Aralık 2025 | BİM 2025 hasılatını 721 milyar TL ve 2024'e göre %6 artış olarak açıkladı; 721 / 680,1 (veri setindeki 2024) = 1,06 |
| 2025/12 | veri çekildiği andaki son ara dönem raporu (BİM, Migros ve Şok için Haziran 2026; CarrefourSA için Eylül 2026) | Veri seti / açıklanan 2025 hasılatı: BİM 849,1 / 721, Migros 486,1 / 413, Şok 328,3 / 278,8 (katsayı 1,178); CarrefourSA 103,9 / 83,6 (katsayı 1,243) |

Bu, daha önce görülen "baz kırılmalarını" açıklar: 2022/12'deki 2,6 katlık sıçrama ve 2025/12'deki 1,18 katlık fark hata değil, yeniden ifadedir.

- **HTML pano:** 2022–2025 tutarlarının tamamı Aralık 2025 satın alma gücüne çevrilir (2022 ve 2023 için TÜFE katsayıları, 2025 için açıklanan hasılat). Böylece bu yıllar doğrudan karşılaştırılabilir ve büyüme **reel** olarak gösterilir. Sonuçlar açıklanan rakamlarla örtüşür: BİM 2025 hasılatı 721 milyar TL (reel +%6,0), net kâr 18,7 milyar TL; Şok hasılatı 278,8 milyar TL (+%5,3), net zarar 1,93 milyar TL; CarrefourSA net zararı 6,54 milyar TL. 2019–2021 enflasyon muhasebesi öncesidir ve nominal kalır; 2022 için büyüme gösterilmez.
- **SQL katmanı ve Power BI:** kaynak kolonlarını geldiği gibi tutar ve her karşılaştırmayı `NOMINAL`, `NOMINAL_TMS29` ya da `BASE_BREAK` olarak etiketler (`dw.known_data_issues`). Yeniden ifadenin SQL katmanına taşınması bir sonraki adımdır.
- 2025'in ara dönem (çeyreklik) kolonları da aynı sonraki fiyat bazındadır; bu yüzden türetilen 2025 3. ve 4. çeyrek rakamları güvenilir değildir.

**Kaynak doğrulama durumu.** TMS 29 başlangıç tarihi BİM (bağımsız denetçi raporu) ve CarrefourSA (ara dönem raporu) için birincil belgelerden doğrulandı. Migros ve Şok için yalnızca ikincil kaynaklar (haberler ve bir aracı kurum raporu) bulundu; bu iki kontrol KAP bildirimiyle doğrulanana kadar `EXPLAINED` olarak işaretli.

## Öne çıkan bulgular (2025/12, oranlar kolon içinde hesaplandı)

| | Brüt marj | FAVÖK marjı | Net marj | FNA / FAVÖK | Net borç / FAVÖK | Cari oran | ROE (yıllık) |
|---|---:|---:|---:|---:|---:|---:|---:|
| BİM | %19,3 | %6,0 | %2,6 | 0,94 | 0,89x | 1,03 | %11,2 |
| Migros | %24,3 | %6,6 | %1,7 | 1,05 | 0,14x | 0,79 | %8,5 |
| Şok | %20,5 | %2,8 | −%0,7 | 2,87 | 0,66x | 0,86 | −%5,4 |
| CarrefourSA | %23,4 | %3,5 | −%7,8 | 0,74 | 5,46x | 0,48 | anlamsız (negatif özkaynak) |

Kısaca: BİM en düşük brüt marjı en iyi net marja ve ROE'ye dönüştürüyor; Migros en yüksek FAVÖK marjını en düşük kaldıraçla birleştiriyor; CarrefourSA en zayıf bilançoya sahip. Ayrıntılar ve çekinceler: [docs/analyst_note.md](docs/analyst_note.md).

## Depo yapısı

| Yol | Amaç |
|---|---|
| `01_create_schema.sql` | Veritabanı, `stg` ve `dw` şemaları, boyut ve fact tabloları, şirket ve tarih verileri |
| `02_extract_raw.py` | Şirket bazında tabloları `data/raw/*.csv` dosyalarına çeker |
| `02b_inspect_raw.py` | CSV'lerin profilini çıkarır (kolonlar, dönemler, şirketler arası kalem örtüşmesi) |
| `03_create_staging.sql`, `03_load_staging.py` | Staging tablosu; CSV'lerle satır sayısı mutabakatı yapılan genişten uzuna yükleme |
| `04_standardize.sql` | `dim_account`, standart anahtar eşlemesi, TMS 29 işaretleri, yükleme prosedürü, çeyreklik view, bilinen sorunlar kaydı |
| `05_analytics.sql` | Oran, büyüme ve çeyreklik view'ları; sektör ve DuPont stored procedure'leri |
| `06_quality_checks.sql` | Veri kalitesi testleri ve sonuç tablosu |
| `run_sql.py`, `run_pipeline.py` | Tek bir .sql dosyasını çalıştırır / tüm SQL hattını sıfırdan çalıştırır |
| `powerbi/RetailFinance_SektorOzeti.pbip` | Power BI projesi (TMDL anlamsal model + PBIR rapor), son sürüm |
| `powerbi/build_pbip.py` | Modelin ve sayfaların ilk sürümünü kodla üreten betik (82 ölçü) |
| `powerbi/measures.dax`, `powerbi/dashboard_spec.md` | Ölçülerin ve sayfa tasarımının ilk taslağı |
| `docs/` | ER diyagramı, analist notu, HTML pano, ekran görüntüleri |

## Nasıl çalıştırılır

Gereksinimler: ODBC Driver 18 ile SQL Server (Express yeterli), Python 3.11. Betikler Windows kimlik doğrulamasıyla `localhost\SQLEXPRESS` sunucusuna bağlanır (sunucunuz farklıysa `run_sql.py` ve `03_load_staging.py` içindeki `SERVER` değerini değiştirin).

```powershell
pip install -r requirements.txt
python 02_extract_raw.py     # internet gerekir; data/raw/*.csv dosyalarını yazar
python run_pipeline.py       # 01, 03, 04, 05, 06 adımlarını sıfırdan çalıştırır
```

Ham CSV'ler depoya eklenmez: kişisel kullanıma yönelik, resmî olmayan bir kaynaktan gelirler.

## Power BI

Rapor bir Power BI Project'tir (PBIP: TMDL model + PBIR rapor); böylece model (8 tablo, 6 ilişki, 82 DAX ölçüsü) ve üç sayfa, sürüm kontrolünde incelenebilir metin olarak durur. İlk sürüm `powerbi/build_pbip.py` ile üretildi; depodaki rapor elle iyileştirilmiş son sürümdür.

`powerbi/RetailFinance_SektorOzeti.pbip` dosyasını Power BI Desktop'ta açıp **Yenile**'ye tıklayın (`localhost\SQLEXPRESS` üzerindeki `dw` view'larından içe aktarır). Sayfalar:
- **Sektör Özeti:** seçilen dönem için marjlar ve sıralamalar, FAVÖK marjı trendi, hasılat payları, nominal büyüme ve karşılaştırılabilirlik işaretiyle şirket tablosu.
- **Şirket Detayı:** marj trendleri, DuPont ayrıştırması, çalışma sermayesi günleri, nakde dönüşüm.
- **Likidite ve Borçluluk:** cari / asit-test / nakit oranları, net borç/FAVÖK, kaldıraç ve ROE karşılaştırması.

Her sayfada veri kalitesi özeti ile kaynak ve TMS 29 dipnotları bulunur. KPI kartları bir önceki yılın aynı dönemiyle karşılaştırma yapar.

## Sınırlamalar ve sonraki adımlar

- **Reel büyüme yalnızca HTML panoda var.** Aralık 2025 satın alma gücüne yeniden ifade (Bilinen veri sorunları, 3. madde) panoda uygulanıyor; SQL view'ları ve Power BI hâlâ işaretli nominal karşılaştırmalar gösteriyor. 2019–2021 bu kaynaktan yeniden ifade edilemez ve nominal kalır.
- **Kaynak güvenilirliği.** Veri seti resmî bir bildirim değildir. Kritik rakamlar KAP ile doğrulanmalıdır; yukarıdaki baz kırılmaları bunun nedenini gösteriyor.
- **Yıllıklandırılmış kümülatif rakamlar.** Yıl içi akışları yıllıklandıran oranlar mevsimselliği dikkate almaz.
- **Borç tanımı.** Finansal borç kaynakta raporlandığı gibi alınır; kiralama yükümlülüklerini içerebilir.
- İsteğe bağlı geliştirmeler: hisse fiyatları ve değerleme çarpanları, USD/TRY, yeni perakendecileri tek komutla eklemek için bir `add_company.py`.

## Devam projesi

Aynı veri modeli ve kurallar daha sonra Borsa İstanbul'daki herhangi bir reel sektör şirketi için finansal tablo analizi uygulaması olan **BIST Finansal Analiz** projesine genişletildi (ayrı depo: [bist-finansal-analiz](https://github.com/emre-cakir0/bist-finansal-analiz)).
