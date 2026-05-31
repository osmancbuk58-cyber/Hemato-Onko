# Onko · Cep

Pediatrik onkoloji ve hematoloji cep aracı — 7 sekme. Hacettepe pediatri hemato-onko pratiği için.

## Üst bar (sticky)
- **Kilo** (kg) → **BSA otomatik** (Costeff formülü: `(4×kg + 7) / (90 + kg)`)
- **Yaş** (opsiyonel, yıl)

## Sekmeler

### 1. FN (Febril Nötropeni)
- **ANC doğrudan giriş** — cihaz çıktısı, periferik yayma yok. Otomatik birim algılama: `2.4` → 2400/μL, `2400` → 2400/μL.
- Sınıflama: hafif (1000-1500), orta (500-1000), ağır (200-500), derin (<200).
- **Ateş başlangıç datetime** girişi → geçen süre otomatik hesap (dk / sa / gün). Her dakika güncelleniyor.
- Süreye göre kategori: erken / 24-72 sa / 3-7 gün / >7 gün (uzun nötropeni uyarı).
- Yüksek risk belirteci checklist (derin nötropeni, AML/relaps/KİT, hipotansiyon, solunum sıkıntısı, ağır mukozit, GİS/tiflitis şüphesi, hat enfeksiyonu, MRSA).
- Risk seçimine göre dinamik öneri (karbapenem, vankomisin ekleme, tiflitis BT, AC görüntüleme).
- Ampirik tedavi mantığı: pip-tazo/seftazidim → meropenem → vankomisin ekleme kriterleri → 48-72 sa reevaluasyon → 4-7 gün antifungal.
- **Hasta eve yollama yok** — düşük risk oral seçeneği çıkarıldı, tüm hastalar yatış.

### 2. TLS (Tümör Lizis Sendromu)
- Tanı seçici → risk sınıflama (Burkitt/T-LBL/lökositoz → yüksek; orta/düşük).
- Cairo-Bishop lab kriterleri checklist (≥2 → lab TLS).
- Klinik TLS (lab TLS + kreatinin/aritmi/nöbet).
- Profilaksi: hidrasyon **3 L/m²/gün** (BSA ile otomatik hesap) · idrar hedef **100 mL/m²/sa** · K+Ca İÇERMEYEN sıvı.
- Alkalinizasyon artık önerilmiyor uyarısı.
- Allopurinol vs rasburicase + **G6PD uyarısı**.
- Akut TLS yönetimi (hiperK, hiperP, hipoCa, hiperürisemi, diyaliz endikasyonları).

### 3. Diğer Aciller
- Hiperlökositoz / lökostaz (ES ertele uyarısı, lökaferez)
- Mediastinal kitle / SVCS (sedasyon riski, biyopsi öncesi steroid dilemması)
- Spinal kord basısı (deksametazon yükleme + idame dozu, MR, RT)
- Tiflitis (NPO, NG, geniş spektrum, cerrahi endikasyon)
- Mukozit (WHO derecelendirme, beslenme, ağrı, enfeksiyon)

### 4. Transfüzyon
- ES: hedef Hb tablosu + doz (10/15 mL/kg, kg ile otomatik mL hesap).
- Trombosit: profilaktik eşik tablosu (10/20/50/100k) + doz.
- TDP: endikasyon + 10-15 mL/kg.
- Kriyo: 1 ünite/10 kg (kg ile otomatik ünite sayısı).
- Ürün özelliği (lökositi azaltılmış, ışınlanmış, CMV-neg) endikasyonları.

### 5. Destek
- G-CSF: filgrastim 5 mcg/kg/gün (kg ile otomatik), pegfilgrastim ≥45 kg → 6 mg.
- Antiemetik: yüksek/orta/düşük emetojenik kategori + standart dozlar.
- PCP profilaksi: TMP-SMX birinci tercih + 3 alternatif.
- Antifungal profilaksi endikasyonu.
- Hat enfeksiyonu: kan kültürü (DTP), hat çekme kararı.

### 6. Tanısal
- **Anemi MCV bazlı algoritma** (input ile interaktif yorum).
- Hemoliz alt sınıflama (DAT pozitif/negatif).
- Trombositopeni yaklaşımı (üretim/yıkım/sequestrasyon, ITP klasik tablo + tedavi).
- HUS/TTP ayırıcı tablosu (STEC-HUS, aHUS, TTP — ADAMTS13, kompleman, tedavi).

### 7. Referans
- Yaşa göre Hb/WBC/ANC/Plt/MCV normal değerleri.
- Nötropeni/trombositopeni sınıflama eşikleri.
- Hiperlökositoz eşikleri.
- BSA Costeff formülü hatırlatma.
- FN ateş tanımı.

## Hesap mantığı

- **Costeff BSA:** `(4×kg + 7) / (90 + kg)` — Mosteller ile uyumlu, boy gerektirmez.
- **TLS sıvı:** 3000 mL × BSA / gün.
- **ANC sınıflama:** otomatik birim algılama (>100 → /μL, <100 → ×10³/μL).
- **Ateş süresi:** Date diff, dk/sa/gün formatı, her dakika güncelleme.
- **Transfüzyon dozları:** kilo × katsayı (10/15 mL/kg).

## Tasarım

Marka rengi **warn (amber/turuncu)** — diğer cep araçlarıyla tematik ayrım. Onkoloji refleksi değil, "dikkatli ve sistematik" yaklaşım rengi.

## Kaynaklar

- IDSA Febrile Neutropenia Guidelines (Freifeld 2011, güncel revizyon)
- Cairo & Bishop. TLS definition. Br J Haematol 2004
- Coiffier et al. TLS management. JCO 2008
- Howard SC et al. TLS pediatri. NEJM 2011
- AAP/ASH transfüzyon kılavuzları
- NCCN Pediatric Supportive Care
- Lehrnbecher T et al. FN pediatri tedavi rehberi. J Clin Oncol 2017

## Sorumluluk

Klinik karar destek aracı. Bireysel hasta için kıdemli klinisyen onayı ve güncel kurum protokolleri esastır.
