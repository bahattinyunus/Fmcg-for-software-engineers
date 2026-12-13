![FMCG for Software Engineers Banner](assets/banner.png)

# FMCG for Software Engineers
> **"Kod bilen çok, FMCG’yi anlayan az."**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-success.svg)]()
[![Python](https://img.shields.io/badge/Python-3.8%2B-yellow.svg)](requirements.txt)
[![Data Generator](https://img.shields.io/badge/Data-Synthetic-orange.svg)](src/utils/data_generator.py)

Bu repository, Hızlı Tüketim Ürünleri (FMCG) sektörünün kaotik ve hızlı doğasını, disiplinli yazılım mühendisliği pratikleriyle birleştiren **teknik bir başvuru kaynağıdır**.

Sadece teorik bilgi değil; **gerçekçi veri simülasyonları**, **Jupyter Notebook analizleri** ve **Python tabanlı otomasyon scriptleri** içerir.

---

## � Vizyon
**"İş bitiren hedef o değil; gerçek FMCG problemlerinin teknik karşılığıdır."**

FMCG hızlıdır, rekabetçidir ve hata affetmez. Burada yazılımın görevi sadece çalışmak değil, milyonlarca satırlık transactional veriyi saniyeler içinde **karar destek mekanizmasına** dönüştürmektir.

Bu proje size şunları kazandırır:
- **Domain Ekspertizi:** "Price Elasticity", "Shelf Life Risk", "Uplift" gibi terimleri kodla konuşabilme.
- **Problem-Çözüm Yetkinliği:** Soyut iş sorunlarını (Satışlar düştü!) somut teknik çözümlere (Regresyon analizi ile fiyat optimizasyonu) çevirme.
- **Portföy:** CV'nizde "Sadece kod yazdım" değil, "Ciro artırıcı model geliştirdim" diyebilme.

---

## 🏗️ Repository Mimarisi ve Modüller

Proje, FMCG dünyasındaki temel iş problemlerine göre modülerize edilmiştir. Her modül kendi içinde bağımsız bir "micro-project" mantığıyla çalışır.

| Modül | Business Problemi | Teknik Yaklaşım |
|-------|-------------------|-----------------|
| **[01 Sales Analysis](01_sales_analysis/)** | Hangi ürün, nerede, ne zaman satıyor? | EDA, Time-Series Decompostion |
| **[02 Market Basket](02_market_basket_analysis/)** | Cips alanın yanına ne koymalıyım? | Apriori Algorithm, Association Rules |
| **[03 Demand Forecasting](03_demand_forecasting/)** | Haftaya ne kadar stok lazım? | ARIMA, Prophet, LSTM |
| **[04 Promotion Impact](04_promotion_impact/)** | Yaptığımız indirim işe yaradı mı? | Uplift Modeling, A/B Testing |
| **[05 KPI Dashboard](05_kpi_dashboard/)** | Yönetim bir bakışta ne görmek ister? | Streamlit/Dash Visualization |
| **[06 Price Optimization](06_price_optimization/)** | Fiyatı 1 TL artırsam müşteri kaçar mı? | Regression, Price Elasticity |
| **[07 SKT Risk Management](07_skt_risk_management/)** | Ürün çürümeden nasıl satarım? | Classification, Risk Scoring |

---

## 💻 Kurulum ve Kullanım

Bu projeyi yerel ortamınızda çalıştırmak ve veri üretmek için:

1. **Repoyu Klonlayın:**
   ```bash
   git clone https://github.com/bahattinyunus/Fmcg-for-software-engineers.git
   cd Fmcg-for-software-engineers
   ```

2. **Gereksinimleri Yükleyin:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Sentetik Veri Üretin:**
   Kendi FMCG big data setinizi oluşturun:
   ```bash
   python src/utils/data_generator.py
   ```
   *Bu işlem `data/` klasörü altına `mock_sales_data.csv` ve `product_master.csv` dosyalarını oluşturacaktır.*

4. **Analize Başlayın:**
   Örneğin Satış Analizi modülünü incelemek için:
   ```bash
   jupyter notebook 01_sales_analysis/sales_eda.ipynb
   ```

---

## 🧠 Mental Model: FMCG Mühendisi Olmak

> **“Kazandırdığınız kimse sizi arkasından vurmaz.”**

FMCG sektöründe teknik bir rol üstlenmek, kodun ötesinde stratejik bir bakış açısı gerektirir:
1. **Veri Odaklılık:** İçgüdüye değil, veriye güven.
2. **Hız:** Mükemmel (ama geç) çözümden, çalışan (ve zamanında) çözüm iyidir.
3. **Değer:** Yazdığın kod günün sonunda kasaya giren parayı veya verimliliği artırmalıdır.

---

## 🤝 Katkıda Bulunma

Bu repo, sektör profesyonellerinin katkılarıyla büyüyen açık bir bilgi havuzudur.
- **Pull Request:** Yeni bir analiz notebook'u veya algoritma önerisi gönderin.
- **Issue:** Gördüğünüz hataları veya eksik use-case'leri bildirin.

---
<p align="center">
  <sub>FMCG for Software Engineers © 2025 • MIT License</sub>
</p>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>FMCG for Software Engineers — YAZILIM MİMARİSİ</h3>

<p>
  <i>Sağlam, ölçeklenebilir ve geleceğe hazır yazılım mimarisi için geliştirildi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/Fmcg-for-software-engineers#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAZILIM%20M%C4%B0MAR%C4%B0S%C4%B0-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAZILIM MİMARİSİ" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/Fmcg-for-software-engineers#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
