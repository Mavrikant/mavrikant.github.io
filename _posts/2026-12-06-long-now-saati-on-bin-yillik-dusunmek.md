---
title: "Long Now Saati: On Bin Yıl Çalışacak Bir Saat ve Uzun Vadeli Düşünmek"
subtitle: "The Clock of the Long Now: Time and Responsibility"
background: "/img/posts/long-now-saati-cover.webp"
date: '2026-12-06 09:00:00'
layout: post
lang: tr
mermaid: true
categories: [muhendislik]
tags: [sistem-muhendisligi, aviyonik, yazilim-muhendisligi]
---

Batı Teksas'ta, Sierra Diablo dağlarının içine oyulmuş yaklaşık 150 metre derinliğinde bir kuyuya dev bir mekanik saat kuruluyor. Fikir sahibinin ilk tarifiyle: yılda bir kez tık diyecek, yüzyıl kolu yüz yılda bir ilerleyecek, guguk kuşu bin yılda bir çıkacak. Tasarım ömrü 10.000 yıl. Bu ölçüyü biraz yerine oturtmak için: bugünden 10.000 yıl geriye gittiğimizde tarımın yeni başladığı, yazının henüz icat edilmediği bir dünyaya varıyoruz.

Saat, Long Now Foundation'ın projesi. Fikrin hikâyesini ve arkasındaki düşünceyi vakfın kurucularından Stewart Brand 1999'da yayımlanan *The Clock of the Long Now: Time and Responsibility* kitabında anlatıyor. Bu yazıda önce saatin kendisini özetliyorum, ardından kitabın ana fikirlerini ele alıyorum. Yazının ağırlığı ise sonraki bölümlerde: ömrü onu tasarlayanlardan uzun olan sistemler nasıl tasarlanır ve bundan aviyoniğe, sistem mühendisliğine ne kalır?

---

## Saat Fikri

Fikir, paralel bilgisayarların öncülerinden Danny Hillis'e ait. Hillis 1995'te yazdığı kısa bir denemede çocukluğundan beri geleceğin hep binyıl dönümünde bittiğini, kendisi yaşlandıkça o sınırın hiç ilerlemediğini, yani geleceğin hayatı boyunca her yıl bir yıl kısaldığını anlatır. Buna karşı önerdiği şey bir fikir kitabı ya da manifesto değil, bir makinedir: insanı kendi ömrünün ötesini düşünmeye zorlayacak kadar yavaş ve uzun ömürlü bir saat.

1996'da Hillis, Stewart Brand, müzisyen Brian Eno, Kevin Kelly ve birkaç kişi daha bu fikrin etrafında bir vakıf kurdu. "Long Now" adını Eno koydu. 1978'de New York'a taşındığında insanların "burası" derken kendi dört duvarının içini kastettiğini, kimsenin de iki yıl sonrasını düşünecek vakti olmadığını fark etmiş, buna "Küçük Burası" ve "Kısa Şimdi" adını vermişti. Karşısına koyduğu ifade "Büyük Burası ve Uzun Şimdi" (*The Big Here and Long Now*) oldu.

Neden 10.000 yıl? Çünkü uygarlığın bugüne kadarki yaşı aşağı yukarı bu kadar; saat, uygarlığın geçmişine eşit uzunlukta bir geleceği ölçecek. Vakıf yılları da beş haneli yazıyor: 02026. Baştaki sıfır, sekiz bin yıl sonra karşılaşılacak Y10K problemine karşı konmuş bir hatırlatma. Y2K için milyarlarca dolar harcamış bir meslekten gelenler olarak bu espriye hakkını vermek gerek.

### On bin yıl için tasarım gereksinimleri

Hillis saati tasarlarken beş ilke koyar. Liste, bir sistem gereksinim dokümanının üst seviye maddelerine şaşırtıcı derecede benziyor:

| İlke | Anlamı | Saatteki karşılığı |
|---|---|---|
| **Uzun ömür** (*longevity*) | Makul bakımla 10.000 yıl doğru çalışmalı | Paslanmaz çelik, titanyum, yağ gerektirmeyen seramik rulmanlar |
| **Bakım yapılabilirlik** (*maintainability*) | Bronz Çağı teknolojisiyle bile onarılabilmeli | Elle sökülüp takılabilen, elle yeniden üretilebilen parçalar |
| **Şeffaflık** (*transparency*) | Nasıl çalıştığı durup bakarak anlaşılabilmeli | Kapalı kutu yok, elektronik yok, bütün mekanizma açıkta |
| **Evrilebilirlik** (*evolvability*) | Zaman içinde iyileştirilebilmeli | İçeriği sonradan belirlenecek nişler ve göstergeler |
| **Ölçeklenebilirlik** (*scalability*) | Masa üstü boyutunda da dağ boyutunda da yapılabilmeli | Önce prototipler, sonra tam ölçekli saat |

