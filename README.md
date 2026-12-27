# Kitap Satış Analizi

1.070 kitabın tür, fiyat, puan ve yayınevi bilgilerini inceleyen, ardından satış adedini tahmin etmeyi deneyen bir notebook.

## Neler var?

- **Temizlik:** Eksik satırlar çıkınca 998 kitap kalıyor.
- **Analiz:** Türe ve yayınevine göre ortalama fiyat, yıllara göre satış, fiyat ve puanın satışla ilişkisi.
- **Tahmin:** Rastgele orman (random forest) ile satış adedi.

## Sonuç

Model test verisinde R² 0,93 ve RMSE 3.961 adet veriyor. Bu sonuç yanıltıcı: başarının neredeyse tamamı `sales rank` sütunundan geliyor. Bu sütun kitabın satış sırası olduğu için satış adedini zaten ele veriyor. Çıkarınca R² sıfırın altına düşüyor, yani tür, fiyat, yıl ve puan bu veride satışı tahmin etmeye yetmiyor.

## Çalıştırma

```bash
pip install pandas numpy seaborn matplotlib scikit-learn notebook
jupyter notebook "Book Sales and Ratings Analysis.ipynb"
```

Veri `Books_Data_Clean.csv` dosyasında, ayrıca indirmek gerekmez.
