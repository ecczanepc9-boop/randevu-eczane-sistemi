# Randevu uygulaması — kurulum rehberi

> **Önce zip dosyasını açın:** zip dosyasına sağ tıklayın → **Tümünü ayıkla**. Dosyaları zip'in içinden çift tıklayarak açmayın.

Bu klasörde iki sayfa var:

| Sayfa | Kim kullanır | Adres |
|---|---|---|
| `index.html` | Hastalar (üyelik yok) | `https://SITENIZ.netlify.app` |
| `admin.html` | Yalnızca yönetici (şifreli, telefona uygulama olarak yüklenir) | `https://SITENIZ.netlify.app/admin.html` |

Veriler ücretsiz **Firebase** (Google) veritabanında durur. Site ücretsiz **Netlify** üzerinde yayınlanır. Toplam süre yaklaşık 20 dakika, kod yazmanız gerekmez.

---

## 1. Firebase projesi oluşturun
1. https://console.firebase.google.com adresine Google hesabınızla girin.
2. **Proje oluştur** → bir ad verin (ör. `randevu-sistemi`) → Google Analytics'i kapatabilirsiniz → **Oluştur**.

## 2. Veritabanını açın
1. Sol menü **Build → Firestore Database → Create database**.
2. Konum: **europe-west** (ör. `europe-west3`), mod: **Production mode** → **Create**.
3. Üstteki **Rules** sekmesine geçin. Oradaki metni silip bu klasördeki **`firestore.rules`** dosyasının tamamını yapıştırın.
4. `yonetici@ornek.com` yazan yere kendi e-postanızı **küçük harfle** yazın. Bu sizi ana yönetici yapar. Diğer yöneticileri sonradan uygulamanın **Yöneticiler** sekmesinden onaylarsınız.
5. **Publish** (Yayınla).

## 3. Yönetici hesabını oluşturun
1. Sol menü **Build → Authentication → Get started**.
2. **Sign-in method** → **Email/Password** → etkinleştir → Kaydet.
3. **Users** sekmesi → **Add user** → 2. adımda yazdığınız e-posta ve bir şifre girin.

## 4. Bağlantı bilgilerini sayfalara girin
1. Firebase'de sol üstteki ⚙ → **Proje ayarları** → aşağıda **Uygulamalarınız** → **</>** (Web) simgesi.
2. Bir ad verin (ör. `randevu`) → **Uygulamayı kaydet**. *(Firebase Hosting kutusunu işaretlemeyin.)*
3. Çıkan `firebaseConfig = { ... }` değerlerini (apiKey, authDomain, projectId, storageBucket, messagingSenderId, appId) **hem `index.html` hem `admin.html`** dosyasında `BURAYA_YAPISTIRIN` yazan yerlere kopyalayın. Dosyayı Not Defteri ile açın (sağ tık → Birlikte aç → Not Defteri), `AYARLAR` yazan bölümü bulun (Ctrl+F). İki dosyada da aynı değerler olmalı.
4. WhatsApp numarası (`905539615336`) zaten yazılı; değişirse aynı bölümden (iki dosyada da) düzeltin.

> Bu bilgiler gizli şifre değildir; sitenin veritabanını bulmasını sağlar. Güvenliği 2. adımdaki kurallar sağlar.

## 5. Siteyi yayınlayın (Netlify)
1. https://app.netlify.com/drop adresine gidin, ücretsiz hesap açın (Google ile giriş yapabilirsiniz).
2. **Bu klasörün tamamını** sayfadaki alana sürükleyip bırakın. Birkaç saniyede `https://rastgele-ad.netlify.app` gibi bir adres verir.
3. **Site configuration → Change site name** ile adı değiştirin (ör. `esra-unlu-randevu` → `https://esra-unlu-randevu.netlify.app`).
4. Sonradan bir dosyayı değiştirirseniz: Netlify'da sitenin **Deploys** sekmesine klasörü yeniden sürükleyin.

## 6. Site adresine giriş izni verin
Firebase → **Authentication → Settings → Authorized domains → Add domain** → `esra-unlu-randevu.netlify.app` (kendi adresiniz) → Ekle.
*(Bu yapılmazsa yönetici girişi çalışmaz.)*

