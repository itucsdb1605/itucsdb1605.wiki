# Ara Aşama 2

Projenin bu aşamasında öncelikle oluşturulacak site için takım olarak bir genel şablon hazırladık, daha sonra ise bireysel olarak kendi görev dağılımımız ile alakalı olan sayfaları projeye ekledik. Ben de daha önce yaptığımız görev dağılımına göre "Üniversiteler" ve "Şirketler" sayfalarını oluşturup, projeye ekledim.

### Ana Sayfa
Bu sayfada tipik bir sosyal medya sitesinin gerektirdiği özelliklere sahip, her kullanıcının rahatlıkla kullanabileceği şekilde bir şablon hazırlamaya çalıştık. Şablon (üst kısımdaki bar ve alt kısımdaki footer gibi) diğer tüm sayfalarda da bütünlüğü sağlaması bakımından kullanıldı.

![anasayfa](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/anasayfa.png)

### Üniversiteler Sayfası
Bu sayfada sitede yer alacak üniversiteler hakkında çeşitli bilgiler (Mezunlar, lokasyon, öğrenci sayısı vb.) yer alacak. Ayrıca bu bilgiler ekleme, çıkarma veya arama gibi fonksiyonlar ile değiştirilebilir olacak. Şimdilik örnek olarak iki tane veri ekleyerek gösterdim.
![Üniversite-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/uni1.png)

![Üniversite-2](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/uni2.png)

### Şirketler Sayfası
Bu sayfada sitede yer alacak şirketler hakkında çeşitli bilgiler (Çalışanlar, lokasyon, çalışan sayısı vb.) yer alacak. Ayrıca bu bilgiler ekleme, çıkarma veya arama gibi fonksiyonlar ile değiştirilebilir olacak. Şimdilik örnek olarak iki tane veri ekleyerek gösterdim.

![Şirket-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/sirket1.png)

![Şirket-2](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/sirket2.png)

# Ara Aşama 4

###Ekleme
**Gösterildiği gibi formdaki tüm değerler girildiğinde tablolara ekleme işleme yapılır. Tablo oluşturulurken 42 değer initialize edildiğinden dolayı ilk eklenen satır 43. satır olur.**


![add-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/add1.png)

**Eklenen satırı görmek için seç işleminde 43 id değeri girilirse:**


![select-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sec1.png)

**Sonuç ekranı şu şekilde olur:**


![addselect-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/addsec.png)

###Silme

**Silme İşlemi için örneğin az önce eklediğimiz satırı yani 43 id değeri girilirse:**


![delete-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sil1.png)


**Daha sonra silinen aynı id değeri tekrar seçilirse satır silindiği için hata sayfası döner:**


![select-2](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sec1.png)

![delete-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/404.png)


###Güncelleme

**Güncelleme işlemi için örneğin 10 id değerli satırı kullanmak istersek ilk hali şu şekildedir:**


![select-3](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sec10.png)

![update-1](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/secg%C3%BCn.png)


**Daha sonra 10 id değerli bu üniversiteyi şekildeki gibi güncellersek yeni sonuç ekranı da aşağıdaki gibi olur.**

![update-2](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/g%C3%BCncel2.png)

![select-4](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sec10.png)

![select-4](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/g%C3%BCncelsec.png)



# Ara Aşama 5

###Ekleme
**Formdaki tüm değerler girildiğinde tablolara ekleme işleme yapılır. Tablo oluşturulurken 42 değer initialize edildiğinden dolayı ilk eklenen satır 43. satır olur. Bu aşamada ekleme için üniversitenin türünü elle girmesi yerine radio button'dan seçmesi değişikliği yapıldı** 

![add-select](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/ekle-sec.png)


###Seçme
**Seçme işleminde ise eskisinde olan kullanıcıdan id değeri istenerek yapılan seçme işlemi kaldırıldı. Bunun yerine arayüz, üniversitenin şehrine ve türüne göre seçme yapılabilmesini sağlayacak şekilde güncellendi.**

**Örneğin: İstanbul'daki "Devlet" üniversitelerini seçersek açılacak olan yeni sayfa şu şekilde olur:**
 
![select](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/secme-ekrani.png)


![delete-update](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sil-guncelle.png)

### Silme
**Silme işlemi id kullanarak değil, her üniversite için tablonun ilgili satırına bir checkbox konularak bu checkbox'ın durumuna göre yapıldı. Silinmek istenen üniversiteler işaretlenmeli ve tablonun altındaki "Sil" butonuna basılarak silme işlemi gerçekleştirilmelidir. Bu şekilde aynı anda birden fazla kayıtta silinebilir**

![delete](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/sil.png)

###Güncelle
**Güncelleme işlemi ise yine öncekinden farklı olarak arayüzsel olarak değiştirildi. Tabloda her üniversite için ilgili satıra bir "Güncelle" linki koyuldu. Güncellenmek istenen üniversitenin linkine tıklandığında yeni bir pencerede güncelleme ekranı açılır ve yeni bilgiler girilerek "Güncelle" butonuna basıldığında yeni hali tablonun son satırına güncellemiş halde eklenmiş olur.**

![update](https://github.com/itucsdb1605/itucsdb1605/blob/master/static/images/gunc_ekrani.png)

###NOT: EKLEME VE SEÇME İŞLEMLERİNDE DENEME YAPARKEN INPUT OLARAK GİRİLEN ŞEHİR İSİMLERİNİN İLK HARFLERİNİN BÜYÜK HARFLE YAZILMASI GEREKMEKTEDİR.
