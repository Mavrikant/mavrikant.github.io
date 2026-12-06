---
title: "Long Now Saati: On Bin Yıl Çalışacak Bir Saat ve Uzun Vadeli Düşünmek"
subtitle: "The Clock of the Long Now: Time and Responsibility"
background: "/img/posts/long-now-saati-cover.webp"
date: '2026-12-06 09:00:00'
layout: post
lang: tr
mermaid: true
categories: [muhendislik]
tags: [sistem-muhendisligi, yazilim-muhendisligi]
---

Batı Teksas'ta, Sierra Diablo dağlarının içine oyulmuş yaklaşık 150 metre derinliğinde bir kuyuya dev bir mekanik saat kuruluyor. Fikir sahibinin ilk tarifiyle: yılda bir kez tık diyecek, yüzyıl kolu yüz yılda bir ilerleyecek, guguk kuşu bin yılda bir çıkacak. Tasarım ömrü 10.000 yıl. Bu ölçüyü biraz yerine oturtmak için: bugünden 10.000 yıl geriye gittiğimizde tarımın yeni başladığı, yazının henüz icat edilmediği bir dünyaya varıyoruz.

Saat, Long Now Foundation'ın projesi. Fikrin hikâyesini ve arkasındaki düşünceyi vakfın kurucularından Stewart Brand 1999'da yayımlanan *The Clock of the Long Now: Time and Responsibility* kitabında anlatıyor. Bu yazıda önce saatin kendisini özetliyorum, ardından kitabın ana fikirlerini ve vakfın yıllardır üzerinde çalıştığı konuları ele alıyorum. Son bölümde de asıl soruya geliyorum: ömrü bizden uzun olan problemlerle nasıl baş edilir ve bundan mühendisliğe ne kalır?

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

İlk prototip 31 Aralık 1999'da çalışmaya başladı; gece yarısı tarih göstergesi 01999'dan 02000'e döndü ve çan iki kez çaldı. Bugün Londra'daki Science Museum'da duruyor. Tam ölçekli saat Jeff Bezos'un arazisinde ve onun finansmanıyla inşa ediliyor. Kuyunun kazısı 2011'de tamamlandı, ilk büyük parçalar 2018'de yeraltında monte edildi, çanlar ilk kez 2022'de çaldı ve saat 2025 yaz gündönümünde kendini ilk kez güneşe göre ayarladı. 2026 itibarıyla devreye alma çalışmaları sürüyor.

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

## Vakfın Üzerinde Çalıştığı Konular

Saat vakfın simgesi, ama tek işi değil. Kitabın çıkışından bu yana geçen sürede Long Now, aynı fikri farklı alanlarda deneyen bir dizi projeye ve bunları anlatan uzun soluklu bir blog ve seminer arşivine dönüştü.

- **Rosetta Projesi:** Dillerin büyük kısmının bu yüzyılda kaybolma riskine karşı bir arşiv. En bilinen ürünü, avuç içi büyüklüğünde bir nikel disk. Üzerine 1.500'den fazla dilde 13.000'den fazla sayfa mikroskobik olarak kazınmış. Okumak için bir dosya formatına ya da yazılıma değil, yalnızca yeterince güçlü bir merceğe ihtiyaç var. Dijital karanlık çağa verilmiş analog bir cevap.
- **Long Bets:** Uzun vadeli tahminleri hesap verebilir kılmak için kurulmuş bir bahis platformu. Tahminini yazıyorsun, gerekçeni açıklıyorsun, karşına biri çıkıyor ve kazanılan para bir hayır kurumuna gidiyor. En ünlüsü Warren Buffett'ın 2008'de girdiği bahis: on yıl sonunda sıradan bir S&P 500 endeks fonu, seçilmiş hedge fonlardan daha fazla kazandıracak. Buffett 2017'de açık farkla kazandı. Sitedeki ilk bahis ise hâlâ açık: Mitch Kapor ile Ray Kurzweil, bir makinenin 2029'a kadar Turing testini geçip geçemeyeceği üzerine iddiaya girmiş durumda.
- **Uzun vadeli düşünme seminerleri:** 2003'ten beri süren konuşma serisi. Konular iklimden dilbilime, şehirlerin ömründen yıldızlararası yolculuğa uzanıyor; ortak payda, konuşmacının meseleye yüzyıllar ölçeğinde bakması.
- **Manual for Civilization:** "Uygarlığı yeniden kurmak ya da sürdürmek için hangi kitaplar gerekir?" sorusundan çıkan, birkaç bin ciltlik bir kütüphane. Vakfın San Francisco'daki mekânı The Interval'da duruyor.
- **Revive & Restore:** Biyoteknolojiyi nesli tükenen ya da tükenmek üzere olan türler için kullanmayı araştıran, ilk dört yılını vakfın çatısı altında geçirmiş bir girişim.