Bu ilkelerin tasarıma etkisi çok somut. Saatte elektronik yok, çünkü on bin yıl sonra onu anlayacak ve onaracak birinin elinde bugünün yarı iletken tedarik zinciri olmayacak. Zamanı tutan şey on saniyede bir salınan titanyum bir sarkaç, saymayı yapan ise Hillis'in tasarladığı mekanik bir ikili bilgisayar: dişli ve pimlerden oluşan bir seri toplayıcı. Sarkaç ne kadar iyi olursa olsun binlerce yılda kayacağı için saat kendini güneşe göre düzeltiyor. Yaz gündönümü civarında öğle vakti kuyudan aşağı inen güneş ışığı bir mekanizmayı tetikliyor ve saati güneş öğlesine eşitliyor. Bir tür mekanik NTP.

Enerji iki kaynaktan geliyor. Zaman tutma kısmı gündüz ile gece arasındaki sıcaklık farkından besleniyor, yani kimse gelmese de saat saymaya devam ediyor. Kadranı güncellemek ve çanları çaldırmak ise ziyaretçinin işi: saati kuran kişi, kadranın son ziyaretçinin bıraktığı tarihten bugüne doğru ilerlediğini izliyor. Saat zamanı her durumda biliyor ama yalnızca biri sorduğunda gösteriyor.

Çanların hikâyesi de güzel. Brian Eno, Hillis ile birlikte on çan için bir sıralama algoritması geliştirdi. On çan 10! = 3.628.800 farklı sırayla çalınabilir; 10.000 yılda ise yaklaşık 3,65 milyon gün var. Vakfın verdiği rakam 3,5 milyondan fazla benzersiz dizi; yani saat 10.000 yıl boyunca her gün farklı bir melodi çalabiliyor ve hiçbirini tekrar etmiyor.

Evrilebilirlik ilkesinin izleri de mekânda görülüyor. Ana mağaranın yanında, zamana dair işaretlerin biriktirileceği bir dizi küçük niş oyulmuş; vakıf içeriklerinin sürpriz olacağını söylemekle yetiniyor. Saatin yıldönümü göstergeleri de var: ikinci prototip, yıllık yıldönümü göstergesi olarak tasarlanan bir gezegen modeliydi (*orrery*).

İlk prototip 31 Aralık 1999'da çalışmaya başladı; gece yarısı tarih göstergesi 01999'dan 02000'e döndü ve çan iki kez çaldı. Bugün Londra'daki Science Museum'da duruyor. Tam ölçekli saatin arazisini ve finansmanını Jeff Bezos sağlıyor; 2011'de açıklanan bütçe 42 milyon dolar, güncel bir toplam maliyet ise yayımlanmadı. Kuyunun kazısı 2011'de tamamlandı, ilk büyük parçalar 2018'de yeraltında monte edildi, çanlar ilk kez 2022'de çaldı ve saat 2025 yaz gündönümünde kendini ilk kez güneşe göre ayarladı. 2026 itibarıyla devreye alma çalışmaları sürüyor.

## Kitabın Ana Fikirleri

Brand'in kitabı saatin teknik dokümanı değil. Kısa bölümlerden oluşan, saatin neden yapılmaya değer olduğunu anlatan bir deneme derlemesi. Teşhisi şu: teknolojinin ivmesi, piyasaların çeyreklik ufku, seçim döngüleri ve çoklu görev alışkanlığı uygarlığın dikkat süresini tehlikeli ölçüde kısaltıyor. Çözüm önerisi ise bir düzeltici mekanizma: uzun vadeyi düşünmeyi kolaylaştıran, hatta olağan hâle getiren bir mit ya da makine.

### Kairos ve kronos

Brand, Yunancadaki iki zaman kavramıyla başlar. *Kairos* fırsat anıdır, doğru zamanda yapılan hamledir. *Kronos* ise kesintisiz akan, ölçülen zamandır. Kairos zekice olanın, kronos bilgece olanın zamanıdır. Kitabın bütün derdi, kairos'a kilitlenmiş bir kültüre kronos'u hatırlatmaktır.

### Altı zaman ölçeği

Kitapta Freeman Dyson'dan alınan bir çerçeve var. Dyson'a göre türümüzün kaderi altı ayrı zaman ölçeğinde hayatta kalma zorunluluğuyla şekillenir ve her ölçeğin birimi farklıdır:

