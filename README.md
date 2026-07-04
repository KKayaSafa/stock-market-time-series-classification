# Stock Market Time Series Classification

Bu depo, hisse senetlerinin zaman serisi davranislarini kullanarak sektor benzerligi siniflandirmasi yapan bir proje icerir. Ana calisma, `lectures` klasorundeki not defterinde yurutulmustur.

## Proje Ozeti

Amac, farkli sektorlere ait hisse senetlerinden zaman serisi verisi toplayip bu verilerden ozellikler cikararak bir hissenin hangi sektore daha cok benzedigini tahmin etmektir. Projede ozellikle finans, saglik ve teknoloji sektorleri egitim verisi olarak kullanilmis; ardindan real-estate sektoru icin tahmin yapilmistir.

Is akisi kisaca soyledir:

1. Sektor ve hisse senedi listeleri web kazima ile alinir.
2. `yfinance` ile tarihsel fiyat verileri indirilir.
3. Eksik veri analizi, temizleme, imputing ve olcekleme yapilir.
4. Veriler `tsfresh` icin uygun uzun formata donusturulur.
5. `tsfresh` ile oz nitelikler cikarilir.
6. Lasso ve RFE ile ozellik secimi yapilir.
7. Birden fazla siniflandirma modeli karsilastirilir.
8. En iyi model ile real-estate hisseleri tahmin edilir.
9. Bonus olarak teknik faktorler ve ek analizler denenir.

## Klasor Yapisi

- `data/` ham veri, on islenmis veri, secilmis ozellikler ve test sonuclarini icerir.
- `lectures/` proje not defterlerini icerir.
- `images/` gorseller icin ayrilmistir.
- `outputs/` uretilen ciktilarin saklanmasi icin kullanilir.

## One Cikan Dosyalar

- [lectures klasoru](lectures) ana proje not defterini icerir.
- `data/stock_sectors/` sektor bazli hisse listeleri.
- `data/daily_data/` gunluk kapanis fiyatlari.
- `data/monthly_mom_data/` aylik momentum serileri.
- `data/cleaned_data/` temizlenmis sektor verileri.
- `data/preprocessing/` encode, imputing ve scaling ciktilari.
- `data/features/` tsfresh ozellikleri ve secilmis oz nitelikler.
- `data/models/` kaydedilmis modeller.
- `data/test_results/` tahmin sonuclari.

## Kullanilan Araclar

- Python
- `pandas`, `numpy`
- `yfinance`
- `requests`, `BeautifulSoup`
- `matplotlib`, `seaborn`, `plotly`
- `ydata_profiling`
- `distfit`
- `scikit-learn`
- `tsfresh`
- `xgboost`, `catboost`
- `ta`

## Veri Akisi

Not defterinde veri su sekilde ilerler:

- Sektor sayfalarindan hisse listeleri cekilir.
- Hisse fiyatlari gunluk ve aylik bazda indirilir.
- Eksik sutunlar temizlenir ve veri miktari dengelenir.
- `Ticker` ve `Sector` kodlanir.
- `IterativeImputer` ile eksikler doldurulur.
- `StandardScaler` ile olcekleme yapilir.
- `tsfresh` ozellikleri cikarilir.
- `Lasso` ve `RFE` ile secilen ozellikler uzerinden modeller egitilir.

## Ciktilar

Projede olusturulan baslica ciktilar sunlardir:

- sektor listeleri ve fiyat verileri
- temizlenmis ve donusturulmus ara veri setleri
- tsfresh ozellikleri
- secilmis oz nitelikler
- egitilmis modeller
- real-estate sektor tahmin sonuclari

## Calistirma Notu

Bu calisma buyuk olcude Colab ve JupyterLab ortamlarinda hazirlanmistir. Not defterinde bazi adimlar icin Google Drive yolu kullanilmistir. Kendi ortaminizda calistiracaksaniz dosya yollarini yerel dizin yapiniza gore guncellemeniz gerekir.

## Not

Not defterinde veri cekme, ozellik cikarma ve modelleme asamalari deneysel olarak ilerlemistir. Bazi adimlar, ozellikle `tsfresh` ve buyuk veri hacmi nedeniyle yerel/Jupyter ortaminda tamamlanmistir.