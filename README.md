# Dachimilco 3D

Interactive 3D digital twin of the Dachimilco agrivoltaics chinampa project. Designed by [AgroWatts](https://agro-watts.com). An initiative of [AMAYAD](https://amayad.org).

**Live model:** https://laescobedo.github.io/dachimilco-3d/

This repository is the single source of truth for the Dachimilco 3D model. The live site is published with classic GitHub Pages from the `gh-pages` branch (root). Replacing `index.html` and pushing updates the live model automatically on:

- [dachimilco.com](https://dachimilco.com)
- [agro-watts.com](https://agro-watts.com)
- [amayad.org](https://amayad.org)

## How to update

1. Replace `index.html` at the root of both `main` and `gh-pages` (keep support for `?embed=1` and `?lang=es` or `?lang=en`). The live site is served from `gh-pages`.
2. Commit and push. GitHub Pages publishes the new file in about a minute. The three sites load this URL in an iframe, so they update without a new Netlify deploy.

Embed: https://laescobedo.github.io/dachimilco-3d/?embed=1&lang=es  
Full view: https://laescobedo.github.io/dachimilco-3d/?lang=es

---

## Español

Modelo 3D interactivo del proyecto agrivoltaico Dachimilco (chinampa). Diseñado por [AgroWatts](https://agro-watts.com). Iniciativa de la [AMAYAD](https://amayad.org).

**Modelo en vivo:** https://laescobedo.github.io/dachimilco-3d/

Este repositorio es la fuente única del modelo 3D. El sitio en vivo se publica con GitHub Pages clásico desde la rama `gh-pages` (raíz). Si reemplazas `index.html` y haces push, el modelo se actualiza automáticamente en `dachimilco.com`, `agro-watts.com` y `amayad.org`.

## Cómo actualizar

1. Reemplaza `index.html` en la raíz de `main` y de `gh-pages` (conserva el soporte de `?embed=1` y `?lang=es` o `?lang=en`). El sitio en vivo se sirve desde `gh-pages`.
2. Haz commit y push. GitHub Pages publica el archivo nuevo en aproximadamente un minuto. Los tres sitios lo cargan en un iframe, así que se actualizan sin un nuevo deploy en Netlify.

Embebido: https://laescobedo.github.io/dachimilco-3d/?embed=1&lang=es  
Vista completa: https://laescobedo.github.io/dachimilco-3d/?lang=es