| Zaman ölçeği | Hayatta kalması gereken birim |
|---|---|
| Yıllar | Birey |
| On yıllar | Aile |
| Yüzyıllar | Kabile ya da ulus |
| Binyıllar | Kültür |
| On binyıllar | Tür |
| Çağlar (*eons*) | Gezegendeki yaşamın tamamı |

İnsan bu ölçeklerin hepsinin talebine aynı anda cevap vermeye çalışan bir canlıdır. İç çatışmalarımızın önemli bir kısmı da buradan gelir: bireyin bu yılki çıkarı ile ailenin, ulusun ya da türün uzun vadedeki çıkarı çoğu zaman aynı yönü göstermez.

### Hız katmanları

Kitabın en çok alıntılanan fikri *pace layers*, yani hız katmanları. Brand'e göre sağlam bir uygarlık farklı hızlarda değişen altı katmandan oluşur:

<div class="mermaid">
flowchart TB
    M["MODA / SANAT<br/>en hızlı"] --> T["TİCARET"]
    T --> A["ALTYAPI"]
    A --> Y["YÖNETİŞİM"]
    Y --> K["KÜLTÜR"]
    K --> D["DOĞA<br/>en yavaş"]
    style M fill:#fde0e0,stroke:#c0392b,stroke-width:2px
    style T fill:#fdebd0,stroke:#d68910,stroke-width:2px
    style A fill:#fcf3cf,stroke:#b7950b,stroke-width:2px
    style Y fill:#d5f0d5,stroke:#2e7d32,stroke-width:2px
    style K fill:#d6eaf8,stroke:#2874a6,stroke-width:2px
    style D fill:#e8eef7,stroke:#4a6fa5,stroke-width:2px
</div>

Katmanlar arasındaki iş bölümünü Brand birkaç kısa cümleyle özetler: hızlı olan öğrenir, yavaş olan hatırlar. Hızlı olan önerir, yavaş olan karara bağlar. Hızlı katmanlar bütün dikkati çeker, yavaş katmanlar bütün gücü elinde tutar.

Sistemin dayanıklılığı bu hız farkından gelir. Hızlı katmanlar yenilik dener ve şokları emer, yavaş katmanlar süreklilik sağlar ve hızlıların savrulmasını sınırlar. Sorun, bir katman başka bir katmanın hızında çalışmaya zorlandığında çıkar. Ticaret kendi hızını altyapıya ya da yönetişime dayattığında köprüler çeyreklik bilançoya göre bakım görmeye başlar. Yönetişim ticaretin yerine geçmeye kalktığında ise yenilik durur.

Yazılımcıya bu şema tanıdık gelecektir. Kullanıcı arayüzü moda hızında, iş kuralları ticaret hızında değişir. Veri modeli, protokoller ve dosya formatları ise altyapıdır; bir kez yerleştiklerinde onlarca yıl kalırlar. İyi bir mimari hızlı değişenle yavaş değişeni aynı modüle koymaz. Brand aynı gözlemi daha önce binalar için yapmıştı (*How Buildings Learn*): bir binanın mobilyası, tesisatı, taşıyıcı sistemi ve arsası farklı hızlarda eskir ve iyi binalar bu katmanların birbirinden bağımsız değişmesine izin verir.

### Dijital karanlık çağ

Kitabın 1999'da yazıldığı düşünülürse en isabetli bölümlerinden biri dijital belleğin kırılganlığı üzerinedir. Brand'in bilgisayar bilimci Jeff Rothenberg'den aktardığı espri şöyle: dijital bilgi sonsuza kadar yaşar ya da beş yıl, hangisi önce gelirse. Bitler bozulmadan kopyalanabilir ama onları okuyacak donanım, işletim sistemi, dosya formatı ve uygulama zincirinin tamamı ayakta kalmak zorundadır. Bin yıllık bir parşömeni bugün okuyabiliyoruz, yirmi beş yıllık bir disketi ise çoğumuz okuyamıyoruz. Brand bunun, geride en çok veriyi üreten ama en az iz bırakan dönem olma riskini taşıdığını söyler.

### Sonsuz oyun

Brand, James Carse'ın sonlu ve sonsuz oyun ayrımını da ödünç alır. Sonlu oyun kazanmak için oynanır ve biter. Sonsuz oyunun amacı ise oyunun sürmesidir; kurallar da oyun devam edebilsin diye değişir. Uzun vadeli sorumluluk dediğimiz şey, uygarlığı sonsuz bir oyun olarak görmek ve seçenekleri gelecek kuşaklar için açık tutmaktır. Jonas Salk'ın, vakfın da sık sık andığı sorusu aynı fikri tek cümleye indirir: iyi atalar mıyız?

Hillis'in saat denemesinde de anlattığı meşhur meşe kirişleri hikâyesi buraya bağlanır. Anlatıya göre Oxford'daki New College'ın yemek salonunun dev meşe kirişleri yüzyıllar sonra çürüdüğünde, kolej arazisine tam da bu gün için vaktiyle meşe dikilmiş olduğu ortaya çıkar. Hikâye Gregory Bateson'dan geliyor ve gerçek değil: kolejin arşivcisi onu açıkça "mit" olarak niteliyor. Yine de sorduğu soru yerinde: bugün hangi kurum beş yüz yıl sonraki bakım ihtiyacı için ağaç dikiyor?

## Vakfın Diğer İşleri

Saat vakfın simgesi, ama tek işi değil. Aynı fikri başka alanlarda deneyen iki projesi bu yazının konusuyla doğrudan ilgili.

**Rosetta Projesi**, dijital karanlık çağa verilmiş analog bir cevap. Avuç içi büyüklüğünde bir nikel diskin üzerine 1.500'den fazla dilde 13.000'den fazla sayfa mikroskobik olarak kazınmış. Okumak için bir dosya formatına ya da yazılıma değil, yalnızca yeterince güçlü bir merceğe ihtiyaç var.

**Long Bets** ise uzun vadeli tahminleri hesap verebilir kılmak için kurulmuş bir bahis platformu: tahminini ve gerekçeni yazıyorsun, karşına biri çıkıyor, kazanılan para bir hayır kurumuna gidiyor. Sitedeki ilk bahis 2002'den beri açık: Mitch Kapor ile Ray Kurzweil, bir makinenin 2029'a kadar Turing testini geçip geçemeyeceği üzerine iddiaya girmiş durumda. Büyük dil modelleri kısa sohbetlerde insanlardan ayırt edilemez hâle geldi, ama bahis henüz sonuçlanmadı. Çünkü iki taraf "Turing testi"nin ne olduğunu baştan yazıya dökmüş: birkaç dakikalık sohbet değil, hakemlerin her adayla saatlerce görüştüğü bir sınav. İyi yazılmış bir gereksinimin, yirmi yıl sonra çıkacak tartışmayı nasıl önlediğine güzel bir örnek.

## Tasarlayanından Uzun Yaşayan Sistemler

Buraya kadarki kısım kolayca "güzel bir sanat projesi" diye dosyalanabilir. Oysa ömrü onu tasarlayanlardan uzun olan sistemler mühendisliğin gündelik gerçeği. Saatin on bin yıllık ufku bu problemi abartarak görünür kılıyor, ama aynı problem otuz yıllık bir ufukta da bütün ağırlığıyla var: sistemi tasarlayan kişi, sistem hâlâ çalışırken ortada olmayacak.

### Zamanı kısa sanmanın bedeli

Y2K, yılı iki haneyle saklama kararının faturasıydı. Kararı verenler kötü mühendis değildi; bellek pahalıydı ve yazdıkları kodun otuz yıl sonra hâlâ çalışacağına kimse ihtimal vermiyordu. Aynı hatanın yenileri sırada bekliyor. İşaretli 32 bitlik `time_t` 19 Ocak 2038'de taşacak. GPS'in 10 bitlik hafta sayacı her 1024 haftada bir sıfırlanıyor; 1999'da ve 2019'da sıfırlandı, her seferinde hazırlıksız yakalanan alıcılar oldu.

Bu hataların ortak yanı teknik değil. Hepsinde tasarımcı, sistemin ömrünü kendi ufkuyla sınırlı varsaydı ve bu varsayımı hiçbir yere yazmadı. Sistemler ise neredeyse her zaman beklenenden uzun yaşar, çünkü çalışan bir şeyi değiştirmek pahalı ve risklidir.

Havacılık ve uzay bunun en uç örneklerini veriyor. B-52 ilk uçuşunu 1952'de yaptı ve 2050'lere kadar hizmette kalması planlanıyor; aynı ailenin üç kuşağının bu uçakta görev yaptığı örnekler var. Voyager 1 1977'de fırlatıldı ve kırk dokuz yıl sonra hâlâ Dünya'ya sinyal gönderiyor. 2023'teki arızasında mühendisler onlarca yıllık dokümanlara döndüler ve bozulan bellek bölgesindeki kodu, bir ışık gününe yakın uzaklıktaki bilgisayarda başka bir yere taşıdılar. O bilgisayarı tasarlayanların çoğu artık hayatta değil; onarımı mümkün kılan şey geride bıraktıkları kâğıtlardı.

### Sistem yaşarken neler kaybolur

Uzun ömürlü bir sistemde donanım en son eskiyen şeydir. Ondan önce, çevresindeki her şey birer birer çekilir:

