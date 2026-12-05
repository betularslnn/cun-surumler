# cun

Sertifikalarınızı tek yerde toplayın: ekleyin, düzenleyin, takvimde görün, yedekleyin.
**Tüm veriler yalnızca kendi bilgisayarınızda saklanır.** Hesap, bulut ya da internet bağlantısı gerekmez.

## İndirme ve kurulum (Windows 10/11, 64 bit)
1. [Releases](../../releases/latest) sayfasından `cun-Kurulum-X.Y.Z.exe` dosyasını indirin.
2. Çift tıklayıp kurun. Yönetici izni gerekmez; uygulama kendi kullanıcı klasörünüze kurulur.
3. cun'u açın, 4–8 haneli bir PIN belirleyin ve **kurtarma kodunu güvenli bir yere yazın**. PIN'i unutursanız veriler yalnızca bu kodla kurtarılır.

### "Windows bilgisayarınızı korudu" uyarısı
Uygulama henüz dijital olarak imzalı olmadığından Windows SmartScreen ilk kurulumda uyarı gösterebilir.
**Ek bilgi → Yine de çalıştır** deyin. Bu uyarı yalnızca ilk elle kurulumda çıkar; sonraki güncellemelerde çıkmaz.
Dosyanın size bozulmadan ulaştığını doğrulamak için indirdiğiniz sayfadaki boyutu kontrol edebilirsiniz.

## Gizlilik
- Sertifikalarınız, dosyalarınız ve ayarlarınız `%APPDATA%\cun` klasöründe durur. Kimseye gönderilmez, çözümleme/telemetri yoktur.
- Uygulama yalnızca yeni sürüm var mı diye GitHub'a (bu depoya) anonim bir istek gönderir. Kişisel veri içermez.
- PIN'iniz ve kurtarma kodunuz yalnızca özet olarak saklanır; kimse (biz de) göremez.
- Ayarlar'dan kilit davranışını seçebilirsiniz: her kapanışta kilitle, yalnızca "Kilitle"ye basınca, ya da hiç kilitleme.

## Güncelleme
Yeni sürüm olunca uygulamanın sağ üst köşesinde bildirim çıkar. **Şimdi yeniden başlat**'a basın; yükleme birkaç dakika sürer ve cun kendiliğinden yeniden açılır. Verileriniz korunur.
Yardım menüsü (Alt tuşu) → *Güncellemeleri denetle* ile elle de bakabilirsiniz.

## Yedekleme
Ayarlar → Yedekleme bölümünden istediğiniz klasöre tam yedek alabilir, otomatik yedeği açabilir ve yedekten geri yükleyebilirsiniz.
Verileri başka bilgisayara taşımak için yedek alıp orada geri yükleyin.

## Kaldırma
Başlat → Ayarlar → Uygulamalar → cun → Kaldır. Verileriniz **silinmez**. Tamamen silmek için ayrıca `%APPDATA%\cun` klasörünü silin.

## Sorun olursa
Uygulamada Yardım → *Günlük kaydını aç* ile kayıt dosyasını açabilirsiniz. Sorunu bu depodaki **Issues** bölümünden bildirin (kayıttaki kişisel bilgileri silin).

## Bilinen sınırlar
- Yalnızca Windows 64 bit.
- Uygulama imzasızdır (bkz. yukarıdaki SmartScreen notu).
