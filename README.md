![Eklenti: BerkStream Hub, CloudStream için](assets/kapak.jpg)

# BerkStream Hub

[Kurulum](#kurulum) · [Nasıl toplanıyor](#tek-eklenti-nasıl-toplanıyor) · [Kaynaklar](#kaynaklar) · [Televizyona kurma](TV-KURULUM.md) · [Yasal uyarı](#yasal-uyarı)

BerkStream artık **tek eklenti**. Bütün kaynaklar
tek `.cs3` dosyasının içine gömülüdür: kurulumda tek satır eklersin, 60+ Türkçe
kaynak birden açılır. Tek tek eklenti kurmak, tek tek güncellemek yok.

Pakette ayrıca `BerkStream` adlı özel bir ana provider bulunur. Ana sayfası vizyon,
günün popülerleri, en çok izlenen filmler, gündemdeki diziler, Netflix, Prime Video,
Disney+, HBO Max, tabii, canlı TV ve günlük sürpriz seçki raflarından oluşur.
Platform rafları Türkiye kataloğuna göre film ve dizileri ayrı ayrı toplayıp
dönüşümlü gösterir. Film açıldığında kurulu Türkçe provider'ları tarar.
Film ve dizilerde
bulunan farklı sunucular ile altyazılar CloudStream oynatıcısının kaynak ve altyazı
menülerinde birlikte seçilebilir.

Ana sayfa yanıtları önbelleğe alınır; aynı ekran yenilendiğinde uzak sayfalar tekrar
tekrar çağrılmaz. İki harften sonra çalışan hızlı arama önerileri de etkindir.

## Kurulum

CloudStream → Ayarlar → Eklentiler → Depo ekle:

```text
https://raw.githubusercontent.com/berkdemir18/BerkStream-Hub/builds/repo.json
```

Depoda tek paket görürsün: **BerkStream**. Onu kur, bitti.

Tek tek kurmayı tercih edersen eski katalog da yayında kalıyor:

```text
https://raw.githubusercontent.com/berkdemir18/BerkStream-Hub/builds/repo-full.json
```

## Tek eklenti nasıl toplanıyor?

`scripts/vendor-sources.mjs`, upstream depolardaki her sağlayıcı modülünün Kotlin
kaynağını çeker ve `BerkStream/src/main/kotlin/com/berkstream/vendor/` altına
kopyalar. Her modül kendine özel bir pakete taşınır, böylece farklı depolardaki
aynı isimli sınıflar birbirini ezmez. Alt eklentilerin `@CloudstreamPlugin` işareti kaldırılır — bir `.cs3`
içinde tek giriş noktası olabilir — ve hepsi üretilen `VendoredSources.kt` listesi
üzerinden `BerkStreamPlugin` tarafından kaydedilir.

Her kaynak ayrı ayrı `runCatching` içinde yüklenir: biri patlarsa diğerleri açılmaya
devam eder. PLT Stream motoru 2026-10-28'de paketten çıkarıldı (kendi deposundan
kaldırılmıştı); PLT'nin yalnızca adres listesi domain taramasında kullanılıyor.

Kaynak listesi ve neyin neden atlandığı `vendor-report.json` dosyasında.

Yerelde yeniden toplamak için:

```powershell
npm run vendor
```

## Kaynaklar

- Resmî, kamuya açık CloudStream sağlayıcıları
- Birincil Türkçe sağlayıcı topluluğu deposu
- İkincil Türkçe sağlayıcı topluluğu deposu
- Kraptor deposu (asıl depo 2026-08'de kapandı; topluluğun bakımını sürdürdüğü
  kopyasından alınır). ATV, Kanal D, Show TV, Star TV, TV8 gibi kanal siteleri
  ve RecTV/İnatBox'ın ikinci sürümleri buradan gelir.

Yalnız manifestinde `status: 1` olan eklentiler alınır. Aynı eklenti birden çok
kaynakta varsa öncelik sırası `sources.json` içindeki `priority` alanına göredir.
Eklentilerin telif ve lisans koşulları kendi kaynak depolarına aittir; gömülen
kaynak kodu, paket adı ve giriş noktası uyarlanarak ve gerektiğinde yamalanarak,
kaynağı ve orijinal paketi belirtilerek taşınır.

