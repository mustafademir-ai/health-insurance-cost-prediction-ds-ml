# Sağlık Sigortası Maliyeti Tahmini

Bu projede bireylerin yaş, cinsiyet, vücut kitle indeksi, çocuk sayısı, sigara kullanımı ve yaşadığı bölge gibi özellikleri kullanılarak sağlık sigortası maliyetlerinin tahmin edilmesi amaçlanmıştır.

Çalışma kapsamında keşifsel veri analizi, veri ön işleme, özellik mühendisliği ve farklı regresyon modellerinin karşılaştırılması gerçekleştirilmiştir. Genel performans metrikleri birlikte değerlendirildiğinde nihai model olarak **Linear Regression** seçilmiştir.

## Veri Seti

Proje, `insurance.csv` veri seti üzerinde hazırlanmıştır.

Başlangıçta veri setinde **1338 gözlem ve 7 değişken** bulunmaktadır. Bir adet tekrar eden kayıt kaldırıldıktan sonra analizlere **1337 gözlem** üzerinden devam edilmiştir. Eksik değer bulunmamaktadır.

| Değişken | Açıklama |
|---|---|
| `age` | Bireyin yaşı |
| `sex` | Cinsiyet |
| `bmi` | Vücut kitle indeksi |
| `children` | Çocuk sayısı |
| `smoker` | Sigara kullanma durumu |
| `region` | Yaşanılan bölge |
| `charges` | Sağlık sigortası maliyeti — hedef değişken |

## Proje Aşamaları

- Veri setinin yapısının ve temel istatistiklerinin incelenmesi
- Tekrarlanan kayıtların kontrol edilmesi ve kaldırılması
- Hedef değişkenin dağılımı ve aykırı değerlerin incelenmesi
- Sayısal ve kategorik değişkenlerin sigorta maliyetiyle ilişkilerinin görselleştirilmesi
- Kategorik değişkenlerin sayısal forma dönüştürülmesi
- Verinin `%80` eğitim ve `%20` test olarak ayrılması
- Ölçeklendirme işleminin yalnızca eğitim verisi üzerinde öğrenilmesi
- Özellik mühendisliği çalışmaları
- Regresyon modellerinin eğitilmesi ve karşılaştırılması

Veri bölme işleminde sonuçların tekrarlanabilir olması için `random_state=42` kullanılmıştır.

## Özellik Mühendisliği

Model performansını geliştirmek amacıyla farklı etkileşim değişkenleri denenmiştir.

### `bmi_smoker`

BMI değeri ile sigara kullanım durumunun etkileşimini temsil eder.

```python
df["bmi_smoker"] = df["bmi"] * df["smoker"]
```

Bu değişkenin hedef değişken `charges` ile korelasyonu yaklaşık **0.845** olarak hesaplanmış ve model performansına önemli katkı sağlamıştır.

### `obese31_smoker`

Farklı BMI eşiklerinin karşılaştırılması sonucunda belirlenen eşik ile sigara kullanım durumunun etkileşimini temsil eder. Nihai özellik setine dahil edilmiştir.

Ayrıca `age_smoker`, `bmi_squared`, `age_bmi` ve `high_risk` gibi farklı özellikler de test edilmiş; genel performansa yeterli katkı sağlamadıkları için nihai modelde kullanılmamıştır.

## Kullanılan Modeller

- Linear Regression
- Ridge Regression
- RidgeCV
- Lasso Regression
- LassoCV
- ElasticNet
- ElasticNetCV
- Polynomial Regression — degree 2

Modeller aşağıdaki metriklerle değerlendirilmiştir:

- MAE — Mean Absolute Error
- MSE — Mean Squared Error
- RMSE — Root Mean Squared Error
- R²
- Adjusted R²

## Model Sonuçları

| Sıra | Model | MAE | MSE | RMSE | R² | Adjusted R² |
|---:|---|---:|---:|---:|---:|---:|
| **1** | **Linear Regression** | 2261.56 | **16,544,210.15** | **4067.46** | **0.909966** | **0.906463** |
| **2** | Ridge, α=1.0 | 2260.02 | 16,545,797.12 | 4067.65 | 0.909958 | 0.906454 |
| **3** | Lasso, α=1.0 | 2261.38 | 16,547,875.58 | 4067.91 | 0.909947 | 0.906442 |
| **4** | RidgeCV, α=1.8738 | **2259.35** | 16,549,793.43 | 4068.14 | 0.909936 | 0.906432 |
| **5** | LassoCV, α=37.6494 | 2259.38 | 16,697,428.04 | 4086.25 | 0.909133 | 0.905597 |
| **5** | ElasticNetCV, α=37.6494, l1_ratio=1.0 | 2259.38 | 16,697,428.04 | 4086.25 | 0.909133 | 0.905597 |
| **7** | Polynomial Regression, degree=2 | 2348.29 | 17,420,469.52 | 4173.78 | 0.905198 | 0.874692 |
| **8** | ElasticNet, α=1.0, l1_ratio=0.5 | 3430.03 | 25,265,339.03 | 5026.46 | 0.862506 | 0.857156 |

RidgeCV modeli en düşük MAE değerini üretmiştir. Ancak Linear Regression modeli en düşük MSE ve RMSE değerleriyle birlikte en yüksek R² ve Adjusted R² değerlerine ulaşmıştır. Bu nedenle bütün metrikler birlikte değerlendirilerek nihai model olarak **Linear Regression** seçilmiştir.

## Nihai Model Performansı

```text
MAE         : 2261.56
MSE         : 16,544,210.15
RMSE        : 4067.46
R²          : 0.909966
Adjusted R² : 0.906463
```

Model, sağlık sigortası maliyetlerindeki değişimin yaklaşık **%91'ini** açıklayabilmektedir. MAE değerine göre tahminler gerçek sigorta maliyetlerinden ortalama yaklaşık **2262 birim** sapmaktadır.

Başlangıç modeline kıyasla:

- MAE yaklaşık **1915 birim** azalmıştır.
- RMSE yaklaşık **1889 birim** azalmıştır.
- R² yaklaşık **10.30 yüzde puan** yükselmiştir.

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Kurulum

Gerekli kütüphaneleri yüklemek için:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## Çalıştırma

1. `insurance.csv` dosyasını notebook ile aynı klasöre yerleştirin.
2. Jupyter Notebook'u başlatın:

```bash
jupyter notebook
```

3. Proje notebook dosyasını açın.
4. Hücreleri baştan sona sırasıyla çalıştırın.

## Proje Dosya Yapısı

```text
insurance-project/
├── insurance.csv
├── insurance.ipynb
└── README.md
```

## Sonuç

Özellik mühendisliği çalışmaları, özellikle `bmi_smoker` ve `obese31_smoker` değişkenleri, temel Linear Regression modelinin tahmin performansını önemli ölçüde geliştirmiştir. Mevcut veri seti ve test bölünmesi üzerinde genel performansı en başarılı model **Linear Regression** olmuştur.

> Sonuçlar mevcut veri setine ve `random_state=42` ile oluşturulan eğitim-test bölünmesine aittir.
