# Asta Demonio — tema Spicetify

Tema anime para Spotify: negro AMOLED (`#000000`), detalles en rojo carmesí
e imagen de fondo de Asta (Black Clover) en modo demonio.

![Preview](preview.jpg)

## Cómo se usa en Android (Spicetify/Morphe)

El Marketplace de Spicetify en Android lista temas buscando en GitHub el
topic **`spicetify-themes`**. Para que este tema aparezca:

1. Crea un repositorio **público** en GitHub (por ejemplo
   `spicetify-asta-demonio`) y sube estos archivos a la raíz del repo,
   manteniendo la carpeta `assets/`:
   - `manifest.json`
   - `color.ini`
   - `user.css`
   - `preview.jpg`
   - `assets/asta-background.jpg`
   - `README.md`
2. En la página del repo, añade el topic **`spicetify-themes`**
   (engranaje junto a "About" → Topics).
3. En Spotify parcheado: perfil → Settings and privacy → Spicetify →
   Spicetify Marketplace → pestaña Themes → busca **Asta Demonio**.
   Si no aparece, pulsa Refresh: la lista se cachea 6 horas y GitHub
   puede tardar un poco en indexar el repo nuevo.
4. Tócalo, elige el esquema **Asta Demonio** y reinicia Spotify cuando
   lo ofrezca. La app descarga la imagen de `user.css`, la oscurece al
   50 % para que el texto se lea y la recorta centrada a tu pantalla.
   En Appearance puedes activar **Blur background image** si quieres
   difuminarla.

## Escritorio

Copia la carpeta a tu carpeta `Themes` de Spicetify, y:

```
spicetify config current_theme spicetify-tema-asta color_scheme "Asta Demonio"
spicetify apply
```

## Notas

- La imagen de fondo es un recorte vertical de la original, pensado para
  móvil. La original apaisada se usa como preview.
- Tema personal sin afiliación con Black Clover ni Spotify.
