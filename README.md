Kısa video üretim hattı

Haber kaynaklarını (RSS) tarar, İngilizce bir senaryo yazar, seslendirir, altyazı zamanlaması çıkarır, dikey (1080x1920) video üretir ve **onayınızdan sonra** YouTube'a yükler.

## Akış

1. Haberleri topla (`research.py`)
2. Senaryo yaz, kaynak bağlantısını doğrula (`write_script.py`)
3. Seslendir (`narrate.py`)
4. Kelime zamanlamasından altyazı çıkar (`captions.py`)
5. Arka planları ve metin katmanlarını hazırla (`visuals.py`)
6. FFmpeg ile kurgula (`render.py`)
7. Artifact olarak kaydet, sonra **production** ortamında onay bekle
8. Onaydan sonra YouTube'a gizli (private) olarak yükle (`upload_youtube.py`)

## Kurulum

1. Dosyaları depoya ekleyin.
2. **Settings > Secrets and variables > Actions** içine şunları ekleyin:
   - `OPENAI_API_KEY` (zorunlu: senaryo, seslendirme, altyazı)
   - `PEXELS_API_KEY` (isteğe bağlı: stok video için)
   - `YT_CLIENT_ID`, `YT_CLIENT_SECRET`, `YT_REFRESH_TOKEN` (YouTube yükleme için)
3. **Settings > Environments > New environment** ile `production` adında bir ortam oluşturun ve **Required reviewers** kısmına kendinizi ekleyin. Onay adımı budur.
4. İsteğe bağlı: telifsiz bir müziği `assets/music.mp3` olarak ekleyin. Yoksa müzik eklenmez.
5. **Actions > Kısa video üretimi > Run workflow** ile ilk denemeyi yapın.

## YouTube yenileme anahtarı (bir kez, bilgisayarda)

1. Google Cloud Console'da bir proje oluşturun ve **YouTube Data API v3**'ü etkinleştirin.
2. OAuth istemcisi oluşturun (tür: Desktop app) ve `client_secret.json` dosyasını indirin.
3. OAuth onay ekranını **Testing** yerine **In production** durumuna alın. Testing modunda yenileme anahtarı yaklaşık 7 gün sonra geçersiz olur.
4. Dosyanın bulunduğu klasörde çalıştırın:

```
pip install google-auth-oauthlib
python -c "from google_auth_oauthlib.flow import InstalledAppFlow as F; c = F.from_client_secrets_file('client_secret.json', ['https://www.googleapis.com/auth/youtube.upload']).run_local_server(port=0); print(c.refresh_token)"
```

Ekrana çıkan değeri `YT_REFRESH_TOKEN` olarak kaydedin. `client_secret.json` içindeki `client_id` ve `client_secret` değerlerini de `YT_CLIENT_ID` ve `YT_CLIENT_SECRET` olarak ekleyin.

## Ayarlar

- `config/feeds.txt`: haber kaynakları (her satıra bir RSS adresi)
- `config/settings.json`: süre, sahne sayısı, model adları, ses, altyazı konumu, müzik sesi, YouTube gizlilik düzeyi

## Önemli notlar

- Model adları, ses seçenekleri ve fiyatlar zamanla değişir. `config/settings.json` içindeki model adlarını kullandığınız API'nin güncel dokümanıyla karşılaştırın.
- Senaryo yalnızca RSS özetindeki bilgileri kullanmalıdır, ama yapay zekâ hata yapabilir. Videoyu her zaman onaylamadan önce kontrol edin. Artifact'te `script.json` ve `final.mp4` dosyaları bulunur.
- YouTube, yüklenen Shorts için yapay zekâ ile üretilmiş içerik beyanı isteyebilir. Yükledikten sonra YouTube Studio'da işaretleyin.
- Doğrulanmamış API projeleri yalnızca özel (private) yükleme yapabilir. Gizlilik düzeyi `settings.json` içinde `private` olarak ayarlıdır.
- Kaynak geçmişi `history/used.json` dosyasında tutulur ve her çalıştırmada otomatik commit edilir. Ana dal korumalıysa bu adım başarısız olabilir.
