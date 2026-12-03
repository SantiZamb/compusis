# Sitio web Compusis de Colombia

El sitio se genera con `node build.js` a partir de estos archivos de datos:

| Archivo | Contenido |
|---|---|
| `productos.js` | Categorías y productos del portafolio de tecnología |
| `cursos.js` | Cursos cortos |
| `tecnicos.js` | Programas técnicos laborales |
| `sitio.js` | Contacto, sedes, grupos del menú Tecnología, industrias, guías y marcas |
| `privacidad.contenido.html` | Texto de la política de tratamiento de datos |

Cada archivo explica sus campos al inicio. Al subir un cambio a la rama `main`, GitHub Actions
genera el sitio y lo publica automáticamente (`.github/workflows/publicar.yml`).

Para verlo en tu computador:

```sh
node build.js
cd _site && python3 -m http.server 8000
```

## Publicación

- **Sitio oficial (hosting cPanel):** `www.compusis.edu.co`. Se genera con
  `HOSTING=apache OUT_DIR=_hosting node build.js`, que agrega el `.htaccess` (página 404, HTTPS,
  redirección a www y cabeceras de seguridad). GitHub Actions lo sube por FTPS en cada cambio
  cuando existen la variable `FTP_SERVER` y los secretos `FTP_USERNAME` y `FTP_PASSWORD`
  (Settings > Secrets and variables > Actions). `FTP_DIR` es opcional (por defecto `./public_html/`).
- **Vista previa:** https://santizamb.github.io/compusis/ (no indexada por buscadores).

La dirección oficial está en `BASE_URL` de `sitio.js`.
