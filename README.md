# Ders Modu

Ders çalışmak için Claude skill'leri. Her skill `skills/` altında kendi klasöründe durur.

| Skill | Ne yapar |
|---|---|
| [pdf-ders-calisma](skills/pdf-ders-calisma/SKILL.md) | Ders çalışmak için PDF'lerin var ama nasıl çalışacağını bilmiyorsan bu skill'i dene. Slaytları bölümlere ayırır ve seni adım adım çalıştırır. "Ders Çalışma Moduna geç" yazarak başlatabilirsin. |

## Kurulum

En kolay yol: bu reponun adresini kopyala, kullandığın AI sohbetine yapıştır ve "bunu yükle" de.

```
https://github.com/IEmreErtekin/ders-modu
```

Bu, dosya indirip kurabilen asistanlarda (ör. Claude Code, Claude masaüstü uygulaması) çalışır. Asistanın bunu yapamıyorsa elle kur:

- **Claude Code:** `skills/pdf-ders-calisma` klasörünü `~/.claude/skills/` altına kopyala.
- **Claude.ai:** `skills/pdf-ders-calisma` klasörünü zip'leyip Settings → Capabilities → Skills bölümünden yükle.
