# 💐 "Bu çiçekler senin için" — 3D Animasyonlu Çiçek Buketi

> **sonraki kelime** prompt arşivi · Sevdiğine özür dilemek, "seni seviyorum" demek ya da sadece "aklımdasın" demek için tek dosyalık, animasyonlu bir sürpriz sayfası.

## Ne üretir?

Tek bir `.html` dosyası. Açıldığında "Başla" butonuna basılır ve şunlar olur:

1. Saplar ve yapraklı dallar ışıklı bir kalem ucuyla **çizilerek** büyür.
2. Gül, kozmos, papatya ve lale gibi farklı çiçeklerin taç yaprakları önce çizgi olarak çizilir, sonra renklenir ve **tomurcuktan açar**.
3. Buket kâğıdı aşağıdan yükselir, ardından kurdele ve fiyonk bağlanır.
4. Üstte **"Bu çiçekler senin için"** yazısı harf harf, el yazısıyla yazılır. Altına kalpli bir süs çizgisi çizilir.
5. Sonrasında çiçekler rüzgârda sallanır, gül yaprakları düşer, kalpler yükselir ve hafif bir müzik kutusu melodisi çalar.

## Nasıl kullanılır?

1. Aşağıdaki promptu kopyalayıp Claude'a (veya kod yazabilen başka bir yapay zekaya) yapıştır.
2. Gelen `.html` dosyasını tarayıcıda aç.
3. Paylaşmak için dosyayı Netlify Drop, Vercel veya GitHub Pages'e yükleyip linki gönder.

İsim, yazı veya renkleri değiştirmek istersen promptun sonundaki **"Kişiselleştirme"** bölümünü düzenle.

---

## Prompt

