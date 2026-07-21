# Uçuş Rötarları ve İptallerinin Analizi

Bu projede 2022 yılına ait uçuş ve hava durumu verileri analiz edilmiş, uçuş gecikmelerini etkileyen faktörler incelenmiş ve gecikme tahmini için makine öğrenmesi modelleri geliştirilmiştir.

## Projenin Amacı

Havayolu şirketi, rota, uçuş mesafesi ve hava koşulları gibi değişkenlerin uçuş gecikmeleri üzerindeki etkisini analiz etmek ve gecikme süresini tahmin eden regresyon modelleri oluşturmak.

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Veri Seti

Veri seti yaklaşık **111.006 uçuş kaydı** içermektedir ve uçuş bilgileri ile hava durumu değişkenlerini bir araya getirmektedir.

## Uygulanan Adımlar

1. Veri setinin yüklenmesi ve yapısının incelenmesi
2. Eksik değerlerin analiz edilmesi
3. Tarih ve saat sütunlarının dönüştürülmesi
4. Kategorik değişkenlerin işlenmesi
5. Havayolu şirketlerine göre gecikme analizi
6. Rotalara göre gecikme analizi
7. Uçuş mesafesi ile gecikme ilişkisinin incelenmesi
8. Hava durumu değişkenlerinin analiz edilmesi
9. Verilerin görselleştirilmesi
10. Random Forest ve Gradient Boosting regresyon modellerinin eğitilmesi
11. MAE, MSE ve RMSE metrikleriyle değerlendirme yapılması

## Model Sonuçları

Model değerlendirmesinde yaklaşık olarak:

- **MAE:** 2,55
- **MSE:** 447,39
- **RMSE:** 21,15

değerleri elde edilmiştir.

## Kurulum

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Çalıştırma

Veri setini `data` klasörüne ekleyin ve notebook içindeki dosya yolunu göreli biçimde düzenleyin:

```python
df = pd.read_csv("data/flights.csv")
```

Ardından notebook hücrelerini sırasıyla çalıştırın.

## Önemli Not

Negatif kalkış gecikmesi değerleri genellikle uçağın planlanandan erken kalktığını gösterir. Bu nedenle iptal edilen uçuşları belirlemek için `dep_delay < 0` koşulu kullanılmamalıdır.

İptal analizi için veri setindeki gerçek iptal göstergesi veya eksik kalkış/varış zamanı alanları kullanılmalıdır.

## Geliştirme Fikirleri

- Gerçek iptal değişkeniyle ayrı bir sınıflandırma modeli geliştirmek
- Cross-validation uygulamak
- Hiperparametre optimizasyonu yapmak
- Özellik önemlerini görselleştirmek
- Streamlit veya Power BI dashboard oluşturmak
