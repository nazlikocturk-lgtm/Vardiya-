**Shift Scheduler — APK oluşturma (telefonla yapılabilir adımlar)**

Özet: Bu paket (repo) içindeki kod GitHub'a yüklenince, GitHub Actions otomatik olarak APK oluşturur ve size indirebileceğiniz bir dosya verir.

ADIMLAR (telefonla, basit):
1. GitHub hesabı oluşturun: https://github.com (telefon tarayıcınızdan).
2. GitHub'a giriş yaptıktan sonra sağ üstten '+' -> 'New repository' seçin.
   - Repository name: shiftscheduler
   - Public veya Private olabilir.
   - Create repository butonuna basın.
3. Telefon tarayıcınızda GitHub repo sayfasına gidin. 'Add file' -> 'Upload files' seçin.
   - Daha önce indirdiğiniz ZIP (shift_app.zip) içeriğini açıp içindeki tüm dosyaları seçip yükleyin.
   - Eğer ZIP içeriğini açamıyorsanız, GitHub mobil 'Upload files' ekranına folder-by-folder yükleyin. (Yardımcı olacak biri 5-10 dk içinde halledebilir.)
4. Dosyaları yükleyip 'Commit changes' yaptıktan sonra, repo ana sayfasında 'Actions' sekmesine gidin.
5. Actions sekmesinde 'Android APK build' workflow'u göreceksiniz. 'Run workflow' veya 'Run workflow' butonuna tıklayın.
6. İş başladıktan sonra (genelde 1-3 dakika) Actions -> workflow run -> 'Artifacts' bölümünde 'app-debug-apk' dosyası gözükecek. Ona tıklayıp APK'yı indirin.
7. Telefonunuzda 'Ayarlar -> Güvenlik -> Bilinmeyen kaynaklar' izinlerini verin (Android sürümüne göre değişir).
8. İndirilen `app-debug.apk` dosyasını açıp yükleyin. Uygulama yüklenecektir.

Notlar:
- Bu yöntem bilgisayar gerektirmez ama GitHub hesabı ve internet bağlantısı gerektirir.
- Eğer bu adımlar zor gelirse, ZIP'i bir bilgisayarı olan arkadaşınıza gönderebilir ve o kişiden 'GitHub'a yükleyip Actions çalıştırmasını' isteyebilirsiniz. Ben gereken dosyaları sizin için hazırladım.
- Oluşacak APK debug imzalı olacaktır; normal kullanım için uygundur. Google Play'e yüklemek istiyorsanız release imzalama gerekir.

Eğer isterseniz ben bu repo paketini bir ZIP içinde tekrar hazırlayıp vereyim; siz sadece 'ZIP'i GitHub'a yükleyin' diyebilirsiniz. Hazır ZIP aşağıda.
