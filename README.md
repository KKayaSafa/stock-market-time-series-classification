# Stock Market Time Series Classification

Bu depo, hisse senetlerinin zaman serisi davranışlarını kullanarak sektör benzerliği sınıflandırması yapan bir proje içerir. Ana çalışma, `lectures` klasöründeki not defterinde yürütülmüştür.

## Proje Özeti

Amaç, farklı sektörlere ait hisse senetlerinden zaman serisi verisi toplayıp bu verilerden özellikler çıkararak bir hissenin hangi sektöre daha çok benzediğini tahmin etmektir. Projede özellikle finans, sağlık ve teknoloji sektörleri eğitim verisi olarak kullanılmış; ardından real-estate sektörü için tahmin yapılmıştır.

İş akışı kısaca şöyledir:

1. Sektör ve hisse senedi listeleri web kazıma ile alınır.
2. `yfinance` ile tarihsel fiyat verileri indirilir.
3. Eksik veri analizi, temizleme, imputing ve ölçekleme yapılır.
4. Veriler `tsfresh` için uygun uzun formata dönüştürülür.
5. `tsfresh` ile öznitelikler çıkarılır.
6. Lasso ve RFE ile özellik seçimi yapılır.
7. Birden fazla sınıflandırma modeli karşılaştırılır.
8. En iyi model ile real-estate hisseleri tahmin edilir.
9. Bonus olarak teknik faktörler ve ek analizler denenir.

## Klasör Yapısı

- `data/` ham veri, ön işlenmiş veri, seçilmiş özellikler ve test sonuçlarını içerir.
- `lectures/` proje not defterlerini içerir.
- `images/` görseller için ayrılmıştır.
- `outputs/` üretilen çıktılarının saklanması için kullanılır.

## Öne Çıkan Dosyalar

- [lectures klasörü](lectures) ana proje not defterini içerir.
- `data/stock_sectors/` sektör bazlı hisse listeleri.
- `data/daily_data/` günlük kapanış fiyatları.
- `data/monthly_mom_data/` aylık momentum serileri.
- `data/cleaned_data/` temizlenmiş sektör verileri.
- `data/preprocessing/` encode, imputing ve scaling çıktıları.
- `data/features/` tsfresh özellikleri ve seçilmiş öznitelikler.
- `data/models/` kaydedilmiş modeller.
- `data/test_results/` tahmin sonuçları.

## Kullanılan Araçlar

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

## Veri Akışı

Not defterinde veri şu şekilde ilerler:

- Sektör sayfalarından hisse listeleri çekilir.
- Hisse fiyatları günlük ve aylık bazda indirilir.
- Eksik sütunlar temizlenir ve veri miktarı dengelenir.
- `Ticker` ve `Sector` kodlanır.
- `IterativeImputer` ile eksikler doldurulur.
- `StandardScaler` ile ölçekleme yapılır.
- `tsfresh` özellikleri çıkarılır.
- `Lasso` ve `RFE` ile seçilen özellikler üzerinden modeller eğitilir.

## Çıktılar

Projede oluşturulan başlıca çıktılar şunlardır:

- sektör listeleri ve fiyat verileri
- temizlenmiş ve dönüştürülmüş ara veri setleri
- tsfresh özellikleri
- seçilmiş öznitelikler
- eğitilmiş modeller
- real-estate sektör tahmin sonuçları

## Çalıştırma Notu

Bu çalışma büyük ölçüde Colab ve JupyterLab ortamlarında hazırlanmıştır. Not defterinde bazı adımlar için Google Drive yolu kullanılmıştır. Kendi ortamınızda çalıştıracaksanız dosya yollarını yerel dizin yapınıza göre güncellemeniz gerekir.

## Not

Not defterinde veri çekme, özellik çıkarma ve modelleme aşamaları deneysel olarak ilerlemiştir. Bazı adımlar, özellikle `tsfresh` ve büyük veri hacmi nedeniyle yerel/Jupyter ortamında tamamlanmıştır.