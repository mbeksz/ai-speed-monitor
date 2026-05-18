# Yapay Zeka Hız İzleme Sistemi

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-FF6B35?style=for-the-badge&logo=ultralytics&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Durum-POC-yellow?style=flat-square" />
  <img src="https://img.shields.io/badge/Tür-Özel%20Kurumsal%20Yazılım-blue?style=flat-square" />
</p>

---

> Bu proje bir otomotiv bayilik grubu için özel kurumsal yazılım olarak geliştirilmiştir.
> Bu repo yalnızca proje yapısını ve dokümantasyonu **portfolyo amaçlı** paylaşmaktadır. Kaynak kod dahil edilmemiştir.

---

## Genel Bakış

Güvenlik kamerası görüntüsünden araçların hızını gerçek zamanlı olarak tespit eden ve hız ihlallerini kaydeden bilgisayarlı görü sistemi. YOLOv8 segmentasyon modeli kullanarak araçları tespit eder, tanımlı hattan geçiş sürelerine göre hız hesaplar.

---

## Teknoloji Yığını

```
Yapay Zeka   → YOLOv8 (segmentasyon modeli)
Görüntü İşl. → OpenCV · Python
GPU Desteği  → NVIDIA CUDA
Veri Akışı   → RTSP / video dosyası
```

---

## Mimari

```
├── main.py              # Ana tespit ve hız hesaplama motoru
├── main2.py             # Alternatif algoritma implementasyonu
├── connect.py           # Kamera stream bağlantısı
├── lines.json           # Hız ölçüm hattı koordinatları
├── points.json          # Referans nokta konfigürasyonu
├── points2.json         # İkincil referans noktaları
├── speeds.log           # Hız ihlal kayıtları
└── requirements.txt
```

---

## Temel Özellikler

- YOLOv8 segmentasyon ile gerçek zamanlı araç tespiti
- İki referans hat arasındaki geçiş süresinden hız hesaplama
- Hız ihlali tespiti ve otomatik loglama
- GPU hızlandırmalı çıkarım
- Konfigürasyon dosyaları ile ölçüm hattı ayarlanabilirliği


