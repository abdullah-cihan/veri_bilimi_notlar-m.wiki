<html>
<body>
<!--StartFragment--><html><head></head><body><p>Aşağıda verdiğin kod için <strong>GitHub Wiki sayfası</strong> şeklinde hazırlanmış bir dokümantasyon örneği var. Bunu doğrudan GitHub Wiki’ye veya <code inline="">README.md</code> içine koyabilirsin.</p><hr><h1>NumPy ile Matris Çarpımı Örneği</h1><p>Bu sayfa, <strong>NumPy kullanarak iki matrisin çarpımını gerçekleştiren Python kodunun nasıl çalıştığını</strong> açıklar. Kodda rastgele oluşturulan giriş matrisi ile ağırlık matrisi çarpılarak yeni bir matris elde edilir.</p><h2>Kullanılan Teknoloji</h2><ul><li><p>NumPy</p></li><li><p>Python</p></li></ul><hr><h1>Kod</h1><pre><code class="language-python">import numpy as np
np.random.seed(42)

girdiler = np.random.randint(1,10,size=(3,4))
agirliklar = np.random.randint(1,10,size=(5,4))

#Kural her zaman şudur: BİRİNCİ matrisin SÜTUN sayısı ile İKİNCİ matrisin SATIR sayısı birbirine eşit olmalıdır.
agirlik_T = agirliklar.T.copy()

matris = girdiler @ agirlik_T
matris
</code></pre><hr><h1>Kodun Açıklaması</h1><h2>1. NumPy kütüphanesini içe aktarma</h2><pre><code class="language-python">import numpy as np
</code></pre><p>Python’da bilimsel hesaplamalar ve matris işlemleri için <strong>NumPy</strong> kullanılır.</p><hr><h2>2. Rastgelelik için seed belirleme</h2><pre><code class="language-python">np.random.seed(42)
</code></pre><p>Seed belirlemek, <strong>rastgele sayıların her çalıştırmada aynı şekilde üretilmesini sağlar</strong>. Böylece deneyler tekrarlanabilir hale gelir.</p><hr><h2>3. Girdi matrisinin oluşturulması</h2><pre><code class="language-python">girdiler = np.random.randint(1,10,size=(3,4))
</code></pre><p>Bu satır:</p><ul><li><p>1 ile 9 arasında rastgele sayılar üretir</p></li><li><p><strong>3x4 boyutunda bir matris oluşturur</strong></p></li></ul><p>Örnek yapı:</p><pre><code>3 satır
4 sütun
</code></pre><hr><h2>4. Ağırlık matrisinin oluşturulması</h2><pre><code class="language-python">agirliklar = np.random.randint(1,10,size=(5,4))
</code></pre><p>Bu satır:</p><ul><li><p>1 ile 9 arasında rastgele sayılar üretir</p></li><li><p><strong>5x4 boyutunda bir matris oluşturur</strong></p></li></ul><hr><h2>5. Matrisin transpozunun alınması</h2><pre><code class="language-python">agirlik_T = agirliklar.T.copy()
</code></pre><p><code inline="">.T</code> işlemi matrisi <strong>transpose eder</strong> yani satır ve sütunları yer değiştirir.</p><pre><code>5x4  →  4x5
</code></pre><p><code inline="">.copy()</code> ise bellekte yeni bir kopya oluşturur.</p><hr><h2>6. Matris çarpımı</h2><pre><code class="language-python">matris = girdiler @ agirlik_T
</code></pre><p><code inline="">@</code> operatörü <strong>matris çarpımı</strong> için kullanılır.</p><p>Matris çarpımı için kural:</p><pre><code>Birinci matrisin sütun sayısı
=
İkinci matrisin satır sayısı
</code></pre><p>Bu örnekte:</p><pre><code>girdiler  → 3x4
agirlik_T → 4x5
</code></pre><p>Sonuç:</p><pre><code>sonuc → 3x5
</code></pre><hr><h1>Matris Boyutları</h1>
Matris | Boyut
-- | --
girdiler | 3 x 4
agirliklar | 5 x 4
agirlik_T | 4 x 5
sonuc | 3 x 5

<hr><h1>Kullanım Alanları</h1><p>Bu yapı özellikle aşağıdaki alanlarda kullanılır:</p><ul><li><p>Yapay sinir ağları</p></li><li><p>Lineer cebir hesaplamaları</p></li><li><p>Veri bilimi</p></li><li><p>Makine öğrenmesi</p></li><li><p>Özellik dönüşümleri</p></li></ul><p>Özellikle <strong>yapay sinir ağlarında giriş matrisi ile ağırlık matrisinin çarpılması</strong> temel işlemlerden biridir.</p><hr><h1>Örnek Çalıştırma</h1><p>Kod çalıştırıldığında aşağıdaki gibi bir çıktı elde edilir:</p><pre><code>[[... ... ... ... ...]
 [... ... ... ... ...]
 [... ... ... ... ...]]
</code></pre><p>Bu çıktı <strong>3x5 boyutunda yeni bir matristir.</strong></p><hr><p>İstersen sana ayrıca:</p><ul><li><p><strong>daha profesyonel GitHub Wiki versiyonu</strong></p></li><li><p><strong>diagramlı (matris görselli) wiki</strong></p></li><li><p><strong>yapay sinir ağı bağlantılı açıklamalı versiyon</strong></p></li><li><p><strong>Türkçe + İngilizce çift dilli wiki</strong></p></li></ul><p>da hazırlayabilirim. Çok daha iyi bir GitHub dokümantasyonu olur.</p></body></html><!--EndFragment-->
</body>
</html>