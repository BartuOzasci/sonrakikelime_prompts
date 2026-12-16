# 🎯 Abonelik Avcısı — Abonelik Takip Uygulaması

> **sonraki kelime** prompt arşivi · Netflix, Spotify, iCloud, spor salonu, yapay zekâ abonelikleri… Tek tek bakınca az görünen ama yılın sonunda şaşırtan abonelik harcamalarını tek ekranda gösteren, tek dosyalık bir uygulama.

## Ne üretir?

Tek bir `.html` dosyası. Sunucu, hesap ya da API anahtarı gerekmez. Veriler sadece senin tarayıcında saklanır. Telefonda ve bilgisayarda çalışır, açık ve koyu temayı otomatik algılar.

- **Yıllık şok rakamı:** Ekranın tepesinde dev puntoyla "Aboneliklere yılda ₺X".
- **Ay görünümü:** Seçilen ayda kaç TL kesileceği, kaç ödeme olduğu, ödenen ve kalan kısım.
- **Aylık, yıllık ve haftalık** abonelik desteği. Bir sonraki kesim tarihi otomatik hesaplanır ("3 gün sonra", "her ayın 18'i").
- **Dövizli abonelikler:** Dolar ve euro ile ödenenler, girdiğin kurla TL'ye çevrilir.
- **Deneme süresi uyarısı:** Ücretsiz deneme ücretliye dönmeden önce uyarır.
- **"Kullanıyor musun?" puanı:** Az kullandıklarını iptal edersen yılda ne kadar kazanacağını gösterir.
- **Aile/arkadaş paylaşımı:** Ortak hesaplarda kişi başı payı hesaplar.
- **Zam geçmişi:** Bir aboneliğin fiyatı değişince eski ve yeni fiyatı yüzdesiyle kaydeder.
- **Takvim ve analiz:** Kesim günleri takvimde, kategori dağılımı ve önümüzdeki 12 ayın grafiği analiz sekmesinde.

## Nasıl kullanılır?

1. Aşağıdaki promptu kopyalayıp Claude'a (veya kod yazabilen başka bir yapay zekâya) yapıştır.
2. Gelen `.html` dosyasını tarayıcıda aç. Uygulama örnek verilerle açılır.
3. "Örnekleri temizle"ye dokun ve kendi aboneliklerini ekle.
4. Telefonda kullanmak için dosyayı Netlify Drop, Vercel veya GitHub Pages'e yükle, linki telefonda açıp ana ekrana ekle.

Renk, para birimi ya da kategorileri değiştirmek istersen promptun sonundaki **"Kişiselleştirme"** bölümünü düzenle.

---

## Prompt

```text
Tek bir HTML dosyası olarak "Abonelik Avcısı" adında, Türkçe arayüzlü bir abonelik takip uygulaması yaz. Dosya kendi kendine yetsin: CSS ve JavaScript aynı dosyada olsun, hiçbir framework kullanma (saf HTML/CSS/JS). Sadece Google Fonts'tan "Inter Tight" (başlıklar ve rakamlar, 700-800) ve "Inter" (gövde, 400-600) yüklensin; ikisine de system-ui yedeği ver.

AMAÇ
Kullanıcı aboneliklerini (uygulama adı, tutar, para birimi, kesim tarihi) girsin; uygulama ona yılda ve seçilen ayda aboneliklere kaç TL ödediğini, hangisinin ne zaman kesileceğini ve nerede tasarruf edebileceğini göstersin.

TASARIM
- Açık ve minimal, Apple tarzı. Beyaz zemin (#ffffff), koyu mürekkep (#111113), ikincil metin gri (#6b6b73), yumuşak yüzeyler #f4f4f5, çizgiler #e7e7ea.
- Tek keskin vurgu rengi: mercan kırmızısı #ff4f3a (uyarılar, tasarruf rakamı, aktif çubuklar). Açık vurgu zemini #fff0ed.
- CSS light-dark() ile koyu tema da olsun: zemin #0e0e10, yüzeyler #1a1a1d, çizgiler #2a2a2f, metin #f2f2f3. color-scheme: light dark.
- Büyük yuvarlatılmış köşeler (kartlar 24px, butonlar tam yuvarlak), gölgesiz ve düz yüzeyler, ince boşluklar.
- Mobil öncelikli. 920px üstünde iki sütun: solda sabit (sticky) özet sütunu, sağda sekmeler. Mobilde tek sütun ve ekranın altında ortalanmış sabit "Abonelik ekle" butonu.
- Bütün dokunma hedefleri en az 44px, input'lar 16px yazı boyutunda (iOS zoom yapmasın), görünür focus halkası, prefers-reduced-motion'da animasyon yok.
- Emoji ikon kullanma. Her aboneliğin ikonu, kategorisinin renginde yuvarlatılmış kare içinde adının baş harfleri olsun (örn. "Spor salonu" → "SS").

ÜST KISIM (header)
Solda "Abonelik Avcısı" başlığı. Sağda "Kur ve yedek" (ikincil buton) ve "Abonelik ekle" (siyah, ana buton). Mobilde üstteki "Abonelik ekle" gizlensin, alttaki sabit buton kullanılsın.

SOL SÜTUN (özet)
1. Yıllık şok rakamı: Küçük gri "Aboneliklere yılda" etiketi, altında clamp(56px, 13vw, 96px) boyutunda kalın yıllık toplam (₺, kuruşsuz). Altında "ayda ortalama ₺X · N abonelik".
2. Ay kartı (yumuşak gri zemin): ‹ ve › butonlarıyla ay değişir, ortada "Aralık 2026" gibi ay adı. Altında o ayın toplamı büyük rakamla, sağında "N ödeme". Altında mercan renkli ilerleme çubuğu (ödenen / toplam) ve altında "Ödendi ₺X" – "Kalan ₺Y". Geçmiş aylarda çubuk dolu, gelecek aylarda boş olsun.
3. Uyarılar listesi:
   - Deneme süresindeki bir aboneliğin ilk ücretli ödemesi 7 gün içindeyse açık mercan zeminli uyarı: "Disney+ denemesi 2 gün sonra ücretliye dönüyor (₺299). İstemiyorsan şimdi iptal et."
   - 3 gün içinde kesilecek ödemeler için gri bilgi satırı: "Netflix 3 gün sonra kesilecek: ₺249." (0 gün → "bugün", 1 gün → "yarın").
   - Kuru girilmemiş dövizli abonelik varsa: "2 dövizli abonelik kur girilmediği için toplamlara katılmadı. Kur gir" (Kur gir, ayarları açan bir link).
4. Tasarruf kutusu (mercan renkli kesikli çerçeve): "Neredeyse hiç kullanmadığın N aboneliği iptal edersen yılda cebinde kalır" ve altında mercan renkte dev rakam, en altta o aboneliklerin adları küçük etiketler (chip) olarak. Hiç "az kullanılan" yoksa kutu gizlensin.
5. Örnek veri notu: "Örnek verilerle açıldı (fiyatlar ve kur örnektir). Örnekleri temizle".

SAĞ SÜTUN: 3 SEKME (Liste · Takvim · Analiz)
Sekmeler, yumuşak gri bir hap (pill) içinde segment kontrol gibi görünsün; seçili olan beyaz ve gölgeli.

1) Liste
- Üstte arama kutusu ve sıralama seçimi: "Sıradaki ödeme" (varsayılan), "Tutar", "Ad".
- Her satır tam genişlikte tıklanabilir bir buton: solda renkli baş harf ikonu; ortada kalın ad + etiketler, altında "3 gün sonra · Aylık, her ayın 18'i"; sağda senin payına düşen TL tutarı (büyük) ve altında küçük gri olarak orijinal döviz tutarı ($20) ve/veya "4 kişi".
- Tarih metni: 0 → "Bugün", 1 → "Yarın", 2-6 → "N gün sonra", sonrası "18 Ara". 3 gün ve altı mercan renkte.
- Kural metni: aylık → "her ayın 18'i", yıllık → "her yıl 5 Şub", haftalık → "her Cumartesi".
- Etiketler: "Deneme" (mercan), "Az kullanılıyor" (mercan), "Zamlandı" (gri; son fiyat değişikliği artış ise).
- Satıra tıklayınca düzenleme penceresi açılsın.
- Boş durum: "Henüz abonelik yok — İlk aboneliğini ekle, yılda ne kadar ödediğini gör" ve bir ekle butonu.

2) Takvim
- Seçili ay için Pazartesi ile başlayan 7 sütunlu ızgara (Pzt Sal Çar Per Cum Cmt Paz).
- Her gün hücresi yuvarlatılmış kare: gün numarası, o gün kesilen aboneliklerin kategori renginde en fazla 4 küçük nokta ve günün toplamı kısa formatta (Intl compact, örn. "₺1,3 B").
- Bugün siyah çerçeveli, seçili gün siyah zeminli.
- Bir güne dokununca altında "18 Aralık" başlığıyla o gün kesilen abonelikler liste satırı olarak çıksın. Seçili gün yoksa "Bir güne dokun, o gün kesilenleri gör."

3) Analiz (dört gri kart)
- Kategoriye göre: Her kategori için yatay çubuk (HTML div'lerle, genişlik %), kategori renginde, sağda aylık karşılık TL. Büyükten küçüğe.
- Önümüzdeki 12 ay: Bugünkü aydan başlayarak 12 dikey çubuk (her ayın toplam ödemesi). En yüksek ay mercan, diğerleri gri. Altında kısa ay adları (Ara, Oca, Şub…), en yüksek ayın ve ilk ayın üstünde tutar. Açıklama: "En pahalı ay turuncu; yıllık ödemeler o aya yığılır".
- Zam geçmişi: "Netflix · 1 Eki — ₺199 → ₺249 +%25" şeklinde, yeniden eskiye. Boşsa "Bir aboneliğin tutarını güncellediğinde burada görünür."
- Paylaşımlı hesaplar: kişi sayısı 2+ olanlar: "Spotify Aile · 4 kişi — ₺199 yerine ₺49,75".

EKLE / DÜZENLE PENCERESİ
Mobilde alttan açılan sayfa (bottom sheet), 700px üstünde ortada pencere. Arka plan yarı saydam siyah, dışına tıklayınca ve Esc ile kapanır. Alanlar:
- Uygulama adı (zorunlu, placeholder "Netflix, Spotify, spor salonu…")
- Tutar (number, step 0.01) + Para birimi seçimi: ₺ TL / $ Dolar / € Euro
- Ödeme sıklığı: segment kontrol Aylık / Yıllık / Haftalık
- "Şu an ücretsiz denemede" onay kutusu. İşaretlenince tarih alanının etiketi "Deneme bitiş tarihi (ilk ücretli ödeme)" olsun, açıklaması "Bu tarihten itibaren ücret kesilmeye başlar."
- Kesim tarihi (date input, varsayılan bugün). Açıklama: "Bir ödeme tarihi seç; sonraki ödemeler buna göre hesaplanır."
- Kategori seçimi + "Kaç kişi paylaşıyor" (min 1)
- "Ne kadar kullanıyorsun?" segment kontrolü: Sık / Arada / Neredeyse hiç
- Not (isteğe bağlı)
- Butonlar: Sil (sadece düzenlemede, mercan çerçeveli), Vazgeç, Kaydet.
- Düzenlemede tutar değişirse (para birimi aynıysa) history dizisine {d: bugün, from: eski, to: yeni, cur} ekle.
- Silince altta 5 saniyelik "Netflix silindi — Geri al" bildirimi çıksın; Geri al aynı sıraya geri koysun.

KATEGORİLER VE RENKLER
video: Video #e5484d · muzik: Müzik #0d9488 · bulut: Bulut #3e63dd · ai: Yapay zekâ #8e4ec6 · oyun: Oyun #f76b15 · spor: Spor #d6409f · okuma: Haber & okuma #a16207 · diger: Diğer #71717a

KUR VE YEDEK PENCERESİ
- "1 $ kaç ₺" ve "1 € kaç ₺" alanları. Açıklama: "Dövizli abonelikler bu kurla TL'ye çevrilir. Kuru kendin güncelle." Kur boşsa o abonelikler toplamlara katılmaz ve listede "Kur yok" yazar.
- Yedek: tüm veriyi JSON olarak gösteren bir textarea, "Yedeği kopyala" (navigator.clipboard, olmazsa metni seç), "Yapıştırılanı yükle" (JSON'u doğrula, geçersizse uyar) ve "Tümünü sil" (ilk dokunuşta "Emin misin? Tekrar dokun" yazsın, ikinci dokunuşta silsin). alert/confirm kullanma.

HESAPLAMA KURALLARI
- Tarihleri her zaman yerel saatle işle: "YYYY-MM-DD" stringini new Date(y, m-1, d) ile çevir, toISOString kullanma.
- Kesim tarihi (date) ilk ödeme tarihidir; ondan önceki aylarda ödeme yoktur.
- Aylık: o ayda, tarihin gün numarasında bir ödeme (ay kısa ise ayın son günü; örn. 31 → Şubat'ta 28/29).
- Yıllık: sadece tarihin ayında, aynı günde.
- Haftalık: tarihten başlayarak 7 günde bir; ayın içine düşen tüm ödemeler.
- Sonraki ödeme: bugünden itibaren ilk ödeme (14 aya kadar ileri bak).
- TL karşılığı: TRY ise tutar, değilse tutar × kur. Senin payın = TL karşılığı ÷ kişi sayısı.
- Aylık karşılık: aylık → pay, yıllık → pay ÷ 12, haftalık → pay × 52 ÷ 12. Yıllık toplam = aylık karşılıkların toplamı × 12.
- Tasarruf = "Neredeyse hiç" işaretli aboneliklerin aylık karşılığı × 12.
- Para formatı: Intl.NumberFormat('tr-TR', { style: 'currency', currency: 'TRY' }); tam sayılarda kuruş gösterme, küsuratlılarda 2 hane (₺39,99). Tarih ve ay adları da tr-TR.

VERİ SAKLAMA
- Tüm durum tek bir nesnede: { rates: { USD, EUR }, subs: [ { id, name, amount, cur, cycle: 'm'|'y'|'w', date, cat, people, usage: 'high'|'mid'|'low', trial, note, history: [] } ], sample? }.
- localStorage'da "abonelik-avcisi-v1" anahtarıyla sakla. Okuma ve yazmayı try/catch içine al; localStorage yoksa da uygulama çalışsın.
- Kayıtlı veri yoksa ÖRNEK VERİLERLE açıl (sample: true, kur USD 43, EUR 50; tarihleri bugüne göre göreli üret ki uyarılar hep görünsün):
  Netflix ₺249 aylık 3 gün sonra (zam geçmişi 199→249), Spotify Aile ₺199 aylık 4 kişi, YouTube Premium ₺79 (Arada), iCloud+ ₺39,99, ChatGPT Plus $20 (Neredeyse hiç), Claude Pro $20, Disney+ ₺299 denemede 2 gün sonra bitiyor (Neredeyse hiç), Spor salonu ₺1.250, Xbox Game Pass ₺359 (Neredeyse hiç, zam 299→359), Amazon Prime ₺399 yıllık, Kahve aboneliği ₺180 haftalık, Gazete €9,99 (Neredeyse hiç).
- "Örnekleri temizle" tüm örnekleri silip boş duruma geçsin.

KOD KALİTESİ
- Tüm JavaScript body'nin sonunda tek bir { } bloğu içinde olsun. Listeler dizilerden map().join('') ile üretilsin.
- Kullanıcının yazdığı her metni HTML'e eklemeden önce kaçış karakterlerine çevir (& < > " ').
- 360px genişlikte yatay kaydırma olmasın (her yerde min-width: 0, flex-wrap).
- Dosya tarayıcıda çift tıklayınca doğrudan çalışsın.

KİŞİSELLEŞTİRME
- Vurgu rengi: #ff4f3a
- Varsayılan para birimi: TL
- Uygulama adı: Abonelik Avcısı
- Kategoriler: yukarıdaki liste (istersen ekle/çıkar)
```

---

**sonraki kelime** · Daha fazla prompt için [@sonrakikelime](https://instagram.com/sonrakikelime)
