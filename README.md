# Ders Modu

Ders çalışmak için Claude skill'leri. Her skill `skills/` altında kendi klasöründe durur.

| Skill | Ne yapar |
|---|---|
| [pdf-ders-calisma](skills/pdf-ders-calisma/SKILL.md) | Ders çalışmak için PDF'lerin var ama nasıl çalışacağını bilmiyorsan bu skill'i dene. Slaytları bölümlere ayırır ve seni adım adım çalıştırır. "Ders Çalışma Moduna geç" yazarak başlatabilirsin. |

## Kurulum

**Claude Code:** skill klasörünü `~/.claude/skills/` altına kopyala:

```bash
git clone https://github.com/IEmreErtekin/ders-modu.git
cp -r ders-modu/skills/pdf-ders-calisma ~/.claude/skills/
```

**Claude.ai / masaüstü uygulaması:** skill klasörünü zip'leyip Settings → Capabilities → Skills bölümünden yükle.