```text
Tek bir HTML dosyası olarak, three.js kullanan, sinematik ve romantik bir "çiçek buketi" animasyonu yaz. Dosya kendi kendine yetsin: CSS ve JS aynı dosyada olsun, kütüphaneler CDN'den yüklensin.

KÜTÜPHANELER
- three.js r128 (cdnjs).
- Glow efekti için three@0.128.0 examples/js altındaki EffectComposer, RenderPass, ShaderPass, UnrealBloomPass, CopyShader ve LuminosityHighPassShader (jsdelivr).
- El yazısı animasyonu için opentype.js 1.3.4 (jsdelivr) ve Great Vibes fontu (@fontsource/great-vibes, latin woff dosyası, jsdelivr).
- Arayüz yazıları için Google Fonts'tan Cormorant Garamond (italic).
- Bloom veya opentype yüklenemezse sayfa yine çalışsın: normal render'a ve CSS el yazısı fontuna geri düşsün.

GİRİŞ EKRANI
- Koyu mor-gece arka plan üzerinde ortada çizgi çizimi küçük bir çiçek ikonu olsun (SVG, stroke-dashoffset ile sürekli çizilip silinsin).
- Altında italik "Sana küçük bir sürprizim var…" yazısı ve parlayan, nabız gibi atan, yuvarlak "Başla" butonu olsun.
- Butona basınca ekran yumuşakça kaybolsun, ses başlasın ve animasyon başlasın.

SAHNE VE ATMOSFER
- Arka plan: radyal gradyan (#3d1745 → #1d0b29 → #070309) ve CSS vignette.
- Uzakta küçük yıldızlar ve pembe, altın, lavanta tonlarında yavaşça süzülen büyük, yumuşak bokeh daireleri olsun.
- Önde yukarı doğru süzülen ışık tozları (additive blending) olsun.
- Işıklar: HemisphereLight, ana DirectionalLight, mor dolgu ışığı, arkadan pembe PointLight ve önden sıcak bir PointLight.
- UnrealBloomPass ayarları: strength ~0.42, radius ~0.5, threshold ~0.86. Görüntü patlamasın; açık renkli yapraklar beyaza kaçmasın.
- Kamera: başlangıçta biraz uzaktan 7 saniyede yavaşça yaklaşsın, sonra çok hafif sağa-sola ve yukarı-aşağı süzülsün.
- Responsive olsun: dikey ekranda (telefon) kamera mesafesi ve bakış noktası ayarlansın, buket her zaman tam görünsün, yazıyla çakışmasın.

TAÇ YAPRAĞI GEOMETRİSİ (önemli)
- ShapeGeometry yerine parametrik bir grid kullan (u ∈ [-1,1] enine, v ∈ [0,1] boyuna, yaklaşık 16x20 segment). Böylece doğru UV'ler ve 3D kıvrımlar elde edilir.
- Her tür için bir genişlik profili fonksiyonu olsun:
  rose: v^0.45·(1−0.2v²) · cosmos: √v·(1−0.1v) · daisy: sin(πv)^0.5 · tulip: sin(0.92πv)^0.55 · leaf: sin(πv)^0.85
- Üst kenar yuvarlaklığı: vmax(u) = 1 − round·u². Kozmos için uca çentik ekle: notch·|sin(1.5πu)|.
- z deformasyonu şu terimlerin toplamı olsun:
  boyuna kıvrılma (cup·v²), enine çanaklaşma (cupW·u²), uçta dalgalı kenar (ruffle·sin(u·freq+seed)·v^2.5), uç kısmın geriye kıvrılması (back) ve gül için kenarların dışa kıvrılması (edge·|u|³).
- Her yaprağın dış çizgisini aynı fonksiyonla hesapla. Sırası: taban → sağ kenar → üst kenar → sol kenar → taban. Bu çizgi THREE.Line olarak çizim animasyonunda kullanılsın.
- Yaprak dokusu canvas ile üretilsin: tabandan uca koyu → açık gradyan, ince yelpaze damarlar, kenarlarda hafif koyulaşma, uçta parlak ince şerit ve hafif doku tozu. İsteğe bağlı olarak kozmos için tabanda koyu bir "göz" halkası.
- Malzeme: MeshStandardMaterial (map + aynı dokuyla emissiveMap, emissiveIntensity ~0.12, roughness ~0.55, DoubleSide). Saydamken depthWrite kapalı olsun, tam opak olunca transparent kapatılıp depthWrite açılsın.

ÇİÇEK TÜRLERİ
- Gül: 5 katman (5-5-4-4-3 yaprak). Yapraklar altın açı (2.39996 rad) ile spiral dizilsin. Dış katlar açık ve geriye kıvrık, iç katlar dik ve kapalı kalsın.
- Kozmos: 8 geniş, uçları çentikli yaprak. Ortada basık turuncu disk ve altın spiral dizilmiş küçük sarı tohum küreleri olsun.
- Papatya: 20 + 16 ince uzun yaprak. Ortada kahverengi-turuncu kubbe ve 90 küçük altın küre olsun.
- Lale: 3 + 3 dik, çanak şeklinde yaprak. Başı daha yukarı baksın.
- Her yaprağın açılması holder.rotation.x ile kontrol edilsin: "closed" değerinden "open" değerine easeOutBack ile. Dış katmanlar önce açılsın.

BUKET DÜZENİ
- 8 çiçek olsun: ortada büyük koyu pembe gül; önde pudra ve şeftali güller; yanlarda pembe kozmos ve beyaz papatya; arkada mor ve mercan laleler; önde küçük lila kozmos.
- Tüm saplar (TubeGeometry, CatmullRomCurve3) altta bir bağlama noktasında birleşsin, sonra çiçek başlarına doğru açılsın.
- 7 yapraklı yeşil dal olsun: ince sap ve sırayla dizilmiş, damarlı canvas dokulu yapraklar.
- 4 adet gelin çiçeği (gypsophila) dalı olsun: ince dallar ve uçlarında küçük, parlayan beyaz noktalar (Points + glow dokusu).
- Buket kâğıdı: 3 katmanlı, açık uçlu, koni şeklinde CylinderGeometry. Üst kenar fırfırlı olsun (sinüs dalgası), arkası daha yüksek, gövdede hafif dikey kıvrımlar olsun. Renkler: toz pembe, koyu gül kurusu ve krem. Canvas'ta üretilmiş kâğıt lifi dokusu olsun.
- Kurdele: kâğıdın konikliğine oturan bir bant, önde iki halkalı fiyonk (yassılaştırılmış torus), düğüm ve iki sarkan uç. Saten kırmızı (#b8164a), hafif metalik. Bant, kâğıdın en dış katmanının yarıçapına göre hesaplansın ki kâğıdın içinde kaybolmasın.

ZAMAN ÇİZELGESİ ("Başla"dan sonraki saniyeler)
- Her çiçeğin kendi gecikmesi olsun (0 – 3 sn arası, ortadaki gülden başlayarak).
- Çiçek başına sırayla:
  1. Sap 1.6 sn'de aşağıdan yukarı çizilsin (TubeGeometry index drawRange).
  2. Yaprakların dış çizgileri sırayla, yaklaşık 1.5 sn'ye yayılarak çizilsin (Line drawRange).
  3. Her yaprak, çizgisi bitince 0.8 sn'de renklensin (opacity). Çizgi soluk kalsın.
  4. Çiçek 2.3 sn'de açılsın ve ortası easeOutBack ile büyüyerek belirsin.
  5. Açılırken o çiçeğe özel bir müzik kutusu notası çalsın.
- Çizim sırasında çizginin ucunda parlayan bir "kalem ucu" sprite'ı dolaşsın (additive, hafif titreşimli).
- Yeşil dallar 0.3 – 1.3 sn'de, gelin çiçekleri 2 – 3 sn'de büyüsün.
- 5.0 sn: buket kâğıdı aşağıdan yükselsin (scale.y) ve üst kenarına ışıklı bir çizgi çizilsin.
- 6.6 sn: kurdele bandı belirsin, fiyonk zıplayarak açılsın. Görünmeden önce visible=false olsun ki boş halka görünmesin.
- 7.6 sn: el yazısı başlasın.
- 8.5 sn'den sonra yukarıdan süzülerek düşen gül yaprakları, yazı bittikten sonra da aşağıdan yükselen parlak kalpler olsun.
- Sürekli: çiçekler rüzgârda hafifçe sallansın ve yapraklar nefes alır gibi çok az açılıp kapansın.

EL YAZISI (SVG overlay, ekranın üstünde ortada)
- opentype.js ile "Bu çiçekler senin için" metnini Great Vibes fontundan harf harf path olarak al (font.getPaths).
- Her harfi ayrı bir <path> yap. Önce stroke-dasharray / stroke-dashoffset ile kontur çizilsin, kontur bitince içi dolsun (fill-opacity).
- Harflerin süresi path uzunluklarıyla orantılı olsun (toplam ~5.2 sn).
- Kalemin ucu getPointAtLength ile harfi takip eden parlak bir nokta olsun ve arkasında küçük kıvılcımlar bıraksın.
- Dolgu yatay bir gradyan olsun (açık pembe → pembe → altın). Yazının üstünde yumuşak pembe glow (SVG filter) olsun.
- Yazı bitince altına ortasında kalp olan simetrik bir süs çizgisi çizilsin ve kalp büyüyerek dolsun.
- viewBox metnin bounding box'ına göre ayarlansın ki her ekranda ortalı ve tam görünsün.
- Bitince sağ altta "tekrar izle" butonu çıksın ve her şeyi baştan oynatsın.

SES (Web Audio, harici dosya yok)
- "Başla"ya basınca başlayan, C–Am–F–G akorlarında, çok sessiz ve tatlı bir müzik kutusu arpejı olsun (sine + harmonikler, kısa sönümlü).
- Delay ve feedback ile yumuşak bir yankı olsun.
- Çiçekler açılırken ve yazı başlarken notalar çalsın.
- Sağ üstte müziği açıp kapatan küçük bir ♪ butonu olsun.

KALİTE KONTROL
- Hiçbir parça başlangıçta "boş halka" veya yarım geometri olarak görünmesin (scale 0.0001 ya da visible=false kullan).
- Açık renkli yapraklar beyaza patlamasın; ışık ve bloom değerlerini ona göre dengele.
- Hem masaüstünde (16:9) hem telefonda (9:16) yazı ve buket çakışmasın.
- Kodu temiz, yorumlu ve tek dosya olarak ver.

KİŞİSELLEŞTİRME
- Başlık: "Bu çiçekler senin için"
- Giriş yazısı: "Sana küçük bir sürprizim var…"
- Renk paleti: koyu pembe, pudra, şeftali, lavanta, beyaz; mor gece arka planı
```

---

## Kişiselleştirme fikirleri

| Ne için? | Başlık önerisi |
|---|---|
| Özür | `Özür dilerim, bu çiçekler senin için` |
| Sevgili | `Seni seviyorum` |
| Doğum günü | `İyi ki doğdun, [isim]` |
| Anneler günü | `Dünyanın en güzel annesine` |
| Teşekkür | `Her şey için teşekkürler` |

**İpucu:** Promptun sonuna `Başlıkta "[isim]" adını kullan ve giriş yazısını "[isim], sana küçük bir sürprizim var…" yap.` eklersen sayfa tamamen kişiye özel olur.

---

<sub>sonraki kelime · yapay zekayla üretilen şeylerin prompt arşivi</sub>
