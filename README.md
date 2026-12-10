# Web académica (Quarto + GitHub Pages)

## Cómo editar
- Busca `TODO` y los textos entre `[CORCHETES]` y reemplázalos con tus datos.
- Páginas: `index.qmd` (inicio), `research.qmd`, `cv.qmd`, `teaching.qmd`.
- Pon tu foto en `images/profile.jpg` y tu CV en `files/cv.pdf`.

## Cómo publicar
1. Crea en GitHub un repositorio llamado `pablovillacampa.github.io` (público).
2. Sube estos archivos a la rama `main`.
3. En el repositorio: Settings → Pages → Source: **GitHub Actions**.
4. Cada vez que hagas cambios en `main`, la web se actualiza sola en `https://pablovillacampa.github.io`.

## Vista previa local (opcional)
Instala Quarto (https://quarto.org) y ejecuta `quarto preview`.

## Agregar papers comentados y notas de clase
- Papers: copia `reading/_plantilla.qmd` dentro de `reading/` con otro nombre (sin `_` al inicio) y edítalo. El PDF va en `files/papers/`.
- Notas de clase: copia `notes/_plantilla.qmd` dentro de `notes/` con otro nombre y edítalo. El PDF va en `files/notes/`.