Blogda işlenen temaların çoğu bu projelerin etrafında dönüyor: dijital koruma ve formatların ömrü, uzun ömürlü kurumlar, nükleer atık sahalarını on bin yıl sonrasının insanına nasıl anlatacağımız, iklim ve derin zaman, eski ağaçlar ve yavaş büyüyen şeyler.

## Uzun Vadeli Problemler ve Çözümler

Buraya kadarki kısım kolayca "güzel bir sanat projesi" diye dosyalanabilir. Oysa ömrü onu tasarlayanlardan uzun olan sistemler mühendisliğin gündelik gerçeği ve bu problemlerin bir kısmı hâlihazırda masamızda duruyor.

### Zamanı kısa sanmanın bedeli

Y2K, yılı iki haneyle saklama kararının faturasıydı. Kararı verenler kötü mühendis değildi; bellek pahalıydı ve yazdıkları kodun otuz yıl sonra hâlâ çalışacağına kimse ihtimal vermiyordu. Aynı hatanın yenileri sırada bekliyor. İşaretli 32 bitlik `time_t` 19 Ocak 2038'de taşacak. GPS'in 10 bitlik hafta sayacı her 1024 haftada bir sıfırlanıyor; 1999'da ve 2019'da sıfırlandı, her seferinde hazırlıksız yakalanan alıcılar oldu.

Havacılıkta bu daha da belirgin. B-52 ilk uçuşunu 1952'de yaptı ve 2050'lere kadar hizmette kalması planlanıyor; aynı ailenin üç kuşağının bu uçakta görev yaptığı örnekler var. Voyager 1 1977'de fırlatıldı ve kırk dokuz yıl sonra hâlâ Dünya'ya sinyal gönderiyor; bugün arızalarını gidermeye çalışan ekip, onu tasarlayanların bıraktığı dokümanlarla çalışıyor. Bir aviyonik ürünün tasarım ömrü rahatlıkla otuz kırk yılı bulur. O süre içinde üzerindeki işlemci üretimden kalkar, derleyicisi desteklenmez olur, onu yazanlar başka işlere geçer.

Buradan çıkan dersler basit ve hepsi Hillis'in listesinde var:

- **Ömür varsayımını yaz.** "Bu sistem ne kadar yaşayacak?" sorusunun cevabı bir gereksinim olmalı. Çoğu zaman doğru cevap, ilk tahminin birkaç katıdır.
- **Şeffaflığı kurnazlığa tercih et.** On yıl sonra kodu okuyacak kişi senin bağlamına sahip olmayacak. Düz ve sıkıcı çözüm, zekice ve kapalı olandan uzun yaşar.
- **Bakım yapılabilirliği tasarla.** Hillis'in "Bronz Çağı teknolojisiyle onarılabilsin" ölçütünün bizdeki karşılığı, sistemin on yıl sonra bulunabilecek araçlarla derlenebilmesi, test edilebilmesi ve onarılabilmesidir. Parça ve araç eskimesini (*obsolescence*) baştan planlamak bunun parçası.
- **Açık formatlara yaslan.** Düz metin, belgelenmiş protokoller, standart arayüzler. Rosetta diskinin dersi: okumak için gereken altyapı ne kadar azsa bilgi o kadar uzun yaşar.

### Süreklilik malzemede değil süreçte

Uzun ömür için akla ilk gelen strateji dayanıklı malzemedir: granit, nikel, titanyum. İkinci ve çoğu zaman daha başarılı strateji ise sürekli yenilemedir. Kitapta da geçen Japonya'daki İse Tapınağı yaklaşık 1.300 yıldır her yirmi yılda bir, yan parseldeki boş arsaya sıfırdan yeniden inşa ediliyor. Ahşap bina yirmi yıldan uzun yaşamıyor, ama tapınak ve onu inşa etmeyi bilen ustalar yaşıyor. Yirmi yıl, bir ustanın bilgisini çırağa aktarması için tam yeterli bir süre.

Yazılımda dayanıklı malzeme diye bir şey yok, o yüzden bizim için tek seçenek bu. Bir kod tabanını yaşatan şey depoda duran dosyalar değil, onu derleyebilen, anlayan ve değiştirebilen insanların varlığıdır. Düzenli derleme, düzenli sürüm, düzenli göç ve kuşaklar arası bilgi aktarımı; bunlar yazılımın İse Tapınağı'dır. On yıl dokunulmamış bir sistem "kararlı" değildir, yalnızca onu bilen kimse kalmamıştır.

