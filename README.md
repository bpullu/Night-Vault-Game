# Night Vault

İki telefonla, konuşarak oynanan 5 dakikalık bir işbirliği oyunu. Biriniz kasanın başında, diğeriniz şifre kitapçığında. Süre bitmeden ve alarm çalmadan kasayı birlikte açmaya çalışıyorsunuz.

**Oyna:** https://bpullu.github.io/night-vault-game/

## Roller

- **Kasacı:** Kasayı görür ve dokunur, kitapçığı göremez. Kablo renklerini, sembolleri ve lambaları anlatır.
- **Rehber:** Kitapçığı okur, kasayı göremez. Soru sorar ve doğru hamleyi söyler.

## Nasıl oynanır

1. İki telefonda oyunu açın. Biriniz **Kasacı**, diğeriniz **Rehber** seçsin.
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

## Teknik notlar

- Tek bir `index.html` dosyası. Kurulum ve derleme gerekmez, dosyayı tarayıcıda açmanız yeterli.
- GitHub Pages sürümünde iki telefon birbirine bağlı değildir. Oyun tamamen oynanır, ama Rehber ekranında kalan süre, hatalar ve sonuç görünmez.
- Telefonların canlı bağlı olduğu sürüm Claude üzerinde yayınlanan sayfadır. O sürümde Rehber süreyi, hataları ve çözülen kilitleri canlı görür.
