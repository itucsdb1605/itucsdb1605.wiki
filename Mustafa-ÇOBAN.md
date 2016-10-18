# Ara Aşama 2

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