# Trace Memory Türkçe Yama

Nintendo DS oyunu **Trace Memory** (Avrupa'da *Another Code: Two Memories*) için ticari olmayan, tam Türkçe hayran çevirisi.

**Sürüm:** v1.0, 07.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

| | |
|---|---|
| ![Trace Memory: Ah, Ashley, uyandın mı?](img/ekran-1.webp) | ![Trace Memory: Çünkü bunca zamandır biliyordu: Babam yaşıyor.](img/ekran-2.webp) |
| ![Trace Memory: Ashley bağırıyor: Hayır!](img/ekran-3.webp) | ![Trace Memory: Ashley adaya bakıyor: Demek ada bu.](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Trace Memory (USA) |
| Oyun kodu | ANOE |
| Dosya boyutu | 33.554.432 bayt (32 MB) |
| SHA-1 | `3483619bbf85bec08009e8b04a07926fbf593f4d` |

Yama **yalnızca bu sürümde** çalışır. Avrupa sürümü (*Another Code: Two Memories*), Japonca sürüm ya da önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `6e983c15be4fd74a428ea07050803d495b1e5143`

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/trace-memory/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Trace Memory (USA).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Trace Memory (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Trace Memory (USA).nds" "Trace Memory TR v1.0.xdelta" "Trace Memory (TR).nds"
```

## Neler çevrildi

- Tüm diyaloglar, mektuplar, günlükler, DTS mesajları
- Eşya adları ve açıklamaları, menüler, hafıza testleri
- Açılış iç sesi ve DTS açılış ekranı
- Yazılı resimler: açılış altyazıları, bölüm kartları, oda tabelaları, aile ağacı, başlık menüsü
- Fonta Türkçe harfler eklendi: Ğ ğ İ ı Ş ş

Kişi adları, "Trace" ve "DTS" aynen bırakıldı. Logolar, imzalar ve el yazısı süs yazıları değiştirilmedi.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denendi, çalışıyor (kısa süre, 15-20 dk; sorun görülmedi): gerçek DSi, TWiLight Menu++ ile SD karttan |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Bilinen bir eksik yok.
- Bilerek değiştirilmeyenler: kişi adları, logolar, imzalar ve el yazısı süs yazıları.

## Test

melonDS ile test edildi. Oyunun hangi bölümlerinin oyun içinde baştan sona görüldüğü kayıtlı değil; ilerleyen bölümlerden gelen bildirimler bu yüzden özellikle değerli.

Gerçek DSi, TWiLight Menu++ ile SD karttan: denendi, çalışıyor (kısa süre, 15-20 dk; sorun görülmedi).

Flaş kartta ve 3DS'te denenmedi.

## Kayıt dosyası

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. Kayıt ROM'un içinde değil, yanındaki `.sav` dosyasında durur: `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Trace Memory (TR).sav`).

Emülatör kayıt anları (save state) kullanmayın; oyunun kendi kayıt noktasını kullanın.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük bir yama çıkarsa o yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin; yeni ROM'a eskisinin adını verin ya da `.sav` dosyasının adını yeni ROM'un adına çevirin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.0** (07.12.2026): ilk sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Trace Memory ve tüm içeriği Nintendo ve Cing'e aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.0 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.0 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
