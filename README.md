# LGS Masası

> **Yeni: Hasan** (`hasan.html`). Her dili A1'den C2'ye öğreten, kendi yapay zekası olan bir dil uygulaması. İçinde satranç dersleri de var.
>
> - **Diller:** Listede 46 dil var. Listede olmayan bir dili de adını yazarak ekleyebilirsin. Açıklama dili (Türkçe, İngilizce ya da başka bir dil) ayrıca seçilir.
> - **Seviyeler:** A1, A2, B1, B2, C1 ve C2. Her seviyede 6 ünite, her ünitede 4 ders, Hasan'la bir konuşma ve bir ünite sınavı var. 18 soruluk seviye testiyle nereden başlayacağını bulabilirsin.
> - **Dersler:** 7 alıştırma türü var: seçme, kelime kartlarıyla çeviri, dinleme, eşleştirme, boşluk doldurma, yazma ve sesli söyleme. Hasan her dersi senin dilin ve seviyen için yazar. Yanlış cevapta "Neden?" diye sorabilirsin. Can, XP, gün serisi, günlük hedef ve rozetler de var.
> - **Konuş:** Hasan'la senaryolu ya da serbest sohbet edebilir, kendi senaryonu yazabilirsin. Hasan her mesajını düzeltir, daha doğal söyleyişi gösterir ve sonunda puan verir.
> - **Tekrar:** Öğrendiğin kelimeler bir deftere birikir. Zamanı gelenler tekrar sorulur, hataların ayrıca çalışılır.
> - **Satranç:** 6 bölümde 21 ders var: taşlar, taş alma, şah ve mat, rok, geçerken alma, terfi, çatal, açmaz, iki hamlede mat, piyon savaşı ve vezirle mat. Sonra 5 zorluk seviyesinde Hasan'a karşı oynayabilirsin (geri al, ipucu, "Hasan'a sor"). Satranç motoru dosyanın içindedir ve internetsiz çalışır.
> - **Yapay zeka:** Uygulama claude.ai'de Artifact olarak açıldığında, açan kişinin kendi Claude hesabını kullanır. Sunucu ya da API anahtarı gerekmez. Sesli okuma ve mikrofonla dinleme de oradan gelir. Tarayıcıda dosyayı doğrudan açarsan yapay zeka kapalı olur. O durumda satranç, tekrar ve İngilizce, Almanca, İspanyolca, Fransızca, İtalyanca ve Türkçe için hazır A1 dersleri çalışır.
> - İlerleme `localStorage` alanında saklanır. Claude'da açıkken hesabına da kaydedilir, böylece başka cihazda kaldığın yerden devam edersin.
>
> **Matematik Savaşı** (`matematik-savasi.html`). Matematik öğreten, 2.5D, sevimli çizimli bir savaş oyunu. Tek dosyadır, tarayıcıda açman yeterli.
>
> - **Başlangıç:** Zorluk (Kolay / Orta / Zor), sınıf (5–8) ve rakip (Bot ya da 2. oyuncu) seçilir. Zorluk arttıkça botun birimleri daha çok cana sahip olur, daha çok hasar verir ve daha hızlı ateş eder.
> - **Ordu:** 10 askerle başlarsın. Bayrağı sürükleyerek (ya da WASD / oklarla) savaş hattını ayarlarsın. Oyuncu 1 **R**, Oyuncu 2 **H** tuşuyla saldırıyı başlatır ya da durdurur.
> - **Kartlar:** 10 asker, 10 mini tank, 5 güçlü tank, 5 uçak ve bombardıman. Her kart, seçilen sınıfın konularından bir soruyla açılır; sonraki kartların soruları daha zordur. Yanlış cevapta askerlerinden biri kaçar. 2 kişilik modda yalnızca asker, güçlü tank ve uçak kartları vardır.
> - **2 kişilik oyun sonu:** Kaybeden komutana animasyonlu 10 çürük yumurta atılır.
> - **Özelleştirme:** Asker rengi, askeri boyama (boya askerin dışına taşmaz) ve bayrak çizimi (fırça, kova, yıldız/kalp damgası, renk paleti, geri al, temizle).
> - **Ayarlar:** Tablet modunda dokunmatik butonlar görünür. Bilgisayar modunda ekran sade kalır ve klavye yeterlidir. Müzik ve efekt sesi açılıp kapatılabilir.
> - Müzik ve sesler Web Audio ile üretilir; dışarıdan yalnızca yazı tipi yüklenir. Özelleştirme ve ayarlar `localStorage` alanında saklanır.

8. sınıf öğrencileri için LGS çalışma uygulaması. Tek bir `index.html` dosyasıdır; kurulum gerektirmez, tarayıcıda açman yeterli.

## Özellikler

- **Kılıç Yolu (oyun):** Şövalyen yolda yürür; her canavar bir LGS sorusu taşır. Doğru cevap kılıç darbesi, yanlış cevap can kaybı. Kombo puanı, altın toplama (zıpla), her 8 canavarda 3 soruluk Sınav Canavarı ve rekor.
- **Panel:** LGS'ye kalan gün, günlük soru hedefi, çalışma serisi, son 14 gün, derslere göre doğru oranı, tekrar edilmesi gereken zayıf konular, son denemeler.
- **Soru Çöz:** Ders/konu seçerek test çöz; her sorudan sonra doğru cevap ve açıklama. Klavye ile A/B/C/D ve Enter.
- **Tahta:** Elle soru yazıp çözmek için çizim tahtası: kalem, fosforlu kalem, silgi, 5 renk, 3 kalınlık, geri al/yinele (Ctrl+Z / Ctrl+Y), kareli/çizgili/noktalı zemin, çoklu sayfa ve tam ekran. Bankadan soru getirilebilir ya da Soru Çöz ve Yanlışlarım'daki "Tahtada çöz" düğmesiyle bir soru tahtaya gönderilebilir.
- **Deneme:** LGS ders dağılımına göre 27 soruluk, 45 dakikalık mini deneme; optik cevap kâğıdı, D/Y/B/net tablosu, tahmini puan ve cevap anahtarı.
- **Yanlışlarım:** Yanlış yaptığın sorular birikir; doğru cevaplayınca listeden çıkar.
- **Konu Takibi:** 6 dersin 8. sınıf üniteleri; bitirdiklerini işaretle, konu bazında başarını gör.
- **Net Hesapla:** Doğru/yanlış sayılarından net (3 yanlış 1 doğruyu götürür) ve yaklaşık LGS puanı.
- **Pomodoro:** 25 dk çalışma / 5 dk mola sayacı.

Soru bankasında MEB'in [LGS Çalışma Kitapları Seti](https://odsgm.meb.gov.tr/www/lgs-calisma-kitaplari-seti/icerik/1583)'nden 2025-2026 Merkezî Sınav'ın şekil gerektirmeyen 58 sorusu da var (cevaplar MEB cevap anahtarından; açıklamalar bu uygulamaya ait). Bu sorular "MEB · LGS 2026" etiketiyle gösterilir.

İlerleme tarayıcının `localStorage` alanında saklanır. Soru eklemek için `index.html` içindeki `Q` dizisine aynı biçimde yeni nesneler eklemen yeterli.

> Tahmini puan; Türkçe, Matematik ve Fen netlerinin 4, diğer derslerin 1 katsayıyla ağırlıklandırılmasıyla 100–500 aralığında yaklaşık olarak hesaplanır. Gerçek LGS puanı o yılın ortalamalarına göre değişir.