### Geleceğe mesaj bırakmak

Bazı problemlerin ömrü kurumların ömrünü de aşar. Nükleer atık bunun en net örneği. ABD'deki WIPP deposunda sahanın tehlikesini anlatacak işaretler 10.000 yıllık düzenleyici süre gözetilerek tasarlanıyor; saatin ufkuyla aynı rakam. Finlandiya'daki Onkalo deposunun ise atığı 100.000 yıl boyunca yalıtması gerekiyor. O kadar süre sonra bugünkü dillerin hiçbiri konuşulmuyor olacak. Buna karşı önerilenler arasında taş anıtlar, çok dilli yazıtlar, resimli anlatımlar ve hatta bilgiyi kuşaktan kuşağa taşıyacak ritüeller var.

Aynı ailenin daha iyimser üyeleri de var: dünyanın tohum çeşitliliğini kutup buzulunun altında saklayan Svalbard Küresel Tohum Deposu ve açık kaynak kodun bir kopyasını aynı adada filme basıp saklayan arşivler. Hepsinin ortak tasarım kararı aynı: okuyucunun bizim altyapımıza sahip olduğunu varsayma.

### Teşvikleri uzatmak

Uzun vadeli problemlerin çoğu teknik değil, teşvik problemidir. Maliyet bugün ödenir, fayda başkasına ve çok sonra gelir. Brand'in ve vakfın önerdiği araçlar mütevazı ama işe yarar türden:

- **Hesap verebilir tahmin.** Long Bets'in yaptığı gibi, tahmini yazıya dökmek, tarihe bağlamak ve ucuna bir şey koymak. Proje ölçeğinde bunun karşılığı, tasarım kararlarını gerekçesiyle kaydetmek ve yıllar sonra dönüp bakmaktır.
- **Seçenekleri açık tutmak.** Geleceği tahmin edemeyiz, ama geri dönüşü olmayan kararları geciktirebilir ve azaltabiliriz. Yıldönümü odalarını boş bırakmak bunun mimarideki karşılığı.
- **Yavaş katmanlara yatırım.** Altyapı, standartlar, dokümantasyon ve eğitim hiçbir çeyrekte öne çıkmaz, ama on yılın sonunda farkı onlar yaratır.
- **Uzun görüşlü kurumlar.** Vakfın kendisi için koyduğu ilkeler arasında sabrı ödüllendirmek, bütün tarafları dikkate almak ve rakiplerle ittifak kurmak var. Bin yıl yaşayacak bir kurum kimseyle kalıcı düşman olmayı göze alamaz.

## Kapanış

Saatin kendisi hiçbir problemi çözmüyor. İklimi düzeltmiyor, nükleer atığı gömmüyor, tek satır kod yazmıyor. Yaptığı tek şey ölçeği değiştirmek. Apollo astronotlarının uzaydan çektiği Dünya fotoğrafı da hiçbir çevre problemini çözmemişti, ama o fotoğraftan sonra gezegeni tek bir bütün olarak düşünmek kolaylaştı. Brand, saatin aynı işi zaman için yapmasını umuyor.

Benim kitaptan aldığım pratik ders daha küçük. Bir tasarım kararı verirken "bu, yazdığım kişiden uzun yaşarsa ne olur?" diye sormak. Cevap çoğu zaman bir alanı iki hane geniş tutmak, bir kararın gerekçesini yazmak ya da bir arayüzü olduğundan biraz daha sade bırakmak kadar ucuz. İki haneli yıl alanını seçen mühendisler de bu soruyu sorsalar muhtemelen aynı kararı vermezlerdi.

---

## Kaynaklar

- Stewart Brand, *The Clock of the Long Now: Time and Responsibility*, Basic Books, 1999.
- Danny Hillis, "The Millennium Clock", *Wired*, 1995: <https://longnow.org/essays/millennium-clock/>
- Long Now Foundation: <https://longnow.org>
- 10.000 Yıl Saati: <https://longnow.org/clock/>
- Rosetta Projesi: <https://rosettaproject.org>
- Long Bets: <https://longbets.org>
- Stewart Brand, "Pace Layering: How Complex Systems Learn and Keep Learning": <https://longnow.org/ideas/pace-layers/>
- Brian Eno, "The Big Here and Long Now": <https://longnow.org/ideas/the-big-here-and-long-now/>
- Kevin Kelly, "Clock in the Mountain": <https://longnow.org/ideas/02011/06/16/clock-in-the-mountain>
