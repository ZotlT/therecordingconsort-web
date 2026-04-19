# therecordingconsort.com

Sitio web corporativo de **The Recording Consort S.L.** — HTML/CSS puro, Cloudflare Pages, dominio propio, sin publicidad, sin coste recurrente.

## Estructura

```
.
├── index.html                      ← landing (dark warm theme)
├── legal/
│   ├── index.html                  ← índice de documentos legales
│   ├── aviso-legal/index.html      ← Aviso Legal bilingüe ES/EN
│   └── politica-cookies/index.html ← Política de Cookies bilingüe ES/EN
├── assets/
│   ├── styles.css                  ← hoja de estilos (dark landing + light legal)
│   └── favicon.svg
├── _headers                        ← security headers (Cloudflare Pages)
├── _redirects                      ← redirects (Cloudflare Pages)
├── robots.txt
├── sitemap.xml
└── README.md
```

## Deploy en Cloudflare Pages

### 1 · Repo privado en GitHub

```bash
cd trc-site
git init && git add -A
git commit -m "Initial: landing + 2 legal documents"
git remote add origin git@github.com:ZotlT/therecordingconsort-web.git
git branch -M main && git push -u origin main
```

### 2 · Conectar Cloudflare Pages

Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
Build config:
- Framework preset: **None**
- Build command: *(vacío)*
- Build output directory: **/**

### 3 · Dominio propio

Proyecto Pages → **Custom domains** → añadir `therecordingconsort.com` y `www.therecordingconsort.com`.
SSL automático en ~5 minutos.

### 4 · (Recomendado) Email Protection

Dashboard → dominio → **Scrape Shield** → **Email Address Obfuscation** → ON.

## Actualizar un documento legal

```bash
# Editar el HTML del documento
# Actualizar la fecha en <p class="legal-meta">
git add legal/aviso-legal/index.html
git commit -m "Aviso Legal: [descripción del cambio]"
git push
# Desplegado en ~30 segundos
```

Historial forense: `git log --follow legal/aviso-legal/index.html`

## Revisar antes del primer push

1. **Email de contacto**: `info@therecordingconsort.com` en el `<script>` de `index.html`. Cambiar si el contacto correcto es otro.
2. **Lede text**: verificar que el párrafo descriptivo bajo el H1 es correcto.
3. **Logo**: usa wordmark tipográfico. Para usar un PNG/SVG propio, reemplazar el bloque `.landing-wordmark` en el header por `<img>`.

## Decisiones técnicas

- **HTML puro**: 4 páginas estáticas → cero build step, cero deuda técnica.
- **Cloudflare Pages**: gratis, sin ads, bandwidth ilimitado, SSL auto, coherencia con Email Protection.
- **Dark landing / light legal**: la landing es programa de concierto (oscuro, editorial); las páginas legales son papel (claro, máxima legibilidad para documentos largos).
- **Bilingüe en una sola página**: coincide con el Markdown fuente; un abogado puede leer el documento completo sin navegar.
- **Cormorant Garamond + Source Serif 4**: tipografía editorial clásica, coherente con el posicionamiento.

## Añadir nuevos documentos

```bash
mkdir -p legal/nuevo-documento
# Copiar plantilla desde legal/aviso-legal/index.html
# Editar contenido, <title>, canonical, breadcrumb
# Añadir link en legal/index.html y en sitemap.xml
```
