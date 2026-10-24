# Deportia — páginas legales

## Qué es

Página pública con la **política de privacidad de la app móvil Deportia**. Las tiendas de apps exigen una URL pública de privacidad: esta es esa URL. El código de la app más cercano en este disco es `H:\Proyectos\fisicoApmobile`, cuyo remoto en `mabenicio` se llama `deportia-app`.

## Publicación

- **GitHub Pages** (build legacy con Jekyll) desde la raíz de `main`: https://mabenicio.github.io/deportia-legal/
- Cada push a `main` republica. **Esa URL está declarada en las tiendas**: no renombrar el repo ni mover `index.html`.
- `_config.yml` excluye de la publicación los archivos de documentación (`AGENTS.md`, `CLAUDE.md`, `README.md`, `docs/`).

## Estructura

```
index.html    política de privacidad (HTML autocontenido)
_config.yml   exclusiones de Jekyll
```

## Reglas

- Cambios de contenido legal: coordinarlos con quien administra la app en las tiendas.
- Repo GitHub: `mabenicio/deportia-legal`.
