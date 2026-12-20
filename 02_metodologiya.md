# 3. Tadqiqot metodologiyasi

## 3.1. Ma'lumotlar bazasi

Ushbu tadqiqotda World Bank World Development Indicators (WDI) ma'lumotlar bazasidan 2000–2024 yillar kesimdagi yillik ma'lumotlar qo'llanilgan. Ma'lumotlar ochiq manbalar (data.worldbank.org) va O'zbekiston Respublikasi Statistika agentligi hisobotlaridan olingan.

## 3.2. O'zgaruvchilar tavsifi

| **O'zgaruvchi** | **Belgi** | **O'lchov birligi** | **Manba** | **Ta'rif** |
|-----------------|-----------|---------------------|-----------|------------|
| Oziq-ovqat ishlab chiqarish hajmi | FPI | Indeks (2014–2016=100) | WDI | Bog'liq o'zgaruvchi. Qishloq xo'jaligi mahsulotlari ishlab chiqarish darajasini aks ettiruvchi indeks. |
| Yashil energiya iste'moli | REC | % | WDI | Qayta tiklanuvchi energiya manbalarining umumiy energiya iste'molidagi ulushi. |
| Suv resurslari samaradorligi | WEF | m³/ha | WDI, O'zStat | Qishloq xo'jaligida sarflangan suv hajmining sug'oriladigan maydon birligiga nisbati (teskari ko'rsatkich: past qiymat – yuqori samaradorlik). |
| Sug'oriladigan yerlar ulushi | IRR | % | WDI | Umumiy qishloq xo'jaligi yerlaridan sug'oriladigan yerlar ulushi. |
| Qishloq xo'jaligi qo'shilgan qiymati | AVA | % YaIM | WDI | Qishloq xo'jaligi qo'shilgan qiymatining yalpi ichki mahsulotdagi ulushi. |

## 3.3. Ekonometrik model: ARDL yondashuvi

Yashil energiya, suv samaradorligi va oziq-ovqat ishlab chiqarish hajmi o'rtasidagi uzoq va qisqa muddatli bog'liqlikni aniqlash uchun Autoregressive Distributed Lag (ARDL) bounds testing yondashuvi qo'llaniladi [Pesaran et al., 2001].

### 3.3.1. ARDL modeli umumiy ko'rinishi

ARDL(p, q₁, q₂, ..., qₖ) modeli quyidagi shaklda ifodalanadi:

```
FPIₜ = α₀ + Σ(i=1 to p) βᵢ·FPIₜ₋ᵢ + Σ(j=0 to q₁) γⱼ·RECₜ₋ⱼ 
       + Σ(k=0 to q₂) δₖ·WEFₜ₋ₖ + Σ(m=0 to q₃) θₘ·IRRₜ₋ₘ + εₜ
```

Bu yerda:
- FPIₜ – oziq-ovqat ishlab chiqarish indeksi (t vaqtda)
- RECₜ – yashil energiya iste'moli
- WEFₜ – suv resurslari samaradorligi
- IRRₜ – sug'oriladigan yerlar ulushi
- p, q₁, q₂, q₃ – optimal kechikish darajalari
- εₜ – tasodifiy xato

### 3.3.2. Uzoq muddatli bog'liqlik tenglamasi

Uzoq muddatli muvozanat munosabatlari quyidagi ko'rinishda:

```
FPI = β₀ + β₁·REC + β₂·WEF + β₃·IRR + uₜ
```

### 3.3.3. F-bounds test (kointegrasiya sinovи)

Uzoq muddatli bog'liqlik mavjudligini tekshirish uchun bounds testing yondashuvi qo'llaniladi. Null gipoteza:

```
H₀: β₁ = β₂ = β₃ = 0  (kointegrasiya yo'q)
H₁: β₁ ≠ 0, β₂ ≠ 0, β₃ ≠ 0  (kointegrasiya mavjud)
```

Hisoblangan F-statistika qiymati Pesaran kritik qiymatlari bilan solishtiriladi (I(0) va I(1) chegaralar).

### 3.3.4. Xatolikni tuzatish modeli (Error Correction Model – ECM)

Qisqa muddatli dinamikani baholash uchun ECM qo'llaniladi:

```
ΔFPIₜ = α + Σ(i=1 to p) βᵢ·ΔFPIₜ₋ᵢ + Σ(j=0 to q₁) γⱼ·ΔRECₜ₋ⱼ 
        + Σ(k=0 to q₂) δₖ·ΔWEFₜ₋ₖ + λ·ECTₜ₋₁ + εₜ
```

Bu yerda:
- Δ – birinchi farq operatori
- ECTₜ₋₁ – xatolikni tuzatish hadi (error correction term)
- λ – tuzatish tezligi koeffitsienti (manfiy va statistik ahamiyatli bo'lishi kerak)

## 3.4. Tadqiqot bosqichlari

### 3.4.1. Statsionarlik testlari

O'zgaruvchilarning integratsiya darajasini aniqlash uchun quyidagi testlar qo'llaniladi:
- **Augmented Dickey-Fuller (ADF) test**
- **Phillips-Perron (PP) test**

Null gipoteza: qator statsionar emas (birlik ildiz mavjud).

### 3.4.2. Optimal kechikish darajasini aniqlash

ARDL modelida optimal kechikish uzunligini tanlash uchun Akaike (AIC) va Schwarz (SBC) axborot mezonlari qo'llaniladi.

### 3.4.3. Bounds testing (F-statistika)

Uzoq muddatli kointegrasiya munosabatlarini tekshirish.

### 3.4.4. Diagnostik testlar

Model sifatini ta'minlash uchun quyidagi diagnostik testlar o'tkaziladi:
- **Breusch-Godfrey LM test** (seriyali korrelyatsiya)
- **Breusch-Pagan-Godfrey test** (heteroskedastiklik)
- **Jarque-Bera test** (xatolarning normal taqsimlanishi)
- **CUSUM va CUSUM of Squares** (model barqarorligi)

### 3.4.5. Granger sababiylik testi

O'zgaruvchilar o'rtasidagi sababiylik yo'nalishini aniqlash uchun Granger Causality test qo'llaniladi.

## 3.5. Dasturiy ta'minot

Ekonometrik tahlil uchun **EViews 12** va **Stata 17** dasturiy paketlaridan foydalanilgan.

---

**Eslatma:**  
- Matematik tenglamalar LaTeX formatida ifodalangan.  
- Aniq natijalar va jadvallar keyingi bo'limda keltiriladi.
