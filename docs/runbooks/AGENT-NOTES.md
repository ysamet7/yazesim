# Çalışma dersleri (ajan notları)

Bir oturumda öğrenilen ve sonraki oturumların yeniden keşfetmemesi gereken şeyler. Kısa tutulur; eskiyen not silinir.

## Ortam

- Makine: macOS, Node 24, pnpm 12, Docker, Foundry, gh (girişli), gitleaks bu bilgisayarda kurulu.
- NoRiba deposu `~/Desktop/noriba` yalnız okunur; ortak kod oradan kopyalanıp uyarlanır, bağımlılık yapılmaz.
- `external/` asla çalıştırılmaz, git'e girmez.

## Paralel oturumlar

- Faz 1 tasarım oturumu aynı klasörde çalışabilir ve yalnız `docs/design/` altına yazar. Commit'lerde `git add -A` kullanılmaz; dosyalar adıyla eklenir.
- Paralel oturumlar aynı ADR numarasını alabilir (2026-12-03'te #8 ve #18 ikisi de ADR-014 yazmıştı). Yeni ADR yazmadan önce açık PR'lara bak: `gh pr list`, sonra `git show origin/<dal>:docs/DECISIONS.md | grep "^### ADR"`. Oturuma başlarken de birleşmemiş PR'lar `docs/PHASES.md`'yi eskitmiş olabilir.

## Dersler

- zsh'de `--include=*.ts` ve `echo ===` gibi `=`/glob içeren argümanlar hata verir; tırnak kullan. macOS'ta `timeout` komutu yok.
- Bash aracında karmaşık heredoc'lu komutlar güvenlik denetimine takılabilir; dosya yazmak için Write aracını kullan.
- `.env` dosyaları elle yazılmaz: `pnpm bootstrap --only=env` üretir (yeni `.env.example` anahtarı eklendiğinde de bu çalıştırılır).
- BullMQ: Redis'e hiç bağlanamamış Worker/Queue için `disconnect()` sonsuza dek bekler; `close(true)` kullan (apps/worker `closeWithin`).
- Zod 4'te `.superRefine` şemayı sarmaz; `schema.shape` hâlâ okunur (env örneği ↔ şema testi buna dayanır).
- pnpm `minimumReleaseAge` 24 saat: bir günden yeni sürüm kurulmaz; bir önceki sürümü seç.
- pino: mesaj metni `formatters.log`'dan geçmez (`hooks.logMethod` maskeler); `logger.child()` alanları `formatters.bindings`'i atlar (`onChild` maskeler). Yeni log yolu eklerken `pino-options.spec.ts`'e test ekle.
- gitleaks test dosyasındaki parola/anahtar biçimli sabitleri yakalar; test değerini çalışma anında üret (`randomBytes(...).toString('base64url')`).
- macOS git `core.ignorecase=true`: yol kontrolleri büyük/küçük harf duyarsız olmalı (`External/` = `external/`).
- Yapay zekâ anahtarı kök `.env`'de (`AI_API_KEY`, ADR-013). Dosya okunmaz; test betiği anahtarı dosyadan alır ve çıktıdan siler, yalnız uzunluğunu yazar. KragaBridge'de `/v1/responses` 404 verir; `/v1/chat/completions` ve `/v1/messages` akarak çalışır.
- `ANTHROPIC_BASE_URL` gibi sağlayıcı adres değişkenleri Claude Code'un çalıştığı kabukta asla ayarlanmaz: Claude Code da bunları okur ve kendi isteklerini oraya yollar. Bu ayarlar yalnız uygulamanın `.env` dosyasına girer.
- CI'daki bağımlılık taraması, koda dokunulmasa da yeni yayımlanan açıklar yüzünden kırmızıya dönebilir (her PR'ı engeller). Önce üst paketi güncelle; üst paket açıklı sürümü sabitliyorsa `pnpm-workspace.yaml` → `overrides` ile 24 saatten eski yamalı sürüme zorla, gerekçesini ve "üst paket düzeltince kaldır" notunu yaz.
- Veritabanı: uygulama `yazesim_app` ile bağlanır; yeni tabloyu migrasyonda `yazesim_app_rw`'ye GRANT etmeyi unutma (yalnız eklenen tabloda SELECT, INSERT).
