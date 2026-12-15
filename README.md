# Ders Modu

Ders çalışmak için yapay zekâ skill'leri. Claude, ChatGPT ve Gemini ile kullanılabilir. Her skill `skills/` altında kendi klasöründe durur.

| Skill | Ne yapar |
|---|---|
| [pdf-ders-calisma](skills/pdf-ders-calisma/SKILL.md) | Ders çalışmak için PDF'lerin var ama nasıl çalışacağını bilmiyorsan bu skill'i dene. Slaytları bölümlere ayırır ve seni adım adım çalıştırır. "Ders Çalışma Moduna geç" yazarak başlatabilirsin. |

## pdf-ders-calisma neler yapar?

- PDF'i baştan sona okur ve önce bir plan gösterir: hangi parçada ne anlatılacağı ve slayttaki hangi örneklerin (sayfa numarasıyla) nerede çözüleceği.
- Slaytları uzunluğuna göre 2 ile 6 arası, birbirine yakın uzunlukta parçaya böler. Problem set'lerde soru soru ilerler.
- Her parçayı Türkçe ve kısa anlatır. Terimler, slayttaki örnekler ve sorular İngilizce kalır.
- Slayttaki her örneği eksiksiz çözer ve sayfasını yazar, ör. "(Slayttaki örnek, sf. 7)".
- Bir formül ilk geçtiğinde içindeki her harfin ne anlama geldiğini yazar.
- Sayısal çözümleri adım adım ve birimleriyle gösterir. Zor bir sorudan önce daha basit bir hâlini çözer.
- Her parçanın sonunda konunun mantığıyla ilgili en fazla 3 İngilizce soru sorar ve cevaplarını verir. Hesaplanacak bir şey varsa bir de senin çözmen için sınav tarzı bir soru ekler.
- Sen "devam" yazmadan bir sonraki parçaya geçmez. Soruyu çözmeden "devam" dersen kısaca çözüp devam eder.

## Kurulum

Hangi yapay zekâyı kullanıyorsan onun bölümüne bak.

### Claude (claude.ai, masaüstü veya mobil uygulama)

1. [pdf-ders-calisma.zip](https://github.com/IEmreErtekin/ders-modu/raw/main/skills/pdf-ders-calisma.zip) dosyasını indir.
2. Claude'da **Settings → Capabilities** bölümüne git ve **Skills** altındaki **Upload skill** ile zip'i yükle. (Skills bölümü görünmüyorsa aynı sayfada **Code execution**'ı aç.)
3. Yeni bir sohbette "Ders Çalışma Moduna geç" yaz.

### ChatGPT

1. [SKILL.md](https://github.com/IEmreErtekin/ders-modu/blob/main/skills/pdf-ders-calisma/SKILL.md) dosyasını aç, sağ üstteki kopyala düğmesiyle metni kopyala.
2. ChatGPT'de sol menüden **New project** ile yeni bir proje aç (ör. "Ders Modu").
3. Projenin ayarlarında **Instructions** kutusuna metni yapıştır ve kaydet.
4. Ders çalışacağın zaman bu projenin içinde yeni sohbet aç ve PDF'ini yükle.

### Gemini

1. [SKILL.md](https://github.com/IEmreErtekin/ders-modu/blob/main/skills/pdf-ders-calisma/SKILL.md) dosyasını aç, sağ üstteki kopyala düğmesiyle metni kopyala.
2. Gemini'de sol menüden **Gem yöneticisi → Yeni Gem**'e tıkla ve adını yaz (ör. "Ders Modu").
3. Metni **Talimatlar** kutusuna yapıştır ve kaydet.
4. Ders çalışacağın zaman bu Gem'i açıp PDF'ini yükle.

### Claude Code ve dosya kurabilen diğer asistanlar

Bu reponun adresini kopyala, sohbete yapıştır ve "bunu yükle" de:

```
https://github.com/IEmreErtekin/ders-modu
```

Ya da `skills/pdf-ders-calisma` klasörünü elle `~/.claude/skills/` altına kopyala.
