# Indexind and Hashing
* Index data'ya daha hızlı erişmeyi sağlayan bir mekanizmadır. (Rehber fihristleri örnekl olarak gösterilebilir)
* Index ile arama hızı artarken ekleme ve silme işlemleri yavaşlamaktadır.
* **Search Key** dosya içerisindeki kayıtlara ulaşmayı sağlayan key dir.
* **Index file** kayıtlardan meydana gelmektedir. Index file orjinal dosyalardan daha az yer kaplar.
* 2 temel indices bulunmaktadır.
* * **Ordered indices** : search key sıralı şekilde tutulmaktadır. 
* * **Hash indices** : hash fonksiyonu kullanılarak search keys buckets dağıtılmaktadır.

## Ordered Indices
* Primary Index 
* * primary key örnektir. primary key clustering index olarak da bilinir.
* Secondary Index
* * non-clustering index olarak da bilinir. 
* * secondary index dense bir indextir.
* **Index-Sequantial** file
* * primary index ile sıralı bir şekilde oluşturulmuş dosyadır.
* **Dense Index** Files (Yoğun index)
* * Index her search key değeri için dosyada bağlantı kurarak kayıt açar.
* **Sparse Index** Files
* * Index sadece bazı search key değerleri için dosyada kayıt açar.
* * Kayıtlar ordered düzenli bir şekilde tabloda tutuluyorsa etkilidir.
* * Dense index göre daha az yer kaplar. insert ve delete işlemleri daha maintain edilebilir.
* * Dense index görede dosyaları kaydetmek daha yavaştır.

## Index Evaluation Metrics
* Veriye erişim zamanı
* Veriyi insert etme zamanı
* Veriyi Delete etme zamanı
* Verinin kapladığı yer Space overhead.

# Ordered Indices 

# B+-Tree Index Files

# B-Tree Index Files

# Static Hashing

# Dynamic Hashing

# Ordered Index VS Hashing

# SQL with Index

# Multiple Key 