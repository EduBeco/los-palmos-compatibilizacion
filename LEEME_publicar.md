# Publicar en GitHub Pages — Observaciones Estructuras Los Palmos

Contenido de esta carpeta (todo se sube tal cual):

- `index.html`: el dashboard. Lee solo `REV02_EBC.xlsx` y las imágenes de `img/`
- `REV02_EBC.xlsx`: las observaciones (columnas NUM, DESCRIPCION, REFERENCIA…)
- `img/02.png`, `img/03.png`…: una imagen por observación, nombrada con su número
- `.nojekyll`: archivo vacío que evita que GitHub procese la carpeta (no lo borres)

> Si abres `index.html` con doble clic, no carga datos: el navegador bloquea la
> lectura del Excel desde un archivo local. En GitHub Pages funciona normal.

## 1. Subir a GitHub
1. En github.com → **New repository** → nombre p. ej. `los-palmos-estructuras` → Public → Create.
2. **Add file → Upload files** → arrastra el CONTENIDO de esta carpeta (index.html, el .xlsx, la carpeta img y .nojekyll) → Commit.
   - Si Windows oculta `.nojekyll`, créalo en GitHub: Add file → Create new file → nombre `.nojekyll` → Commit vacío.

## 2. Activar Pages
Settings → Pages → Source: **Deploy from a branch** → Branch `main` / `/ (root)` → Save.
En 1–2 minutos queda en `https://TUUSUARIO.github.io/los-palmos-estructuras/`.

## 3. Conectar tu dominio
1. Settings → Pages → **Custom domain**: escribe p. ej. `lospalmos.demstudio.pe` → Save.
2. En el panel DNS de tu dominio:
   - Subdominio: registro **CNAME**, nombre `lospalmos`, valor `TUUSUARIO.github.io`
   - Dominio raíz (sin subdominio): 4 registros **A** → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
3. Cuando GitHub verifique el DNS, marca **Enforce HTTPS**.

## 4. Actualizar en próximas revisiones
- Edita `REV02_EBC.xlsx` (mismo nombre y columnas) y vuelve a subirlo: la web se actualiza sola.
- Para marcar una observación como subsanada, agrega una columna **ESTADO** y escribe `SUBSANADO`.
- Imágenes nuevas: súbelas a `img/` con el número de la observación (`15.png`).
- Para una nueva revisión (REV03) con otro nombre de Excel, cambia `EXCEL_FILE` al inicio del script en `index.html`.

## Privacidad
GitHub Pages es público para cualquiera que tenga el link, aunque el repositorio sea privado.
