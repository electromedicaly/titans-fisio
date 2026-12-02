# TITANS Fisio — manual web interactivo con acceso por clave

Se publica solo en https://titans-fisio.electromedicaly.com cada vez que se sube un cambio a la rama `main`
(GitHub Actions → `.github/workflows/publicar.yml` → Worker de Cloudflare `titans-fisio-acceso` con base D1 del mismo nombre).

- `public/index.html` · portada pública: vídeo de inicio, clave (`ramason`) y registro.
- `public/app/` · el manual (solo accesible después de entrar) + `seguimiento.js` (medición de uso).
- `worker.js` · servidor: clave, registro, medición, panel `/panel`, aviso `/privacidad`, informe semanal.
- `wrangler.toml` · configuración (clave, base de datos, dominio, aviso de privacidad, informe).
- `schema.sql` · tablas de la base de datos.
- `CLAVE-PANEL.bat`, `PUBLICAR.bat`, `publicar.ps1` · para hacerlo desde el ordenador si hiciera falta.

Secretos en GitHub: `CLOUDFLARE_API_TOKEN` y `CLOUDFLARE_ACCOUNT_ID`. La clave del panel (`ADMIN`) se guarda en Cloudflare con `CLAVE-PANEL.bat`.