| Ne kaybolur | Kabaca ne zaman | Sonucu |
|---|---|---|
| Tasarım gerekçesi | İlk yıllar | "Neden böyle yapılmış?" sorusunun cevabı kalmaz; kimse dokunmaya cesaret edemez |
| Ekip | 5-10 yıl | Yazılı olmayan bilgi (*tacit knowledge*) ekiple birlikte gider |
| Geliştirme araçları | 10-15 yıl | Derleyici, işletim sistemi ve lisans sunucusu desteklenmez olur |
| Test altyapısı | 10-20 yıl | Test düzeneği bozulur, yedek parçası bulunmaz; değişiklik doğrulanamaz |
| Parçalar ve tedarikçiler | 10-20 yıl | Bileşen üretimden kalkar, üreticisi el değiştirir ya da kapanır |
| Kullanım ortamı | Sürekli | Sistem, tasarlanmadığı görevlerde ve koşullarda kullanılmaya başlar |

Tablonun son satırı en sinsi olanı. Bir sistem yeterince uzun yaşarsa, mutlaka tasarımcısının aklından geçmeyen bir bağlamda kullanılır. Ariane 5'in 1996'daki ilk uçuşu bunun ders kitabı örneği. Ataletsel referans sisteminin yazılımı Ariane 4'ten alınmıştı ve orada yıllarca sorunsuz çalışmıştı. Ariane 5'in yörüngesi farklıydı; yatay hızla ilgili bir değer, 64 bitlik kayan noktadan 16 bitlik tam sayıya çevrilirken taştı ve roket kalkıştan yaklaşık kırk saniye sonra kendini imha etti. Üstelik taşmaya yol açan işlev, Ariane 4'ten kalma bir gereksinim yüzünden çalışıyordu ve Ariane 5'te kalkıştan sonra hiçbir işe yaramıyordu. Kod yanlış değildi. Yanlış olan, kodun içine gömülü ve hiçbir yerde yazmayan "bu değer şu aralığın dışına çıkmaz" varsayımının, onu yazanların bilmediği bir araca taşınmasıydı.

B-52 de aynı hikâyenin başarılı tarafı: yüksek irtifa bombardıman uçağı olarak tasarlandı, yıllar içinde alçak irtifa görevlerine ve seyir füzesi taşıyıcılığına uyarlandı. Bunu mümkün kılan, gövdenin ve sistemlerinin ilk gün gereksiz görünen paylarla tasarlanmış olmasıydı.

### Tanımadığın biri için tasarlamak

Hillis'in beş ilkesi aslında tek bir kabulden çıkar: saati onaracak kişi onu yapanları hiç tanımayacak, onlara soru soramayacak ve muhtemelen onların dilini konuşmayacak. Uzun ömürlü bir sistemi tasarlarken sorulacak soru da budur: bu sistemi benden sonra devralacak yabancının elinde ne olacak?

- **Ömür varsayımını yaz.** "Bu sistem ne kadar yaşayacak?" sorusunun cevabı bir gereksinim olmalı. Çoğu zaman doğru cevap, ilk tahminin birkaç katıdır. Sayaç genişliklerinden tarih formatlarına, bellek aşınmasından sertifika sürelerine kadar pek çok karar bu tek sayıya bağlıdır.
- **Neyi değil, nedenini kaydet.** Kod ve çizim neyin yapıldığını zaten gösterir. Kaybolan şey gerekçedir: hangi seçenekler elendi, hangi varsayım altında, hangi kısıt yüzünden. Ariane 5'i düşüren şey eksik bir "neden" kaydıydı.
- **Varsayımları sınırlarında denetle.** Yazıya dökülmüş bir varsayım iyidir, çalışma zamanında denetlenen bir varsayım daha iyidir. Aralık kontrolleri ve arayüz sözleşmeleri, sistemin yeni bir bağlama taşındığında sessizce değil gürültüyle bozulmasını sağlar.
- **Şeffaflığı kurnazlığa tercih et.** On yıl sonra kodu okuyacak kişi senin bağlamına sahip olmayacak. Düz ve sıkıcı çözüm, zekice ve kapalı olandan uzun yaşar.
- **Sistemi yeniden üretilebilir tut.** Hillis'in "Bronz Çağı teknolojisiyle onarılabilsin" ölçütünün bizdeki karşılığı, sistemin on yıl sonra bulunabilecek araçlarla derlenebilmesi, test edilebilmesi ve onarılabilmesidir. Araç zincirini ve test düzeneğini ürünün parçası saymak, parça eskimesini (*obsolescence*) baştan planlamak bunun gereği.
- **Açık formatlara yaslan.** Düz metin, belgelenmiş protokoller, standart arayüzler. Rosetta diskinin dersi: okumak için gereken altyapı ne kadar azsa bilgi o kadar uzun yaşar.
- **Pay bırak.** Sistemin gelecekte ne için kullanılacağını bilemezsin, ama bir şeyler ekleneceğini bilirsin. İşlemci, bellek, güç ve arayüz rezervi, tanımadığın birine bırakılmış seçeneklerdir.
- **Devri planla.** Ekip değişimi bir kaza değil, takvimi belli bir olaydır. Bilgi aktarımını proje planına iş kalemi olarak koymak, en ucuz risk azaltma yöntemlerinden biri.

