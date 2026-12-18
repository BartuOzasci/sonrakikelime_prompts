# 🎁 Aralık Advent Calendar — Hediye Kutulu Yılbaşı Takvimi

> **sonraki kelime** prompt arşivi · Aralık ayının her günü için bir hediye kutusu. Kutuya dokun, kutu sallansın, kapağı fırlasın, içinden günün sürprizi çıksın. Instagram'da ekran kaydıyla paylaşmak için tasarlanmış, tek dosyalık animasyonlu bir advent takvimi.

## Ne üretir?

Tek bir `.html` dosyası. Kurulum, hesap ya da API anahtarı gerekmez. Telefonda dikey ekran için tasarlanmıştır; bilgisayarda da çalışır.

- **31 hediye kutusu:** Her biri farklı ambalaj kâğıdı, kurdele ve fiyonkla. Kutular karışık sırada dizilir. 24 Aralık uzun yassı bir kutu, 31 Aralık büyük altın final kutusu.
- **Açılış animasyonu:** Kutu sesli sallanır, kapak fiyonguyla yukarı fırlar, içinden ışık hüzmeleriyle günün emojisi yükselir.
- **Her güne ayrı efekt:** Konfeti, roketli havai fişek, kalpler, yıldız patlaması, kar fırtınası, altın tozu. 31 Aralık'ta hepsi birden.
- **Günün mesajı:** Hediye kartı şeklinde bir pencerede başlık, daktiloyla yazılan mesaj ve küçük bir görev.
- **Tarih kilidi:** Günü gelmemiş kutular soluk ve kilitli; dokununca "hayır" der gibi sallanır. Bugünün kutusu altın renkte parlar.
- **Atmosfer:** Kuzey ışıkları, parlayan yıldızlar, kayan yıldız, yağan kar, karlı tepeler, sallanan yılbaşı süsleri.
- **Ses:** Web Audio ile üretilen çan melodileri ve patlama sesleri (dosya gerekmez).
- **Yeni yıl geri sayımı** ve açılan hediye sayısını gösteren ilerleme çubuğu.
- **Demo modu:** Video çekerken tüm kutuları açabilmek için.

## Nasıl kullanılır?

1. Aşağıdaki promptu kopyalayıp Claude'a (veya kod yazabilen başka bir yapay zekâya) yapıştır.
2. Gelen `.html` dosyasını telefonunda veya tarayıcıda aç.
3. Instagram için: alttaki **🔓 Demo** butonunu aç, ekran kaydını başlat ve kutuları sırayla aç. **↺ Sıfırla** ile çekimi baştan alabilirsin.
4. Linkle paylaşmak istersen dosyayı Netlify Drop, Vercel veya GitHub Pages'e yükle.

Mesajları, renkleri ya da hesap adını değiştirmek için promptun sonundaki **"Kişiselleştirme"** bölümünü düzenle.

---

## Prompt

