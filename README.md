# Ders Modu

Ders çalışmak için Claude skill'leri. Her skill `skills/` altında kendi klasöründe durur.

| Skill | Ne yapar |
|---|---|
| [pdf-ders-calisma](skills/pdf-ders-calisma/SKILL.md) | Ders çalışmak için PDF'lerin var ama nasıl çalışacağını bilmiyorsan bu skill'i dene. Slaytları bölümlere ayırır ve seni adım adım çalıştırır. "Ders Çalışma Moduna geç" yazarak başlatabilirsin. |

## Kurulum

Hangi yapay zekâyı kullanıyorsan onun bölümüne bak.

### Claude (claude.ai, masaüstü veya mobil uygulama)

1. [pdf-ders-calisma.zip](https://github.com/IEmreErtekin/ders-modu/raw/main/skills/pdf-ders-calisma.zip) dosyasını indir.
2. Claude'da **Settings → Capabilities** bölümüne git ve **Skills** altındaki **Upload skill** ile zip'i yükle. (Skills bölümü görünmüyorsa aynı sayfada **Code execution**'ı aç.)
3. Yeni bir sohbette "Ders Çalışma Moduna geç" yaz.

### ChatGPT

1. [SKILL.md](https://github.com/IEmreErtekin/ders-modu/blob/main/skills/pdf-ders-calisma/SKILL.md) dosyasını aç, sağ üstteki kopyala düğmesiyle metni kopyala ve en üstteki `---` çizgileri arasındaki kısmı sil.
2. ChatGPT'de sol menüden **New project** ile yeni bir proje aç (ör. "Ders Modu").
3. Projenin ayarlarında **Instructions** kutusuna metni yapıştır ve kaydet.
4. Ders çalışacağın zaman bu projenin içinde yeni sohbet aç ve PDF'ini yükle.

### Gemini

1. Aynı şekilde [SKILL.md](https://github.com/IEmreErtekin/ders-modu/blob/main/skills/pdf-ders-calisma/SKILL.md) metnini kopyala ve en üstteki `---` arasındaki kısmı sil.
2. Gemini'de sol menüden **Gem yöneticisi → Yeni Gem**'e tıkla ve adını yaz (ör. "Ders Modu").
3. Metni **Talimatlar** kutusuna yapıştır ve kaydet.
4. Ders çalışacağın zaman bu Gem'i açıp PDF'ini yükle.

### Claude Code ve dosya kurabilen diğer asistanlar

Bu reponun adresini kopyala, sohbete yapıştır ve "bunu yükle" de:

```
https://github.com/IEmreErtekin/ders-modu
```

Ya da `skills/pdf-ders-calisma` klasörünü elle `~/.claude/skills/` altına kopyala.