### Süreklilik malzemede değil süreçte

Uzun ömür için akla ilk gelen strateji dayanıklı malzemedir: granit, nikel, titanyum. İkinci ve çoğu zaman daha başarılı strateji ise sürekli yenilemedir. Kitapta da geçen Japonya'daki İse Tapınağı yaklaşık 1.300 yıldır her yirmi yılda bir, yan parseldeki boş arsaya sıfırdan yeniden inşa ediliyor. Ahşap bina yirmi yıldan uzun yaşamıyor, ama tapınak ve onu inşa etmeyi bilen ustalar yaşıyor. Yirmi yıl, bir ustanın bilgisini çırağa aktarması için tam yeterli bir süre.

Yazılımda dayanıklı malzeme diye bir şey yok, o yüzden bizim için tek seçenek bu. Bir kod tabanını yaşatan şey depoda duran dosyalar değil, onu derleyebilen, anlayan ve değiştirebilen insanların varlığıdır. Düzenli derleme, düzenli sürüm, düzenli göç ve kuşaklar arası bilgi aktarımı; bunlar yazılımın İse Tapınağı'dır. On yıl dokunulmamış bir sistem "kararlı" değildir, yalnızca onu bilen kimse kalmamıştır.

### Geleceğe mesaj bırakmak

Bazı problemlerin ömrü kurumların ömrünü de aşar. Nükleer atık bunun en net örneği. ABD'deki WIPP deposunda sahanın tehlikesini anlatacak işaretler 10.000 yıllık düzenleyici süre gözetilerek tasarlanıyor; saatin ufkuyla aynı rakam. Finlandiya'daki Onkalo deposunun ise atığı 100.000 yıl boyunca yalıtması gerekiyor. O kadar süre sonra bugünkü dillerin hiçbiri konuşulmuyor olacak. Buna karşı önerilenler arasında taş anıtlar, çok dilli yazıtlar, resimli anlatımlar ve hatta bilgiyi kuşaktan kuşağa taşıyacak ritüeller var.

Aynı ailenin daha iyimser üyeleri de var: dünyanın tohum çeşitliliğini kutup buzulunun altında saklayan Svalbard Küresel Tohum Deposu ve açık kaynak kodun bir kopyasını aynı adada filme basıp saklayan arşivler. Hepsinin ortak tasarım kararı aynı: okuyucunun bizim altyapımıza sahip olduğunu varsayma.

### Teşvikleri uzatmak

Uzun vadeli problemlerin çoğu teknik değil, teşvik problemidir. Maliyet bugün ödenir, fayda başkasına ve çok sonra gelir. Brand'in ve vakfın önerdiği araçlar mütevazı ama işe yarar türden:

- **Hesap verebilir tahmin.** Long Bets'in yaptığı gibi, tahmini yazıya dökmek, tarihe bağlamak ve ucuna bir şey koymak. Proje ölçeğinde bunun karşılığı, tasarım kararlarını gerekçesiyle kaydetmek ve yıllar sonra dönüp bakmaktır.
- **Seçenekleri açık tutmak.** Geleceği tahmin edemeyiz, ama geri dönüşü olmayan kararları geciktirebilir ve azaltabiliriz. Saatteki nişlerin içeriğini baştan belirlememek bunun mimarideki karşılığı.
- **Yavaş katmanlara yatırım.** Altyapı, standartlar, dokümantasyon ve eğitim hiçbir çeyrekte öne çıkmaz, ama on yılın sonunda farkı onlar yaratır.
- **Uzun görüşlü kurumlar.** Vakfın kendisi için koyduğu ilkeler arasında sabrı ödüllendirmek, bütün tarafları dikkate almak ve rakiplerle ittifak kurmak var. Bin yıl yaşayacak bir kurum kimseyle kalıcı düşman olmayı göze alamaz.

## Aviyonik ve Sistem Mühendisliği Açısından