```text
Tek bir HTML dosyası olarak "Aralık Advent Calendar" adında, Türkçe arayüzlü, animasyonlu bir advent takvimi yaz. Instagram'da ekran kaydıyla paylaşılacak, bu yüzden dikey telefon ekranında (414×896) çok etkileyici görünmeli. Dosya kendi kendine yetsin: CSS ve JavaScript aynı dosyada, framework yok (saf HTML/CSS/JS, Canvas 2D, Web Audio API). Sadece Google Fonts'tan "Fraunces" (başlıklar ve numaralar, 600/900, italik dahil) ve "Outfit" (gövde, 300-800) yüklensin.

GENEL TASARIM
- Gece teması: body arka planı radial-gradient (#1c2766 → #121a45 → #070b1f). Renkler: altın #f6c860, açık altın #ffe9a8, kırmızı #d63a4a, yeşil #1f8a62, krem #fff6e6, mürekkep #1b1430.
- İçerik ortada, max-width 560px, mobil öncelikli.
- Katmanlar (arkadan öne): (1) üç büyük bulanık renk lekesiyle "kuzey ışıkları" (#2ee6a6, #6b5cff, #ff4f8b; filter blur 60px, mix-blend-mode screen, 17-26 sn'de yavaşça kayan animasyon); (2) yıldız canvas'ı: parlayıp sönen küçük yıldızlar ve ara sıra çapraz kayan bir yıldız; (3) kar canvas'ı: salınarak düşen kar taneleri; (4) ekranın altında SVG ile üç katmanlı karlı tepeler; (5) içerik; (6) en önde efekt canvas'ı (pointer-events: none).
- Canvas'lar devicePixelRatio'ya (en fazla 2) göre ölçeklensin, resize'da yeniden kurulsun. Tek bir requestAnimationFrame döngüsü hepsini çizsin.
- prefers-reduced-motion'da animasyonlar kapansın.

ÜST KISIM
1. Asılı süsler: başlığın üstünde 8 süs. Her biri ipe asılı, ince beyaz ip + parlak top (radial-gradient ile 3D görünüm, üstte küçük altın başlık) ya da ⭐. Farklı ip uzunlukları, transform-origin üstte, ±7° sallanma animasyonu, her birinin gecikmesi farklı.
2. Küçük harf aralıklı üst etiket: "2026 · 31 GÜN · 31 HEDİYE", iki yanında altın ince çizgiler.
3. Başlık iki satır: üstte italik beyaz "Aralık"; altta büyük kalın altın "Advent Calendar". İkinci satırın harflerini JS ile tek tek span'lere böl: her harf sırayla yukarıdan dönerek düşsün (yaylanan cubic-bezier, harf başına 70 ms gecikme), sonra soldan sağa dalga halinde beyaza dönüp altın ışıkla parlayıp geri dönsün (sonsuz).
4. Alt başlık: "Her gün bir kutu, her kutuda bir sürpriz ✨" (gecikmeli fade-up).
5. Yeni yıla canlı geri sayım: 4 cam efektli kutu (gün/saat/dk/sn, backdrop-filter blur). Değişen rakam küçük bir aşağı kayma animasyonuyla gelsin.
6. İlerleme çubuğu: kırmızı→altın→yeşil kayan gradyan, altında "N / 31 hediye açıldı".

TAKVİM IZGARASI
- 5 sütunlu CSS grid, grid-auto-flow: dense, cam efektli yuvarlak çerçeve. Çerçevenin üst kenarında radial-gradient'lerle yapılmış kar birikintisi.
- 31 gün karışık sırada dizilsin (sabit tohumlu karıştırma, her açılışta aynı sıra).
- 24 Aralık 2 sütun genişliğinde yassı kutu, 31 Aralık 2×2 büyük altın kutu. Toplam 35 hücre = 7 tam satır.
- Kutular sayfa açılırken sırayla aşağıdan zıplayarak belirsin (40 ms aralıkla).

HEDİYE KUTUSU (her gün)
Her kutu bir <button>, container-type: inline-size; boyutlar cqw birimiyle ölçeklensin (yassı kutuda --k: 0.5 çarpanıyla). Parçalar:
- Gövde: alt %60, hafif yuvarlak köşeler, ambalaj kâğıdı gradyanı + üstüne desen (çizgili, puantiyeli vb.) + iç gölge.
- Kapak: gövdeden biraz geniş, daha parlak, altında gölge.
- Dikey kurdele şeridi: gövde ve kapağın ortasından geçer, parlak 3D gradyan.
- Fiyonk: kapağın üstünde iki yaprak (border-radius ile şekillendirilmiş, ortası koyu) ve ortada düğüm.
- Numara etiketi: gövdenin ortasında, kurdelenin üstünde krem renkli, kesikli çerçeveli yuvarlak etiket, hafif eğik, Fraunces 900 numara.
- 8 ambalaj teması (zemin / kurdele): kırmızı/altın, yeşil/kırmızı, lacivert/altın, krem/kırmızı (yeşil çizgili), mor/mint, altın/bordo, mavi/beyaz, pembe/krem. Büyük kutu: koyu altın zemin, kırmızı kurdele.
- Kutunun altında yumuşak oval gölge.
ÖNEMLİ: Hiçbir animasyon parçası komşu kutuların üstüne uzun süre taşmasın; animasyon sırasında açılan kutu z-index ile öne alınsın, uçan parçalar kısa sürede solsun.

KUTU DURUMLARI
- Boşta: her 2,2 saniyede rastgele kapalı ve açılabilir bir kutu "zıplasın" (ezilip yükselme, hafif dönme).
- Hover (sadece hover destekli cihazlarda): kutu hafif yükselsin, kapak ve fiyonk aralanır gibi kalksın, gölge küçülsün.
- Kilitli (tarihi gelmemiş): soluk (saturate .35, brightness .62), etikette küçük 🔒. Dokununca yatay "hayır" sallanması, üstte "⏳ Sabır! Bu hediye N gün sonra açılacak" bildirimi ve kısa iki notalı ses.
- Bugün: kutu altın drop-shadow ile nabız gibi parlasın, altında küçük "BUGÜN" rozeti.
- Açılmış: kapak ve fiyonk yok, gövdenin üstünde koyu oval "kutu ağzı", içinden günün emojisi yarı yarıya görünür ve yavaşça nefes alır gibi büyüyüp küçülür.

AÇILMA SEKANSI (ilk açılış)
1. Kutu 0,55 sn sağa sola sallanıp ezilsin (rattle), aynı anda kısa "tıkırtı" sesi.
2. Kapak yukarı fırlayıp dönerek solsun; fiyonk ondan da yükseğe uçup solsun.
3. Kutunun içinden dönen ışık hüzmeleri (repeating-conic-gradient + radial mask) büyüyüp kaybolsun.
4. Emoji aşağıdan yaylanarak yükselsin (biraz fazla büyüyüp yerine otursun).
5. Kutunun üstünde altın genişleyen halka + günün efekti (aşağıda) + çan melodisi.
6. 1,5 sn sonra mesaj kartı açılsın.
Açılmış bir kutuya tekrar dokununca doğrudan kart açılsın. Açılan günler localStorage'da saklansın.

MESAJ KARTI (modal)
- Arka plan bulanık ve koyulaştırılmış; dışına tıklayınca veya Esc ile kapanır.
- Kart krem gradyan, hafif çapraz çizgili zemin, solda dikey kırmızı kurdele ve köşesinde 🎀. Kart alttan dönerek yaylanarak gelir.
- İçerik: kırmızı hap içinde "18 ARALIK", dönerek gelen ve sonra sallanan dev emoji (tıklanınca konfeti), Fraunces başlık, daktilo efektiyle yazılan mesaj (yanıp sönen imleç), yeşil kesikli kutuda günün görevi, "Kapat ✨" butonu.

EFEKT MOTORU (tek canvas, tek parçacık dizisi)
- confetti: renkli dikdörtgenler, yukarı saçılıp yerçekimiyle düşer, dönerken scaleY ile "kâğıt çevrilme" hissi.
- fireworks: ekranın altından iz bırakarak yükselen 4 roket; hedefte iz bırakan kıvılcımlarla patlar (+ patlama sesi).
- hearts: ❤️💖💗💕 yukarı süzülür + altın toz.
- stars: ⭐✨🌟💫 her yöne patlar.
- snow: ❄️❅❆ patlaması + arka plandaki kar geçici olarak yoğunlaşır.
- gold: parıldayan altın toz + az konfeti.
- mega (31 Aralık): iki köşeden konfeti, 10 havai fişek, 🎉🥳✨🎆🍾 patlaması.
Kıvılcım ve tozlarda globalCompositeOperation "lighter" kullan. Ekrandan çıkan ve ömrü biten parçacıkları sil.

SES (Web Audio, dosya yok)
- Çan: sine osilatörler (frekans ×1, ×2.76, ×5.4), hızlı atak, üstel sönüm.
- Her gün için kısa bir melodi (Jingle Bells motiflerinden esinlenen 3-5 nota).
- Tıkırtı ve patlama: filtrelenmiş beyaz gürültü.
- AudioContext ilk kullanıcı dokunuşunda başlasın.

ALT BAR
Ekranın altında ortalanmış, cam efektli hap: "🔔 Ses" (aç/kapat), "🔓 Demo" (tüm kutuların kilidini açar; URL'ye ?demo eklemek de açar), "↺ Sıfırla" (tüm kutuları yeniden paketler). Aktif butonlar altın zeminli. Durum değişince üstte kısa bir bildirim çıksın. Ses, demo ve açılan günler localStorage'da saklansın (try/catch ile; localStorage yoksa da çalışsın).
Takvimin altında: "takip et → @sonrakikelime".

TARİH MANTIĞI
- Aralık'taysak bugüne kadarki günler açılabilir; Ocak'ta hepsi açık; diğer aylarda hepsi kilitli (demo hariç).
- Geri sayım bir sonraki 1 Ocak 00:00'a.

İÇERİK (31 gün)
Her gün için { emoji, başlık, mesaj (1-2 cümle, sıcak ve esprili), görev, efekt }. Örnek tonlar:
1 ☕ Sıcak Bir Başlangıç (snow) · 2 🧦 Çorap Teorisi (confetti) · 3 💌 Küçük Not (hearts) · 4 🎶 Playlist Zamanı (stars) · 5 🍪 Kurabiye Bahanesi (gold) · 6 🌟 Parlama Günü · 7 📚 Sayfa Çevir · 8 🤖 Yapay Zekâ Molası (fireworks) · 9 🧣 Atkı Sarılması · 10 🎬 Film Gecesi · 11 🌙 Erken Uyku Kulübü · 12 🎨 Karala Bir Şey · 13 🍊 Mandalina Mevsimi · 14 🚶 Kış Yürüyüşü · 15 🎁 Yarı Yol! (fireworks) · 16 💡 Fikir Kıvılcımı · 17 🫖 Çay Muhabbeti · 18 🧩 Bulmaca Modu · 19 📸 Anı Yakala · 20 ❄️ Kar Tanesi Gibi · 21 🌌 En Uzun Gece · 22 🍲 Çorba Terapisi · 23 🎤 Karaoke Hakkı · 24 🎄 Işıklar Yansın (gold, yassı kutu) · 25 🎅 Gizli Kahraman · 26 🧘 Nefes Al · 27 📝 Yıl Özeti · 28 🌱 Yeni Tohum · 29 🥂 Teşekkür Listesi · 30 🔮 Geleceğe Mektup · 31 🎆 Mutlu Yıllar! (mega, büyük kutu).
Mesajları ve görevleri sen yaz; görevler "Görev: ..." ile başlasın.

KOD KALİTESİ
- Tüm JavaScript body'nin sonunda. Kutular ve süsler dizilerden üretilsin.
- 360px genişlikte yatay kaydırma olmasın.
- Dosya tarayıcıda çift tıklayınca doğrudan çalışsın; konsolda hata olmasın.

KİŞİSELLEŞTİRME
- Başlık: Aralık Advent Calendar
- Yıl: 2026 → geri sayım 2027'ye
- Hesap adı: @sonrakikelime
- Vurgu rengi: altın #f6c860
- İçerik teması: genel yılbaşı / kişisel gelişim (istersen "yapay zekâ ipuçları" gibi bir temaya çevir)
```

---

**sonraki kelime** · Daha fazla prompt için [@sonrakikelime](https://instagram.com/sonrakikelime)
