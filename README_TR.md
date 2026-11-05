# Speed Vortex — Wilwaerin Games | GitHub Pages Website

Bu paket GitHub Pages üzerinde ücretsiz yayınlamaya hazırdır. Sadece **HTML + CSS** kullanır. Siteye JavaScript, izleme kodu, çerez veya dış font eklenmemiştir. Speed Vortex logosu / oyun görseli dosyanın içindedir.

## Dosyalar

- `index.html`: Ana sayfa
- `privacy.html`: Privacy Policy
- `terms.html`: Terms of Service
- `styles.css`: Siyah, beyaz, kırmızı ve mor Speed Vortex teması
- `speed-vortex-cover.webp`: Gönderdiğin oyunun görseli
- `favicon.svg`: Küçük site simgesi
- `.nojekyll`: GitHub Pages için

**Geliştirici:** Wilwaerin Games  
**Destek e-postası:** wilwaeringames@gmail.com

## GitHub Pages'te yayınlama

1. https://github.com/new adresine git.
2. Yeni repository adı: `speed-vortex-legal`, görünürlüğü **Public** olsun.
3. Oluşturduktan sonra **Add file → Upload files** bölümünü aç.
4. Bu paketin içindeki dosyaları **tek tek veya topluca deponun ana klasörüne** sürükle. ZIP dosyasını doğrudan yükleme; ZIP'in içindeki dosyaları yükle.
5. **Commit changes** ile kaydet.
6. **Settings → Pages** bölümünde **Source: Deploy from a branch** seç.
7. **Branch: main**, **Folder: /(root)** seçip **Save** de.
8. GitHub Pages tarafından verilen site adresini aç. Yayın birkaç dakika sürebilir.

GitHub kullanıcı adın `USERNAME` ise:

- Ana sayfa: `https://USERNAME.github.io/speed-vortex-legal/`
- Privacy Policy: `https://USERNAME.github.io/speed-vortex-legal/privacy.html`
- Terms of Service: `https://USERNAME.github.io/speed-vortex-legal/terms.html`

`USERNAME` kısmını GitHub kullanıcı adınla değiştir. Repository ismi farklıysa adresi de buna göre değiştir.

## Unity bağlantısı

Oyundaki `SettingsManager.cs` bileşeninin Inspector alanlarına şunları yaz:

- `Privacy Policy Url`: yayınlanan `privacy.html` adresi
- `Terms Of Service Url`: yayınlanan `terms.html` adresi

Kodda yazan varsayılan linkler değil, Inspector'da saklanmış linkler öncelikli olabilir. Test ederek doğrula.

## App Store Connect bağlantısı

**App Store Connect → Speed Vortex → App Privacy → Privacy Policy → Edit** bölümüne yayınlanan `privacy.html` linkini koy. Terms linkini oyun içindeki Settings alanında da erişilebilir tut.

## Yayın öncesi kontrol — ÖNEMLİ

Hazırladığımız bu metinler oyunun sağladığın C# dosyalarındaki özellikleri esas alan taslaklardır. Unity Ads, Unity IAP, Apple Game Center, yerel kayıtlar ve Remove Ads ele alınmıştır. 

1. iOS derlemende gerçekten **ironSource / LevelPlay / Ad Quality** gibi ek reklam SDK'ları etkinse Privacy Policy'deki sağlayıcı bilgilerini bu nihai SDK listesine göre güncelle. Ad Quality Xcode hatası tek başına SDK'nın kullanıcılardan veri işlediğini kanıtlamaz.
2. App Tracking Transparency (ATT) izin istemi ve UK/AB reklam rızası akışının gerçekten uygulandığını kontrol et.
3. Oyunun özellikle çocuklara yönelik tasarlanıp tasarlanmadığı, mağaza yaş derecelendirmesi, üçüncü taraf SDK veri toplama beyanları ve bölgeye özgü haklar doğru yansıtılmalı.
4. Bu sayfalar App Store Connect'teki **App Privacy veri toplama** sorularının yerine geçmez; onları ayrıca doldurman gerekir.
5. Yayından önce hukuki metinleri nihai entegrasyonlarına ve gereksinimlerine göre kontrol et. Bu paket hukuki danışmanlık değildir.
