# Invitación XV años — Camila Sofía (Noche de gala)

## Contenido
- `index.html` → toda la invitación (diseño, animaciones y datos).
- `assets/img/portada.jpg` → fotografía principal.

## Ver en tu computadora
Descomprime el ZIP y abre `index.html` con doble clic (Chrome o Edge).

## Publicar gratis en GitHub Pages
1. Crea una cuenta en https://github.com (si no tienes).
2. Arriba a la derecha: **+ → New repository**.
3. Nombre: por ejemplo `xv-camila-sofia`. Márcalo como **Public**. Clic en **Create repository**.
4. En la página del repositorio, clic en **uploading an existing file**.
5. Arrastra **el contenido** de la carpeta descomprimida (`index.html` y la carpeta `assets`), no la carpeta completa. Clic en **Commit changes**.
6. Ve a **Settings → Pages**.
7. En *Branch* elige **main** y carpeta **/ (root)**. Clic en **Save**.
8. Espera 1 o 2 minutos y recarga. Aparecerá tu enlace:
   `https://TU-USUARIO.github.io/xv-camila-sofia/`
9. Abre el enlace en tu celular para probarlo y compártelo por WhatsApp.

## Enlaces personalizados por familia
Agrega al final del enlace:
`?invitado=Familia%20Pérez&pases=4`
(`%20` es un espacio). La carátula saludará a esa familia y el mensaje de WhatsApp incluirá sus pases.

## Cómo modificar datos
Abre `index.html` con el Bloc de notas o VS Code y busca (Ctrl+F):

| Qué cambiar | Qué buscar |
|---|---|
| Fecha de la cuenta regresiva | `fecha:'2026-12-26T19:00:00-06:00'` (al inicio del `<script>`) |
| WhatsApp | `whatsapp:'525587086332'` (52 + 10 dígitos) |
| Mensaje de WhatsApp | `mensaje:` |
| Nombre | busca `Camila Sofía` (aparece varias veces) |
| Hora de recepción | `Hora pendiente` → reemplaza todo el `<span class="pend">…</span>` por la hora, ej. `9:00 p. m.` |
| Mesa de regalos | `Falta: tienda` → reemplaza el `<span>` por la tienda y número de evento |
| Ubicaciones | `https://www.google.com/maps/search/...` → pega el enlace que te da Google Maps al compartir la ubicación |
| Padres / padrinos | `MIS PADRES` / `MIS PADRINOS` |
| Agregar a calendario | `dates=20261227T010000Z/20261227T060000Z` (hora en UTC = hora de México + 6) |

**Foto:** reemplaza `assets/img/portada.jpg` por otra con el mismo nombre (vertical, ~800–1200 px de ancho).

Después de editar, vuelve a subir el archivo a GitHub (Add file → Upload files) y en 1–2 minutos se actualiza.
