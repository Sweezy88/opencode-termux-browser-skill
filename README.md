# Termux + OpenCode: Browser Research Skill

OpenCode agent'ının web araştırmasını düz `websearch` / `webfetch` yerine **gerçek
tarayıcı üzerinden** yapmasını sağlayan tek skill. Termux + proot içinde yaşadığımız
gerçek deneyimden derlendi: JavaScript'li sayfalar, Cloudflare korumalı siteler,
PDF'ler, fotoğraflar ve giriş/şifre gereken akışların hepsini kapsar.

## Bu ne işe yarar?

- Agent, Firefox'u senin telefonunda (Termux:X11 ekranında) açar, sitelerde insan gibi gezer
- Şifre, 2FA kodu veya onay penceresi çıkınca agent durur; şifreni **kendin telefonda yazarsın** (agent'a yazılmaz)
- CAPTCHA / "Verify you are human" kutusuna gerçek tıklaman gerekir — sentetik tıklamalar Cloudflare tarafından reddediliyor
- Tarayıcı sadece araştırma sırasında açık kalır, bitince kapanır (telefon RAM'i önemli!)

## Gereksinimler

- Android telefon + [Termux](https://f-droid.org/en/packages/com.termux/)
- Termux içinde proot-distro (örn. Ubuntu) ve OpenCode
- [OpenCode Browse](https://opencode.ai/product/browse) — resmi kurulum:
  `curl -fsSL https://opencode.ai/browse/install | bash`
- Firefox binary'si (proot içinde çalışır durumda; yoksa tarball indirip çıkar)
- Headed (ekranlı) mod için ayrıca telefona **Termux:X11** uygulaması
  (F-Droid: `com.termux.x11` veya GitHub sürümleri, arm64 APK)

## Kurulum

1. Browse'u kur (yukarıdaki komut). `browse` MCP server'ı OpenCode config'ine eklenir.
2. Bu repodaki `skills/browser-research/` klasörünü kopyala:
   - Global: `~/.config/opencode/skills/browser-research/SKILL.md`
   - Proje içi: `<proje>/.opencode/skills/browser-research/SKILL.md`
3. `SKILL.md` içindeki `<FIREFOX_BIN>` kısmını kendi Firefox yolunla değiştir
   (`which firefox` yazarak bulabilirsin).
4. OpenCode'u kapatıp aç (skill'ler açılışta yüklenir).

## Headed mod (ekranlı giriş) için Termux tarafında bir kez

Proot içinde **değil**, Termux'un kendi komut satırında:

```bash
pkg install termux-x11
termux-x11 :0 &
```

Sonrası skill'de adım adım yazılı: agent soketi köprüler, headed Firefox'u başlatır,
pencere Termux:X11 ekranında belirir.

## Bilinen sınırlar (dürüst notlar)

- Chrome, proot içinde SIGTRAP ile ölüyor (V8'in 4 GiB rezervasyonu proot'ta başarısız)
  — bu yüzden düzen Firefox + WebDriver BiDi kullanıyor, extension gerekmiyor.
- Sayfalar `navigator.webdriver = true` görebiliyor; sert Cloudflare duvarları
  ("Just a moment...") bu düzende geçilemiyor, bazen Firefox'u bile düşürüyor.
  Yumuşak koruma ve Turnstile checkbox'ları (senin gerçek tıklamanla) geçiyor.
- Firefox birkaç yüz MB ile 1 GB+ RAM yiyebilir: skill, tarayıcıyı ihtiyaç anında
  açıp bitince kapatmayı söyler.

## Güvenlik

- Şifre/2FA kodunu asla sohbete yazma; telefonda Firefox penceresine kendin yaz.
- Kendi kurulumunun IP adresi, pairing kodu, token gibi özel bilgilerini
  skill kopyasına ekleme — genel şablonda yer tutucular kullanıldı.

---

English summary: An OpenCode skill that makes the agent do web research through a real
Firefox browser (headless, or headed via Termux:X11 for manual login/2FA/captcha
handoff) instead of plain websearch/webfetch — built from real Termux/proot experience.

MIT lisansı ile herkese açık. İyi araştırmalar!
