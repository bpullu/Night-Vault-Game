# Night Vault

İki telefonla, konuşarak oynanan 5 dakikalık bir işbirliği oyunu. Biriniz kasanın başında, diğeriniz şifre kitapçığında. Süre bitmeden ve alarm çalmadan kasayı birlikte açmaya çalışıyorsunuz.

**Oyna:** https://bpullu.github.io/Night-Vault-Game/

## Roller

- **Kasacı:** Kasayı görür ve dokunur, kitapçığı göremez. Kablo renklerini, sembolleri ve lambaları anlatır.
- **Rehber:** Kitapçığı okur, kasayı göremez. Soru sorar ve doğru hamleyi söyler.

## Nasıl oynanır

1. İki telefonda oyunu açın. Biriniz **Yeni oda**'ya bassın, diğeri çıkan 4 haneli kodu girip **Katıl**'a bassın.
   Biriniz **Kasacı**, diğeriniz **Rehber** seçsin.
2. Kasacı zorluğu seçip **Kasayı aç**'a bassın. 5 dakika başlar.
3. Rehber önce kasanın **seri numarasını** ve **pil sayısını** sorsun. Kuralların çoğu bunlara bağlı.
4. Kasacı gördüğünü anlatır, Rehber kitapçıktan doğru hamleyi bulur.
5. **3 yanlış hamlede** alarm çalar. Bütün kilitlerin ışığı yeşil yanınca kazanırsınız.
6. Her turdan sonra rolleri değiştirin.

## Kilitler

| Kilit | Kasacı ne görür | Ne yapılır |
|---|---|---|
| Kablolar | 3–6 renkli kablo | Doğru tek kabloyu keser |
| Kadran | Bir sembol ve renkli bir lamba | Kadranı tablodaki sayıya getirir |
| Taşlar | Sembollü 4 taş | Taşlara Kasa Alfabesi'ndeki sırayla basar |
| Şifre | 3 renkli lamba | 4 haneli şifreyi girer |
| Şalterler | 5 şalter ve bir ışık | Şalterleri doğru desene getirir |

Zorluk seviyeleri: **Kolay** 3 kilit, **Normal** 4 kilit, **Zor** 5 kilit. Kasa her turda rastgele kurulur, kitapçıktaki kurallar ise hep aynıdır. Her zorluk için en iyi süre o telefonda saklanır.

## Canlı bağlantı

İki telefon, oda kodu üzerinden Firebase Realtime Database ile birbirine bağlanır:

- Rehber ekranında kalan süre, hata lambaları ve çözülen kilitler canlı görünür.
- Kasa açılınca ya da alarm çalınca sonuç ekranı ikinizde birden çıkar.
- Giriş anonimdir, kimseden hesap istenmez. Oda kodu telefonda hatırlanır.

## Teknik notlar

- Tek bir `index.html` dosyası. Kurulum ve derleme gerekmez.
- Firebase yapılandırması `index.html` içindeki `FB_CFG` nesnesinde durur. Bu bilgiler gizli değildir, veritabanını `database.rules.json` dosyasındaki kurallar korur.
- Kurallar: Yalnızca anonim girişle açılmış oturumlar, yalnızca `rooms/<4 haneli kod>` altını okuyup yazabilir. Kuralları değiştirirseniz Firebase konsolunda **Realtime Database → Rules** sekmesine yapıştırıp **Publish**'e basın.
- Oyun Claude üzerinde yayınlandığında Firebase yerine Claude'un canlı oda bağlantısını kullanır. O sürümde oda kodu gerekmez.