Aviyonik, bu kitabı okurken en çok tanıdık gelen alan. Bir uçak programının geliştirilmesi on yılı bulabilir, ardından otuz kırk yıl, bazen çok daha uzun süre hizmet verir. Bu sürenin tamamında sistemin doğru çalışması beklenir: sivil sertifikasyonda felaketle sonuçlanabilecek bir arıza durumu için kabul edilen olasılık, uçuş saati başına milyarda bir (10⁻⁹) mertebesindedir. Yani hem geliştirme hem kullanım ömrü uzun, hata payı ise çok küçük. Saatin tasarımcılarının karşılaştığı problem ölçek olarak farklı, tür olarak aynı.

### Bir aviyonik sistemin hız katmanları

Brand'in şeması aviyonik bir sisteme neredeyse birebir uyarlanabiliyor. Her katman farklı hızda değişir ve değiştirilmesinin maliyeti aşağı indikçe artar:

| Katman | Değişim hızı | Örnek |
|---|---|---|
| Konfigürasyon ve görev verisi | Haftalar, aylar | Veritabanları, parametre tabloları, seyrüsefer verisi |
| Uygulama yazılımı | Aylar, yıllar | İşlev güncellemeleri, yeni modlar |
| Platform yazılımı | Yıllar | İşletim sistemi, sürücüler, ara katman |
| Donanım | On yıllar | İşlemci kartı, LRU, güç ve soğutma |
| Arayüz standartları | Kuşaklar | 1970'lerde tanımlanan ARINC 429 ve MIL-STD-1553 hâlâ uçuyor |
| Hava aracı ve sertifikasyon temeli | Platformun ömrü | Gövde, kablolama, tip sertifikası |

Geliştirme verimliliğinin büyük kısmı bu katmanların birbirine karışmamasına bağlı. Sık değişecek bir parametre uygulama kodunun içine gömülmüşse her değişiklik yeniden doğrulama ve yeniden sertifikasyon faturası çıkarır. Aynı parametre ayrı yüklenebilen bir konfigürasyon tablosundaysa etkisi sınırlı kalır. Entegre modüler aviyonik (IMA) ve ARINC 653 bölümlemesinin arkasındaki fikir de budur: uygulamaları birbirinden ve platformdan yalıtmak, böylece birinde yapılan değişikliğin diğerlerini yeniden doğrulamayı gerektirmemesini sağlamak. Bu konunun yazılım tarafını [Coupling Dengesi]({% post_url 2026-06-04-coupling-dengesi %}) yazısında ele almıştım.

Brand'in uyarısı burada da geçerli: hızlı katmanın temposu yavaş katmana dayatıldığında sistem bozulur. Takvim baskısıyla arayüz kontrol dokümanını "sonra düzeltiriz" diye geçmek, ticaretin hızını altyapıya dayatmaktır. Bedeli entegrasyonda ve sonraki her güncellemede ödenir.

### Kitaptan geliştirme sürecine taşınabilecek fikirler

Kitap bir mühendislik el kitabı değil, ama içindeki fikirlerin bir kısmı uzun soluklu bir geliştirme sürecine doğrudan uygulanabiliyor.

**Hızlı olan önerir, yavaş olan karara bağlar.** Kitabın en bilinen cümlesi aynı zamanda iyi bir süreç tarifi. Prototip, model ve simülasyon hızlı katmandır; ucuz denenir, ucuz çöpe atılır. Gereksinim temel çizgisi (*baseline*), arayüz tanımları ve konfigürasyon kontrolü yavaş katmandır; değişikliği yavaş ve bilinçli kabul eder. Verimsizlik iki katman yer değiştirdiğinde başlar: gereksinimler her hafta değişiyorsa ya da tek satırlık bir deneme için haftalarca onay bekleniyorsa. [Sistem mühendisliğinin]({% post_url 2026-05-26-sistem-muhendisligi-nedir %}) V modeli de aynı şeyi söyler: hatayı sol kolda, yani ucuz ve hızlı olduğu yerde yakalamak.

**Önce küçüğünü yap.** Hillis'in ölçeklenebilirlik ilkesi boşuna konmamış. Dağdaki saatten önce masa üstü prototipler yapıldı ve her biri tasarımın bir parçasını sınadı: ilki zaman tutma ve sayma mekanizmasını, ikincisi gezegen göstergesini. Texas'taki saat bile başlangıçta Nevada'da yapılması düşünülen saatin prototipi olarak tasarlanmıştı. Aviyonikteki karşılığı model tabanlı tasarım, masa üstü entegrasyon ve donanım çevrimde testlerdir. Riski en pahalı aşamadan, yani uçak üstü entegrasyondan ve uçuş testinden önce almak, takvimin en büyük sigortasıdır.