## 7. Yönetici uygulamasını telefona yükleyin
1. Bilgisayarda `https://SITENIZ.netlify.app/admin.html` açın ve giriş yapın.
2. **Uygulama ve bağlantılar** sekmesindeki **QR kodu** telefonla okutun.
3. **Android (Chrome):** ⋮ menü → *Uygulamayı yükle* / *Ana ekrana ekle*.
   **iPhone (Safari):** Paylaş ⬆ → *Ana Ekrana Ekle*.
4. Telefonda **Randevu** simgesi çıkar; açıp aynı e-posta ve şifreyle giriş yapın.

## 8. Hasta listesini yükleyin
Yönetici panelinde **Hastalar** sekmesi → **Excel'den hasta yükle** → `Hastalar_....xlsx` dosyanızı seçin.
Liste yalnızca yöneticiye görünür; hastaların hiçbiri başka birinin adını, telefonunu veya TC numarasını göremez.

## 9. Hastalara bağlantıyı verin
- Hasta bağlantısı: `https://SITENIZ.netlify.app`
- **Uygulama ve bağlantılar** sekmesinden kopyalayıp WhatsApp Business karşılama mesajınıza ekleyin, örneğin:
  > Merhaba, online randevu almak için tıklayın (üyelik gerekmez): https://SITENIZ.netlify.app
- Aynı sekmedeki hasta QR kodunu yazdırıp girişe asabilirsiniz.

---

## Günlük kullanım
- **Ajanda:** Panelin en üstünde. Günün saatlik programı (randevular ve işler), yapılacaklar listesi, önümüzdeki 14 günün önemli tarihleri ve randevuları, uyarılar. **+ İş veya önemli tarih ekle** ile depo siparişi, SGK fatura teslimi gibi işleri saatli, öncelikli ve tekrarlı (her gün / hafta / ay) ekleyin. **Bildirimleri aç** derseniz uygulama açıkken randevu ve işlerden 15 dakika önce, son gün yaklaşan tarihlerde ve saat 12:00'de gönderilmemiş hatırlatmalar için telefon bildirimi gelir.
- **Talepler:** Hastaların gönderdiği talepleri **Onayla / Reddet**. Onaylayınca saat herkese dolu görünür; isterseniz tek tıkla WhatsApp onay mesajı gönderirsiniz. Onaylanmayan talep randevuya dönüşmez.
- **Hatırlatmalar:** Her gün 12:00'de açın; yarının (cumartesi günü pazartesinin) randevu sahiplerine **WhatsApp'ta hatırlat** ile "katılacak mısınız?" mesajı gönderin, gelen yanıta göre **Katılacak / Gelmeyecek** işaretleyin.
- **Randevu ekle:** Telefonla veya yüz yüze alınan randevuları buradan ekleyin (yalnızca yönetici).
- **Randevular:** Yaklaşan randevular, iptal.
- **Günü randevuya kapat:** Takvimden günü seçin, saatlerin üstündeki **Günü randevuya kapat** düğmesine basın. Hastalar o günü seçemez; tekrar açmak için **Günü aç**.
- **Yöneticiler:** Yönetici olmak isteyen kişi uygulamanın giriş ekranındaki **Yönetici erişimi isteyin** bağlantısından adı, e-postası ve şifresiyle başvurur. Başvuru bu sekmeye düşer; **Onayla** derseniz o kişinin uygulaması kendiliğinden panele açılır. Yetkiyi aynı sekmeden kaldırabilirsiniz.

## Çalışma saatleri
- Ecz. Efe Sarp Kaya: 30 dakikalık randevular, 11:00–17:30 (son randevu 17:00–17:30)
- Kiraz Yıldırım (cilt bakımı): 1 saatlik randevular, aralarda 15 dakika mola: 13:00–14:00, 14:15–15:15, 15:30–16:30 (günde 3 randevu)
- Bugünden itibaren 1 ay açık, pazartesi–cumartesi, pazar kapalı.

Bu saatleri değiştirmek için `index.html` ve `admin.html` içindeki `CLINICS` bölümünü düzenleyin (dakika cinsinden: 660 = 11:00, 780 = 13:00, 1050 = 17:30, 1080 = 18:00; `dur` randevu süresi, `gap` aradaki mola).

## Maliyet
Firebase'in ücretsiz planı (Spark) ve Netlify'ın ücretsiz planı bu kullanım için yeterlidir; kredi kartı gerekmez.
