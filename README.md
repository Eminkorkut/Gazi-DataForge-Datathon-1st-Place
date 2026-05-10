# Gazi DataForge Datathon — 1st Place (Model & Submission)

Bu repo, datathon kapsamında `Production` (üretim) değerini tahmin etmek için geliştirdiğimiz çözümü ve üretilen submission çıktısını içerir.

## Amaç

- Verilen tarımsal kayıtlar üzerinden **`Production`** hedefini tahmin etmek
- `test.csv` için tahmin üretip yarışma formatına uygun **submission CSV** oluşturmak

## Bu repoda ne yaptık?

Çözümümüz, kategorik özellikleri doğal olarak iyi işleyen **CatBoostRegressor** (gradient boosting) tabanlı bir regresyon modelidir.

Ana adımlar:

1. **Veri okuma ve temizlik**
   - `train.csv` okunur
   - `Production`, `Crop`, `Season` boş olan satırlar çıkarılır
2. **Özellik mühendisliği**
   - `Year` alanından başlangıç yılı türetilir: `Year_Start`
3. **Modelleme**
   - Kategorik kolonlar: `State`, `District`, `Crop`, `Season`
   - Model: `CatBoostRegressor` (kayıp/metrik: `MAE`)
4. **Doğrulama**
   - `train_test_split` ile %80/%20 ayrım
   - Metrikler: `MAE`, `R2`
5. **Submission üretimi**
   - `test.csv` aynı dönüşümlerden geçirilir
   - Tahminler negatif olamayacağı için `np.clip(..., a_min=0)` ile 0 altı kırpılır
   - Çıktı `submission.csv` olarak yazılır

## Kullanılan özellikler (Feature Set)

Model eğitiminde kullanılan kolonlar:

- `State`
- `District`
- `Crop`
- `Season`
- `Area`
- `Crop_Value_Index`
- `Year_Start` (türetilmiş)

Hedef (target):

- `Production`

## Dosya/Klasör Yapısı

- `submission1.ipynb`: Eğitim + tahmin + `submission.csv` üretimi
- `train.csv`: Eğitim verisi
- `test.csv`: Tahmin üretilecek test verisi
- `submission1.csv`: Hazır submission çıktısı (repoya konmuş)

## Kurulum

Python 3.10+ önerilir.

Gerekli paketler:

```bash
pip install -U pandas numpy scikit-learn catboost optuna
```

Not: `catboost` ilk kurulumda platforma göre ekstra bağımlılık indirebilir.

## Çalıştırma

1) Notebook’u açın:

- `submission1.ipynb`

2) Hücreleri sırasıyla çalıştırın.

3) Çalışma sonunda repo kök dizininde:

- `submission.csv`

oluşturulur.

Eğer yarışma yükleme dosya adı farklı ise (ör. `submission1.csv`), dosya adını yeniden adlandırabilirsiniz.

## Model Notları

- Kategorik alanlar `CatBoost` içinde `cat_features` ile işaretlenmiştir.
- Notebook içinde iki farklı deneme yer alır:
  - Basit CatBoost eğitimi (sabit hiperparametre)
  - Optuna ile hiperparametre araması (3-fold CV) ve ardından final model (notebook’ta)
- Final çalıştırmada kullanılan hiperparametreler notebook’ta `best_params` içinde sabitlenmiştir.

## Üretilebilirlik (Reproducibility)

- `random_state/random_seed=42` kullanılmıştır.

## Lisans

Bu repo yarışma/çalışma amacıyla hazırlanmıştır. (İstenirse lisans eklenebilir.)

