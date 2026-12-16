# BTK Akademi Ders İndirici

[BTK Akademi](https://www.btkakademi.gov.tr) kurslarındaki ders videolarını, kendi hesabınızla giriş yaparak `.mp4` olarak bilgisayarınıza indiren küçük bir Python script'i.

> Yalnızca kendi hesabınızla erişebildiğiniz içerikler için, kişisel ve çevrimdışı izleme amacıyla kullanın. İndirdiğiniz videoları paylaşmayın.

## Nasıl çalışır?

1. Kurs URL'sinden kurs ID'sini alır ve kursa kaydolur.
2. Kursun bölüm ve ders listesini getirir. Bölümü ve dersi siz seçersiniz.
3. Dersi başlatıp Cinema8 video referansını alır, buradan videonun `m3u8` adresini bulur.
4. `yt-dlp` ile videoyu indirir. Dosya adı dersin başlığı olur.

## Kurulum

Python 3.9 veya üzeri gerekir.

```powershell
pip install -r requirements.txt
```

Videoların ses ve görüntü parçalarını birleştirmek için [ffmpeg](https://ffmpeg.org/download.html) kurulu ve `PATH` içinde olmalıdır. Kurulumu şu komutla kontrol edebilirsiniz:

```powershell
ffmpeg -version
```

## Erişim token'ı (ACCESS_TOKEN)

Script, BTK Akademi hesabınıza ait bir token ister.

1. Tarayıcıda btkakademi.gov.tr'ye giriş yapın.
2. `F12` ile Geliştirici Araçları'nı açıp **Network** sekmesine geçin ve sayfayı yenileyin.
3. Adresinde `api/service/v1` geçen bir isteğe tıklayın.
4. **Request Headers** içindeki `Authorization: Bearer eyJ...` değerinden `Bearer ` sonrasını kopyalayın.
5. Script'in bulunduğu klasörde `.env` adlı bir dosya oluşturup şunu yazın:

```
ACCESS_TOKEN=eyJ...kopyaladığınız-token...
```

Dikkat edilecekler:

- Eşittir işaretinin çevresine boşluk koymayın, token'ı tırnak içine almayın.
- `Bearer ` kelimesini eklemeyin, script kendisi ekler.
- Token süresi dolarsa yeniden giriş yapıp yenisini alın.
- `.env` dosyası `.gitignore` içindedir. Token hesabınıza erişim verir, kimseyle paylaşmayın ve depoya yüklemeyin.

## Kullanım

```powershell
python indir.py
```

1. Kurs sayfasının URL'sini yapıştırın. Örnek:
   `https://www.btkakademi.gov.tr/portal/course/player/deliver/mikroservis-mimarisine-giris-66423`
2. Listeden bölüm numarasını yazın.
3. Listeden ders numarasını yazın.

Video, script'in çalıştığı klasöre `Ders Başlığı.mp4` adıyla kaydedilir. Başka bir ders için script'i yeniden çalıştırın.

## Sorun giderme

| Belirti | Neden / çözüm |
| --- | --- |
| `ACCESS_TOKEN eksik veya geçersiz!` | `.env` dosyasını ve biçimini kontrol edin (yukarıdaki notlar). Süresi dolmuşsa yeni token alın. |
| `CERTIFICATE_VERIFY_FAILED` / self-signed certificate | Antivirüs (ör. Kaspersky) HTTPS trafiğini denetliyor olabilir. Script `truststore` ile Windows sertifika deposunu kullanır. Paketin kurulu olduğundan emin olun. |
| `HTTP Error 403: Forbidden` | Video sunucusu isteğin BTK oynatıcısından geldiğini kontrol eder. Script `Referer: https://cinema8.com/` başlığını gönderir. Yine de oluyorsa tarayıcıdaki `.m3u8` isteğinin başlıklarına bakıp `indir.py` içindeki `http_headers` değerini güncelleyin. |
| Başka bir dersin videosu iniyor | Eski sürümler `rawvideo/flavor` uç noktasını kullanıyordu ve bu uç nokta yanlış video döndürüyordu. Güncel sürüm `uscene/{id}` uç noktasını kullanır. |
| `Video URL bulunamadı!` | Ders video içermiyor olabilir (ör. sınav ya da doküman). Başka bir ders seçin. |

## Dosyalar

| Dosya | Açıklama |
| --- | --- |
| `indir.py` | Ana script |
| `requirements.txt` | Python bağımlılıkları (`requests`, `yt-dlp`, `python-dotenv`, `truststore`) |
| `.env` | Kişisel `ACCESS_TOKEN` değeriniz (depoya eklenmez) |
