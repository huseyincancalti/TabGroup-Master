# SSS

**Nasıl kurarım?**
[Sürüm](https://github.com/huseyincancalti/TabGroup-Master/releases) dosyasını aç, `chrome://extensions` sayfasında "Geliştirici modu" seçeneğini etkinleştir, "Paketlenmemiş öğe yükle" düğmesine basıp klasörü seç. Chrome, Edge, Brave ve Vivaldi için yapıldı.

**Python gerekli mi?**
Yalnız isteğe bağlı yerel yardımcı (native host) için gerekli; o da kapatılmış ya da kaydedilmiş grupları içe aktarmayı ve tarayıcı profilinin dışında dosya yedeğini ekler. Eklenti onsuz da çalışır.

**Gruplarım nerede tutuluyor? Bir sunucuya veri gidiyor mu?**
Tarayıcının eklenti depolamasında tutulur, isteğe bağlı bir kopyası da tarayıcının eşitleme depolamasında durur. TabGroup Master'ın sunucusu, hesabı ya da telemetrisi yok.

**Gruplarımı nasıl güvende tutarım?**
Dashboard'daki "Export JSON" düğmesini kullan. Yerel yardımcı kuruluysa tarayıcı profilinin dışına da bir yedek dosyası yazılır; Windows'ta `%LOCALAPPDATA%\TabGroupMaster` altında.

**"Import" ya da "Test Connection" sürekli kopuyor. Ne yapabilirim?**
Bu genellikle açık kalmış bir yardımcı işlemden olur: Görev Yöneticisi'nde `python.exe` ya da `pythonw.exe` işlemini sonlandır, eklentiyi yeniden yükle ve "Test Connection" düğmesine tekrar bas. Kayıtlı grupların etkilenmez.

**Nasıl güncellerim?**
Önce JSON yedeği al, yeni sürümü aynı klasörün üzerine aç ve `chrome://extensions` sayfasında yenile düğmesine bas.

**Ücretsiz mi?**
Evet. MIT lisanslı; ödeme ya da hesap yok.