**Şeffaflık doğrulamayı ucuzlatır.** Saatte kapalı kutu yok, çünkü anlaşılamayan şey onarılamaz. Emniyet kritik yazılımda bunun karşılığı çok somut: DO-178C kapsamında maliyetin büyük kısmı kod yazmaya değil, kodun doğru olduğunu göstermeye gider. Basit, izlenebilir ve gözden geçirilebilir bir tasarım, her doğrulama turunda kendini geri öder. Zekice ama kapalı bir çözüm ise her gözden geçirmede, her yapısal kapsama analizinde ve her personel değişiminde yeniden fatura keser.

**Tek bir geleceğe göre tasarlama.** Brand, uzun vadede tahmine güvenmek yerine senaryolarla çalışmayı önerir: birbirinden çok farklı birkaç geleceği ciddiye al ve hepsinde ayakta kalan stratejiyi seç. Yukarıda sözünü ettiğim büyüme payı bunun mühendislikteki karşılığıdır: ilk gün israf gibi görünür, on beşinci yıldaki modernizasyonda ise projeyi mümkün kılan şey olur.

**Güvenilir olanla doğru olanı birleştir.** Saatin zaman tutma mimarisi iyi bir sistem mühendisliği örneği. Sarkaç yavaş ve dayanıklıdır ama zamanla kayar; güneş ise çok doğrudur ama bulutlu günlerde yoktur. Saat ikisini birleştirir: sürekli çalışan ama kayan bir kaynağı, ara sıra gelen ama doğru bir referansla düzeltir. Seyrüsefer mühendisleri bu yapıyı hemen tanır; ataletsel sistem ile GPS'in birleştirilmesi aynı fikirdir ve arkasındaki matematik [Kalman filtresidir]({% post_url 2026-06-02-kalman-filtresi %}).

**Arızasızlığı sadelikle ve düşük stresle kazan.** Saat az parçayla, yavaş hareketle ve yağlama gerektirmeyen yataklarla çalışır; aşınacak şey ne kadar azsa arıza o kadar azdır. Aviyonikte de güvenilirliğin büyük kısmı test aşamasında değil tasarım aşamasında kazanılır: bileşenleri sınır değerlerinin altında çalıştırmak (*derating*), parça sayısını azaltmak, arıza modlarını baştan analiz etmek. Hizmet ömrü boyunca hata yapmama hedefi, sonradan eklenen bir özellik olamaz.

## Kapanış

Saatin kendisi hiçbir problemi çözmüyor. İklimi düzeltmiyor, nükleer atığı gömmüyor, tek satır kod yazmıyor. Yaptığı tek şey ölçeği değiştirmek. Apollo astronotlarının uzaydan çektiği Dünya fotoğrafı da hiçbir çevre problemini çözmemişti, ama o fotoğraftan sonra gezegeni tek bir bütün olarak düşünmek kolaylaştı. Brand, saatin aynı işi zaman için yapmasını umuyor.

Benim kitaptan aldığım pratik ders daha küçük. Bir tasarım kararı verirken "bu, yazdığım kişiden uzun yaşarsa ne olur?" diye sormak. Cevap çoğu zaman bir alanı iki hane geniş tutmak, bir kararın gerekçesini yazmak ya da bir arayüzü olduğundan biraz daha sade bırakmak kadar ucuz. İki haneli yıl alanını seçen mühendisler de bu soruyu sorsalar muhtemelen aynı kararı vermezlerdi.

---

## Kaynaklar

- Stewart Brand, *The Clock of the Long Now: Time and Responsibility*, Basic Books, 1999.
- Danny Hillis, "The Millennium Clock", *Wired*, 1995: <https://longnow.org/essays/millennium-clock/>
- Danny Hillis, 10.000 Yıl Saati hakkında sık sorulan sorular: <https://longnow.org/clock/faq/>
- Long Now Foundation: <https://longnow.org>
- 10.000 Yıl Saati: <https://longnow.org/clock/>
- Rosetta Projesi: <https://rosettaproject.org>
- Long Bets: <https://longbets.org>
- Ariane 501 soruşturma kurulu raporu, ESA, 1996: <https://www.esa.int/Newsroom/Press_Releases/Ariane_501_-_Presentation_of_Inquiry_Board_report>
- NASA, Voyager 1 arıza güncellemesi, Nisan 2024: <https://science.nasa.gov/blogs/voyager/2024/04/04/engineers-pinpoint-cause-of-voyager-1-issue-are-working-on-solution/>
- Stewart Brand, "Pace Layering: How Complex Systems Learn and Keep Learning": <https://longnow.org/ideas/pace-layers/>
- Brian Eno, "The Big Here and Long Now": <https://longnow.org/ideas/the-big-here-and-long-now/>
- Kevin Kelly, "Clock in the Mountain": <https://longnow.org/ideas/02011/06/16/clock-in-the-mountain>