## Yerelde güncelleme ve doğrulama

Node.js 22 veya daha yenisiyle:

```powershell
npm run check
$env:BERKSTREAM_REPOSITORY = "GitHubKullaniciAdin/BerkStream-Hub"
npm run verify
```

`verify` komutu her `.cs3`/`.jar` dosyasını indirir, HTTP erişimini ve manifestte
varsa SHA-256 değerini denetler, sonra `plugins.json` (tek eklenti),
`plugins-all.json` (tekil paketler), `repo.json`, `repo-full.json` ve
`catalog-report.json` dosyalarını üretir.

## GitHub'a koyma

1. Bu klasörü `BerkStream-Hub` adlı bir GitHub deposuna yükle.
2. Actions sekmesinde `Update plugin catalog` iş akışını bir kez çalıştır.
3. CloudStream'e aşağıdaki depo adresini ekle:

```text
https://raw.githubusercontent.com/berkdemir18/BerkStream-Hub/builds/repo.json
```

İş akışı kataloğu her pazartesi yeniler ve bütünlük kontrolünden geçmeyen
bir paketi yayımlamaz.

Google TV Streamer kurulumu ve ana ekran davranışı için [`TV-KURULUM.md`](TV-KURULUM.md)
dosyasına bak.

## Doğrulama sınırı

Dosya doğrulaması; paketin erişilebilir, eksiksiz ve bildirilen hash ile uyumlu
olduğunu kanıtlar. Kaynak sitelerin arama, bölüm ve oynatma akışlarının gerçekten
çalışması Android üzerinde CloudStream ile ayrıca denenmelidir. DRM, üyelik veya
ödeme duvarı aşan değişiklikler bu projenin kapsamı değildir.

## Yasal uyarı

**Resmî değildir.** Bu depo gayriresmî bir CloudStream eklenti derlemesidir.
CloudStream, Netflix, Prime Video, Disney+, HBO Max, tabii, TMDB veya kaynak
sitelerle bağlantılı değildir, onlar tarafından onaylanmamıştır. Marka adları
sahiplerine aittir ve yalnızca katalogları tanımlamak için geçer.

**İçerik barındırmaz.** Depoda ve `builds` dalında video dosyası yoktur; yalnızca
kod ve katalog dosyaları bulunur. Eklenti, bağlantıları üçüncü taraf sitelerden
alır. Bu sitelerin bir kısmı içerikleri hak sahiplerinin izni olmadan sunuyor
olabilir. Depo bu siteleri denetlemez, içeriklerinin yasal olduğunu garanti etmez.
Bu uyarı, bir içeriğe erişimi kendiliğinden hukuka uygun hale getirmez.

**Sorumluluk kullanıcıdadır.** Kullanıcı, başta Türkiye'de 5846 sayılı Fikir ve
Sanat Eserleri Kanunu olmak üzere bulunduğu ülkenin mevzuatına uymakla yükümlüdür.
İzlemeye hakkın olmayan içerik için bu eklentiyi kullanma.

**Garanti yoktur.** Yazılım "olduğu gibi" sunulur; kullanımından doğan sonuçlardan
depo sahibi ve katkıda bulunanlar sorumlu tutulamaz.

**Lisans.** [`LICENSE`](LICENSE) yalnızca bu depoya ait özgün kod için geçerlidir.
`BerkStream/src/main/kotlin/com/berkstream/vendor/` altındaki kod kendi kaynak
depolarının koşullarına tabidir; depolar `sources.json` dosyasında listelidir.

**Kaldırma talebi.** Hak sahibiyseniz bu depoda bir
[Issue](https://github.com/berkdemir18/BerkStream-Hub/issues) açabilir veya
[GitHub'ın DMCA sürecini](https://docs.github.com/en/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice)
kullanabilirsiniz. Geçerli talepte ilgili kaynak paketten çıkarılır.
