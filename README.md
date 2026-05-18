# template-fumigacion

Template parametrizable de Angel Design Studio para fumigadoras y control de plagas en México.

- Single-page responsivo, Tailwind CDN, sin build step
- Variables `{{VAR}}` reemplazadas por el pipeline `deploy_client.py`
- Ver `template.config.json` para el manifest completo de variables

## Variables principales

`CLIENT_NAME`, `PHONE_E164`, `CITY`, `STATE`, `HERO_HEADLINE`, `SERVICES_JSON`, `COVERAGE_AREAS_JSON`. Ver config para la lista completa con tipos y defaults.

## Render local

```bash
python ../../scripts/test_render.py ../../briefs/sample-aguilar.json
# abrir ../../deploys/<slug>/index.html
```

## Estructura

- `index.html` — markup completo + scripts que pintan servicios/testimonios/cobertura desde JSON embebido
- `styles.css` — capa custom sobre Tailwind (CSS vars, focus styles, reduce motion)
- `netlify.toml` — headers de seguridad y cache
- `assets/favicon.svg` — placeholder con color de marca
