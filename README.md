# Enbika
İngilizce oyunu (eski adları: Tikabo, SentenceCraft). Adres: https://enbika.com/

## Tanıtım sayfası
`tanitim/` klasörü öğrenci, veli ve öğretmen için tanıtım sayfasıdır: https://enbika.com/tanitim/ . Resimler oyunun gerçek ekranlarıdır, içindeki öğrenci adları uydurmadır. İki video vardır: `video-ogretmen.mp4` (öğretmenler) ve `video-veli.mp4` (veliler ve öğrenciler).

## Türkçe açıklama ve veli sayfası
Sorular İngilizcedir. Öğrenci isterse karttaki "Türkçe" düğmesi yönergeyi Türkçe açıklar (`index.html` içinde `trhelp` bölümü). Yeni bir yönerge eklenince oradaki `TITLES` listesine karşılığını yazın. Öğretmenin tahtada kullandığı bölümlerde bu düğme yoktur.
Ana menüdeki kutuların İngilizce ve Türkçe açıklamaları `index.html` içindeki `WHAT` listesindedir. Menüye yeni bir bölüm eklenince oraya da bir satır yazın.
`veli/` klasörü veliler için tamamen Türkçe bilgi sayfasıdır: https://enbika.com/veli/

## 4. sınıf
4. sınıfta yalnızca Wordbika vardır: 10 ünite, her ünitede 30 kelime (`index.html` içinde `GRADE 4 UNITS`, sesler `voice-words-g4u1.dat` … `voice-words-g4u10.dat`). Kitap gelecek yıl değişecek.
4. sınıf için "Class theme" seçmek isteyen öğretmenin tablosunda yeni `google-sheet/Code.gs` bulunmalıdır. Gerisi eski betikle de çalışır.

## Öğrenci girişi ve kayıt
Öğrenciler kendi koduyla girer. Liste, kodlar ve sonuçlar öğretmenin Google tablosunda durur; bu depoya öğrenci bilgisi konmaz.
Tablonun betiği: `google-sheet/Code.gs`. Betik değişince: Apps Script > Dağıt > Dağıtımları yönet > Düzenle > Yeni sürüm (adres aynı kalır).

## Başka öğretmenler (küçük deneme grubu)
Tablonun sahibi: Teacher page > "Teachers" ile öğretmen ekler, sistem giriş kodu verir. O öğretmen Teacher page > "My classes and codes" ile sınıfını açar, adları yapıştırır, öğrenci kodlarını kart olarak yazdırır (A4'e 10, 15, 20 ya da 30 kart). Her öğretmen yalnız kendi öğrencilerini görür. Yalnız ad ve soyadın ilk harfi kaydedilir. Bilgiler aynı Google tablosunda `Teachers` ve `Class lists` sayfalarındadır.

## Deneme bağlantısı
https://enbika.com/?deneme : başka okullardaki öğretmenler ve öğrencileri için. Kod ve isim istemez, bütün sınıflar ve bölümler açıktır, hiçbir sonuç kaydedilmez, Teacher page görünmez; çıktı alma ("Print tests and words") ana menüdedir. Videolardaki kısa adresi: https://enbika.com/dene (`dene/` klasörü).

## Ana ekran simgesi
`manifest.webmanifest` ve `icon-*.png` dosyaları telefondaki simgeyi ve tam ekran açılışı sağlar. İnternetsiz kopya (service worker) bilerek yoktur, böylece eski sürüm takılı kalmaz.

## Yazdırma (test ve kelime kâğıdı)
Teacher page > "Print tests and words". Program `index.html` içinde `f_print` bölümündedir; soruları ve kelimeleri oyunun kendi listelerinden alır, yeni soru ya da kelime eklenince kâğıtlara kendiliğinden girer.

## Grammar (dilbilgisi)
`grammar/` klasöründe her konunun slaytı, videosu ve konu özeti vardır. Hangi temada hangi konuların olduğu `index.html` içindeki `GRAMMAR` listesindedir; konusu olmayan tema "soon" görünür, sonunda 1 olan konunun videosu henüz yoktur. Bu bölümde sonuç kaydedilmez. Videolardaki sesler yapay zekâ ile üretilmiştir.

## My path
Koduyla giren öğrenci önce kendi yolunu görür: kelimeler, cümle kurma, yanlışlar, test. Testte 10 soruda 7 doğru o temayı bitirir; altında kalırsa önce yanlışlar ve zor kelimeler gelir. Bütün bölümler "All activities" altında durur; sınıfın temasından sonraki temalar orada kilitlidir. Her sınıfın teması Teacher page'de "Where are your classes now?" altından seçilir ve Google tablosunda "Class themes" sayfasında saklanır (yeni `google-sheet/Code.gs` gerekir).

## Telif
© 2026 Ali Kaytan. Tüm hakları saklıdır.

Oyunun özgün kısımları (soru seçimi ve düzeni, özgün cümleler, tasarım) izinsiz kopyalanamaz, değiştirilip yayımlanamaz ve satılamaz. Öğrenciler, veliler ve öğretmenler oyunu kendi adresinden ücretsiz oynayabilir. Başka bir kullanım için önce izin isteyin.

Ders kitaplarından ve Millî Eğitim Bakanlığı kaynaklarından gelen kısımlar kendi sahiplerinindir; bunlar üzerinde hak iddia edilmez. Üçüncü taraf parçalar (yazı tipi, ses modeli gibi) kendi lisanslarına bağlıdır.

*All rights reserved. The original parts of this game may not be copied, republished or sold without permission. Textbook, ministry and third-party material belongs to its owners.*

## Google'da görünme
Ana sayfanın Google'da çıkan başlığı ve açıklaması `index.html` dosyasının başındadır, bilerek Türkçedir. `sitemap.xml` Google'a üç sayfayı bildirir (oyun, tanıtım, veliler). Yeni bir tanıtım sayfası eklenince oraya da yazın.

## Alan adı
`CNAME` dosyası siteyi enbika.com adresine bağlar, silmeyin. DNS kayıtları Porkbun'dadır. Eski adres (alikaytanenglish.github.io/tikabo) GitHub tarafından buraya yönlendirilir.
