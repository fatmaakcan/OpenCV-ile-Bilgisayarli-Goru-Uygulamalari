# OpenCV ile Bilgisayarlı Görü Uygulamaları

İlim Yayma Cemiyeti & Alaca Teknoloji Takımı (**İYC Tech Workshop Series**) kapsamında katıldığım uygulamalı görüntü işleme workshop'u notları ve kodları[cite: 13].

![Workshop Afişi](workshop-afis.png)[cite: 13]

## Program Özeti
- **Eğitmen:** Ali Çetinkaya
- **Akademik Koordinatör:** Prof. Dr. Bahtiyar Dursun
- **Dönem:** 28 Ekim 2026 – 23 Aralık 2026 (Çarşamba & Pazar, 20:00–22:00)
- **Araçlar:** Python, OpenCV, NumPy, Matplotlib, Pillow, scikit-image, VS Code[cite: 13]

## Kapsanan Konular ve Uygulamalar
- Python & görüntü işleme temelleri (piksel matrisi, `BGR` sırası, `shape` / `dtype`)
- Renk uzayları (`BGR`, `GRAY`, `HSV`, `BINARY`) ve maskeleme
- Resim, video ve kamera görüntü analizi
- Yapay zeka destekli tespit/takip senaryoları (İHA tabanlı gemi takibi, YOLOv8 ile trafik analizi, ROI ile şerit yoğunluğu)[cite: 13]

![Görüntünün Anatomisi](goruntunun_anatomisi_gorsel.png)
![Renk Uzayları](renk_uzaylari_gorsel.png)[cite: 13]

## Dosyalar
- `d00_ilk-kurulum.py` — Ortam ve sürüm kontrolü
- `d01.py` – `d05.py` — Ders uygulamaları ve denemeleri[cite: 13]

## Hızlı Kurulum
```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install numpy matplotlib pillow opencv-python opencv-contrib-python scikit-image ipykernel
```

## Kaynak ve Lisans
- Eğitim materyalleri ve ders akışı: **İYC Tech Workshop Series** (Ali Çetinkaya).
- Bu deponun kodu **MIT Lisansı** ile lisanslanmıştır (`LICENSE`).