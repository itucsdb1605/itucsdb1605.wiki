# **Ara Aşama 5**

Bu aşamada grup tablosu oluşturuldu ve iş ilanları için kullanılan jobs tablosuna id dış anahtarı ile bağlandı. Grupları Görüntüleme, Ekleme, Silme, Güncelleme işlemleri için örnek sayfalar aşağıda gösterilmiştir:

## Grupları Görüntüleme

![](https://web.itu.edu.tr/cobanmus15/grupview.png)
## Yeni Grup Oluşturma

![](https://web.itu.edu.tr/cobanmus15/groupcreate.png)
## Grupları Güncelleştirme

![](https://web.itu.edu.tr/cobanmus15/update1.png)

![](https://web.itu.edu.tr/cobanmus15/update2.png)
## Grupları Silme

![](https://web.itu.edu.tr/cobanmus15/delete1.png)

![](https://web.itu.edu.tr/cobanmus15/deletelast.png)


# **Ara Aşama 4**

## İş İlanları Görüntüleme

Sitedeki navigation bardan iş ilanlarına tıklandığında ilk olarak veritabanındaki bütün iş ilanları tablo olarak aşağıdaki şekilde kullanıcıya gösterilmektedir.
![JobView](https://web.itu.edu.tr/cobanmus15/goruntule.png)

## İş İlanı Ekleme

![JobAdd1](https://web.itu.edu.tr/cobanmus15/ekle1.png)
İş İlanı sayfasındaki 2. sekme yeni iş ilanı ekleme imkanı sunuyor. Bunun için kullanıcıdan Şirket İsmi, Pozisyon ve Maaş bilgisi alınıyor ve iş ilanının id'si serial olduğu için otomatik üretiliyor.
Örnek ekran görüntüsü:
![JobAdd2](https://web.itu.edu.tr/cobanmus15/ekle2.png)
Ekle butonuna basıldığında girilen değerler veritabanına ekleniyor ve ilk sayfaya otomatik yönlendirme yaparak veritabanındaki güncel iş ilanları ekrana bastırılıyor.
![JobAdd3](https://web.itu.edu.tr/cobanmus15/ekle3.png)

## İş İlanı Güncelleme

![JobUpdate1](https://web.itu.edu.tr/cobanmus15/guncelle2.png)
İş ilanı güncelleme kısmında veritabanından bütün kayıtlar alınarak tablo oluşturuluyor, her satırın sonuna güncelle butonu ekleniyor. Bu şekilde kullanıcı güncellemek istediği kaydın satırındaki güncelle butonuna basarak o kaydın güncelleme sayfasına gidiyor.

![JobUpdate2](https://web.itu.edu.tr/cobanmus15/guncelle3.png)
Bu sayfaya bir önceki sayfadan iş ilanının idsi ile erişiliyor ve bu id'ye karşılık gelen değerler veritabanından çekilerek kullanıcıya o kaydın eski değerleri gösteriliyor. Bu değerler silinerek yeni değerleri girdikten sonra güncelle butonuna basılarak o kayıt güncelleniyor.

## İş İlanı Silme

![JobDelete1](https://web.itu.edu.tr/cobanmus15/sil1.png)
İş ilanı silme kısmında yine veritabanından bütün kayıtlar çekilerek bir tablo oluşturuluyor ve her satırda en son sütunda bir checkbox yer alıyor ve kullanıcı silmek istediği kayıtların satırlarındaki checkboxlara basıp en son sil butonuna bastığında checkboxı seçili bütün kayıtlar veritabanından siliniyor ve yeni hali tekrar aynı sayfada gösteriliyor.
![JobDelete2](https://web.itu.edu.tr/cobanmus15/sil2.png)




-------------

# **Ara Aşama 2**

## Taban Sayfa Şablonu

![Navigation Bar](https://web.itu.edu.tr/cobanmus15/navbar.png)

İlk olarak kullanıcı giriş yaptıktan sonraki sayfalar için her sayfada ortak bulunacak kısımları belirledik, bunlar navbar ve footerdı. Navbar için bootstrapin _navbar_, _navbar-inverse_ ve _navbar-fixed-top_ classlarından yararlandık. Bunlar sırayla navigation bar oluşturmak, siyah renkte olması ve ekranda aşağı yukarı gidilse bile navbarın en tepede sabit kalmasını sağladı. Navigation barda bütün alanı kaplamamak için kategoriler ve kullanıcı işlemleri için 2 dropdown kullandık ve ek olarak kullanıcı mesajlarına kolaylıkla erişebilsin diye mesajlar kısmı ekledik. Footerda ise şirket ismi, zaman bilgisi kısımları ekledik.

Projede benim sorumluluğumda olan başlıklar: **İş İlanları**, **Mesajlar** ve **Gruplar**.

## İş İlanları

![Is Ilanlari](https://web.itu.edu.tr/cobanmus15/job.png)

İş ilanları sayfasında iş ilanı eklemek, ilanları görmek ve belirli bir ilanı silmek için bootstrapin _nav_, _nav-tabs_ ve _nav-justified_ classlarını kullanarak opsiyonlar ekledim. 
![Is Ilanlari Bolumleri](https://web.itu.edu.tr/cobanmus15/ub2.png)

Şu an için bütün kullanıcılara açık olsa da database kısmı eklendiğinde iş ilanı ekleme ve silme yetkisi sadece o ilanla ilgili şirkete verilecektir.

## Mesajlar

![Mesajlar](https://web.itu.edu.tr/cobanmus15/mesajlar.png)

Mesajlar sayfasında iş ilanlarına benzer bir şekilde bootstrapin _nav_, _nav-tabs_ ve _nav-justified_ classları kullanılarak oluşturulan _mesaj gönder_, _gelen kutusu_ ve _gönderilenler_ kısımları yer almakta. Mesaj gönder kısmı navigation bardaki mesajlara tıklanıldığında görünecek default sayfa. Burada alıcının kullanıcı adı benzersiz olacağı için kolaylıkla database kısmında bulup ilgili mesajı o kullanıcıya iletmeyi hedeflemekteyim. Ayrıca kullanıcıya sayfaya gitmeden de bilgi vermek adına gelen mesaj sayısını bootstrapin _badge_ classı ile ekledim. Şu an için placeholder olarak 3 duruyor, database bağlantısı ile doğru sayıyı daha sonra ekleyeceğim.

## Gruplar

![Gruplar](https://web.itu.edu.tr/cobanmus15/grup.png)

Gruplar sayfasında her kullanıcının yeni bir grup ekleme ve bütün grupları görüntüleme yetkisi bulunmakta. Grup silme yetkisini sadece yönetici üye(ler)e vermek için üst bara eklemek yerine grubun içine ekleyeceğim.