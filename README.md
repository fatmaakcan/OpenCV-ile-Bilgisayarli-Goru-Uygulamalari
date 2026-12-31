# OpenCV ile Bilgisayarlı Görü Uygulamaları

İlim Yayma Cemiyeti & Alaca Teknoloji Takımı (**İYC Tech Workshop Series**) kapsamında katıldığım uygulamalı görüntü işleme workshop'u notları ve kodları.

![Workshop Afişi](workshop-afis.png)

## Program Özeti
- **Eğitmen:** Ali Çetinkaya
- **Akademik Koordinatör:** Prof. Dr. Bahtiyar Dursun
- **Dönem:** 28 Ekim 2026 – 23 Aralık 2026 (Çarşamba & Pazar, 20:00–22:00)
- **Araçlar:** Python, OpenCV, NumPy, Matplotlib, Pillow, scikit-image, VS Code

## Kapsanan Konular ve Uygulamalar
- Python & görüntü işleme temelleri (piksel matrisi, `BGR` sırası, `shape` / `dtype`)
- Renk uzayları (`BGR`, `GRAY`, `HSV`, `BINARY`) ve maskeleme
- Resim, video ve kamera görüntü analizi
- Yapay zeka destekli tespit/takip senaryoları (İHA tabanlı gemi takibi, YOLOv8 ile trafik analizi, ROI ile şerit yoğunluğu)

![Görüntünün Anatomisi](goruntunun_anatomisi_gorsel.png)
![Renk Uzayları](renk_uzaylari_gorsel.png)

## Dosyalar ve Ders Rehberi

| Dosya | Açıklama |
| :--- | :--- |
| `d00_ilk-kurulum.py` | Python, OpenCV, NumPy, Matplotlib ve Pillow sürümlerini yazdırır; `300×400` siyah tuvale yeşil daire ve metin çizerek ortamı test eder.<br><img src="d00.png" alt="d00 cikti gorseli" width="240"> |
| `d01.py` | `resim/renk.gif` dosyasını (yoksa yedek çizimi) BGR okur; `shape`/`dtype`/kanal ortalamalarını yazdırır ve orijinal + B/G/R kanallarını 2×2 panelde gösterir. <br><img src="d01.png" alt="d01 cikti gorseli" width="240"> |
| `d02-1.py` | `resim/renk2.gif` (yoksa yedek çizim) yükler, boyut/kanal bilgilerini yazdırır ve tek pencerede görüntüler. |
| `d02-2.py` | `resim_alma()` ve `kamera_alma()` fonksiyonlarıyla görsel ve aynalanmış canlı kamera akışı sunar; `q` ile çıkış yapar. |
| `d03.py` | Tek görüntü üzerinde 2×2 panelde ROI seçimi, ROI bulanıklaştırma, `warpAffine` ile döndürme ve 2× dijital zoom uygular. |
| `d04.py` | NumPy taşması ile `cv2.add` doyma farkını gösterir; canlı kamera/videoda `cv2.addWeighted` ile filigran (`+`/`-`, `w`/`s`, `k`, `q`) çalıştırır. |
| `d05.py` | Canlı kamera/videoda gri → Gaussian → Canny kenarlarını yeşile boyayıp bindirir; `VideoWriter` ile `ciktilar/islenmis_video.mp4` kaydeder (`q` ile erken çıkış). |
| `d06.py` | Karanlık, düşük kontrast, normal ve parlak sentetik görüntülerde `calcHist` çizer; ortalama ve std ile pozlama teşhisi koyar (`d08.py` buradan import yapar). |
| `d07.py` | Düzgün ve dengesiz ışık deneylerinde germe, eşitleme ve CLAHE'yi kıyaslar; renkli görselde BGR yerine LAB `L` kanalına CLAHE uygular. |
| `d08.py` | Canlı kamera/videoda `d06.py` fonksiyonlarını kullanarak orijinal, germe, eşitleme ve CLAHE kipleriyle anlık histogram gösterir (`o`, `g`, `e`, `c`, `q`). |
| `d09.py` | Gaussian ve tuz-biber gürültüde ortalama, Gauss ve medyan filtreleri PSNR ile karşılaştırır. |
| `d10.py` | Canlı gürültü temizleme: orijinal, seçilen filtre (ortalama/Gauss/medyan/bilateral) ve 6× parlaklaştırılmış fark paneli; Laplacian keskinliği ve FPS (`1`–`5`, `+`/`-`, `q`). |
| `d11.py` | Kenar bulma analizi: Canny öncesi bulanıklaştırmanın etkisi, Sobel X/Y ve büyüklüğü (`CV_64F`), farklı Canny eşik çiftlerinin karşılaştırması. |
| `d12.py` | Canlı eşikleme: 4 panelde orijinal, sabit eşik, Otsu ve adaptif (Gaussian/Mean) eşikleme (`w`/`s`, `e`/`d`, `r`/`f`, `m`, `q`). |
| `d13.py` | Morfolojik işlemler: lekeli/delikli/çatlaklı maskede aşınma, genişleme, açma, kapama ve açma+kapama reçetesini parça/delik sayısıyla kıyaslar. |
| `d14.py` | HSV renk maskesi ve morfoloji: trackbar'larla H/S/V ayarı, kırmızı için sarmal aralık, `p` ile dairesel ortalama renk öğrenme, `m` ile morfoloji aç/kapa. |
| `d15.py` | Eşikleme ve morfoloji sonrası `findContours` ile nesneleri bulur; `boundingRect`, momentlerden ağırlık merkezi (`m10/m00`) ve alan filtresi (`ASGARI_ALAN`) uygular. |
| `d16.py` | `MerkezIzleyici` ve `CizgiSayaci` ile çoklu nesne takibi, yörünge izi ve çift yönlü çizgi geçiş sayımı yapar (kaynak yoksa yapay trafik sahnesinde çalışır). |
| `d17.py` | `customtkinter` arayüz iskeleti: video/kamera açma, oynat/duraklat, parlaklık/kontrast, fareyle poligon ROI çizimi, ekran görüntüsü/video kaydı ve `kare_isle()` kancası. |
| `d18.py` | KVKK maskeleme: Haar yüz tespiti ve Canny/morfoloji tabanlı plaka adayı; `blur`, `mozaik` ve `kapat` yöntemleri (`y`, `i`, `s`, `q`; menüde 1/2/3). |
| `d19.py` | Su üstü hedef tespiti: alt bölgeden HSV su modeli, parlama/ufuk filtreleme, MOG2 hareket ve ikisinin kesişimi (`1`/`2`/`3`, `o`, `u`/`j`, `q`). |
| `d20.py` | Otonom karar destek: `MerkezIzleyici`, `KomutUretici`, `Kalibrasyon`, `HizTakipcisi` ve `YasakBolge` ile HUD çizimi ve `ciktilar/telemetri.json` kaydı. |
| `d21.py` | `yolov8s.pt` ile kamera/resim/video tespit menüsü; güven eşiği deneyi (`0.15`–`0.75`) ve `yolov8n.pt` / `yolov8s.pt` hız kıyaslaması (`+`/`-`, `t`, `q`). |
| `d22.py` | YOLOv8 + ByteTrack (`lap`) ile kalıcı ID takibi, sol/sağ şerit poligonu yoğunluk analizi (`a`/`z`, `+`/`-`, `q`) ve `ciktilar/trafik_analizi.json` raporu. |

## Hızlı Kurulum
```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt