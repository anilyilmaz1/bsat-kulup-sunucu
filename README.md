# Bilişim Sistemleri Altyapı ve Teknolojileri — Kulüp Sunucusu

- **Ad Soyad:** Anıl Yılmaz
- **Yayın Portu:** 8001

## Proje Adımları Özeti

- **Adım 0 (Depo ve Ortam Kurulumu):** GitHub üzerinde `bsat-kulup-sunucu` deposu oluşturuldu, SSH anahtarı tanımlandı ve depo WSL Ubuntu ortamına klonlandı.
- **Adım 1 (Makine Analizi):** `free`, `df`, `nproc` ve `ip` komutlarıyla sistemin RAM, disk, işlemci çekirdeği ve ağ bilgileri incelenerek `kanitlar/1-makine.txt` dosyasına kaydedildi.
- **Adım 2 (Kulüp Klasörü ve İzinler):** `kulup` grubu oluşturuldu, kullanıcı gruba eklendi ve `/srv/kulup` dizininin erişim izinleri `775` (`drwxrwxr-x`) olarak ayarlandı.
- **Adım 3 (Web Sunucusu):** Nginx kuruldu, `8001` portunu dinleyecek ve kök dizin olarak `/srv/kulup` klasörünü kullanacak şekilde yapılandırılıp servis etkinleştirildi.
- **Adım 4 (Duyuru Betiği ve Cron):** `duyurular.txt` içindeki satırlardan HTML sayfası üreten `duyuru.sh` betiği yazıldı, çalıştırma izni verildi ve `crontab` ile 5 dakikada bir çalışacak şekilde zamanlandı.
- **Adım 5 (Ağ Kontrolü):** `ss` ve `curl` komutlarıyla `8001` portunun dinlendiği ve `200 OK` HTTP yanıtı döndüğü doğrulandı, sayfa tarayıcıda görüntülendi.
- **Adım 6 (Günlük İncelemesi):** `journalctl` ile Nginx servis günlükleri ve `tail` ile `/var/log/nginx/access.log` erişim kayıtlarının son satırları incelenip kaydedildi.
- **Adım 7 (Yedekleme):** `/srv/kulup` dizini `tar` komutuyla tarih damgalı `.tar.gz` arşivi olarak `~/yedek` klasörüne yedeklendi ve arşiv içeriği doğrulandı.
- **Adım 8 (Belgelendirme ve Teslim):** Proje adımlarını açıklayan `README.md` dosyası oluşturuldu ve tüm adımlar ayrı Git kayıtları halinde GitHub'a gönderildi.

## Yapay Zekâ Kullanımı

Adımlardaki komutların sözdizimini doğrulamak, Nginx yapılandırma hatasını ayıklamak ve kabuk betiği ile README düzenini kontrol etmek amacıyla yapay zekâ desteğinden yararlanıldı; tüm komutlar incelenerek kendi ortamımda çalıştırıldı ve çıktıları doğrulandı.
