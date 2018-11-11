# Indexing and Hashing
* Index data'ya daha hızlı erişmeyi sağlayan bir mekanizmadır. (Rehber fihristleri örnekl olarak gösterilebilir)
* Index ile arama hızı artarken ekleme ve silme işlemleri yavaşlamaktadır.
* **Search Key** dosya içerisindeki kayıtlara ulaşmayı sağlayan key dir.
* **Index file** kayıtlardan meydana gelmektedir. Index file orjinal dosyalardan daha az yer kaplar.
* 2 temel indices bulunmaktadır.
* * **Ordered indices** : search key sıralı şekilde tutulmaktadır. 
* * **Hash indices** : hash fonksiyonu kullanılarak search keys buckets dağıtılmaktadır.
* Index Update Delete
* * Eğer silinen kayıt dosyadaki tek kayıt ise search key indexden silinir.
* * Dense indices: search key silme işlemi dosya kayıt silme işlemine benzer. her veri silindiğinde index güncellemesi yapmak gerekir.
* * Sparse indices : eğer search key index üzerinden silinmek isteniyorsa index'e yeni bir search key değeri verilmelidir. Eğer search key index üzerinde yoksa index güncellemeye gerek yoktur.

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

# B+-Tree Index Files
* Yapısı linked list dir. Linked list elementleri kullanılarak B tree yapısı oluşturulur.
* Root, Node ve leaf lerden oluşmaktadır. Veriler leaf yapraklarda yer almaktadır.
* Node üzerinde size olarak 3 indice set edilmişse tüm Node lar 3 indice içerir.
* search key olarak belirlenen "Mozart" için M harfinden büyükler için sağda küçükler için solda olacak şekilde tree yapısı oluşturulabilir. Tree yapısı benzer şekilde harfe göre gidebilmektedir.
* **Özellikleri**
* * Root dan Leaf e giden yollar eşit uzaklıktadır.
* * Root yada Leaf olmayan her Node [n/2] ve n children arasında yer almaktadır.
* * Bir Leaf Node [n-1]/2 ve n-1 değer arasındadır.
* * Eğer Root bir Leaf değilse, en az 2 children olmalıdır.
* * Eğer Root bir Leaf ise 0 ve n-1 değere sahip olabilir.
* **Tanımı**
* * Her Node en fazla m kadar children olması gerekiyor yoksa düğüm çoğaltılmalıdır.
* * Root ve Leaf haricinde bulunan Node lar en az m/2 adet elemanı bulunmalıdır. Bu sayının altında Node kaldırılır.
* * Bütün Leaf ler aynı seviyede olmak zorundadır. Bir Leaf seviyesi düşmesi durumunda ağaçta yapısal değişiklik gerekir.
* * Herhangi bir Node üzerinde k children bulunuyorsa k-1 elemanı gösteren key bulunmalıdır.
* Queries on B-Tree
* * Eğer 100 veri üzerinden arama yapmak istiyorsak ve Node size 4 olacak şekilde B tree tutarsak bu durumda 25 aramada ilgili veriyi bulabiliyoruz.
* **Arama** 
* * Arama işlemi Root üzerinden başlar. Aranan sayı Root üzerinde yoksa Root üzerinde bulunan key'lerin sağına soluna veya arasına yönlendirilir. 
* * aranan değer Root üzerinde yoksa ve aranan değer küçükse Root üzerindeki değerlerden küçük ise sol tarafta tanımlı olan key değerine bağlı bir alt Node Children üzerinden aramaya devam eder. Büyükse sağ taraftaki Node Children üzerinden aramaya devam eder. 
* * Ağacın tüm Node'ları üzerindeki key'ler sıralıdır. Bu yüzden Node üzerinde aranan key için Node üzerinde bulunan tüm sayılara teker teker bakılır. (Doğrusal arama, linear arama)
* **Ekleme**
* * Ağaç üzerinde eklenecek doğru Leaf Node aranır. Bu işlem için Arama algoritması kullanılır.
* * Eğer bulunan Leaf Node üzerinde boş yer varsa buraya ekleme yapılır.
* * Boş yer yoksa bulunan Leaf Node 2  Node bölünür ve aşağıdaki yol izlenir.
* * * Yeni eleman eklendikten sonra Node üzerinde bulunan anahtarlar sıralanır ve ortadaki elaman bölünür.
* * * Ortadaki değerden büyük olan elemanlar yeni oluşturulan sağ Node üzerine, küçük olanlar ise sol Node üzerine konulur.
* * * Ortanca olan değer ise eğer üst Node üzerinde boş yer varsa üst Node üzerine konulur. 
* **Silme**
* * Ağaç üzerinden ilgili anahtar bulunur ve silnir. Bütün ağaç yeniden inşa edilir.
* * Ağaçtan ilgili anahtar bulunur ve silinir. Sadece bulma işlemi sırasında geçilen ağacın kısımları yeniden inşa edilir. 

# B-Tree Index Files

# Static Hashing

# Dynamic Hashing

# Ordered Index VS Hashing

# SQL with Index

# Multiple Key 