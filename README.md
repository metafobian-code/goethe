# MEHR_LICHT.exe

![MEHR_LICHT.exe](preview.png)

Pieza de net art. El retrato de Johann Wolfgang von Goethe pintado por Joseph Karl Stieler (1828), recortado sobre verde croma, cruza tres épocas: el óleo del siglo XIX, la web de los 90 y la vigilancia algorítmica de hoy.

> „Mehr Licht!“ — últimas palabras atribuidas a Goethe, Weimar, 22 de marzo de 1832.

## Qué pasa en la pieza

- **Glitch RGB:** la imagen se descompone en sus canales rojo, verde y azul, como un guiño a la *Farbenlehre* (1810), la teoría del color con la que Goethe se opuso a Newton.
- **Ojos ausentes:** a través de los huecos del recorte, unos ojos siguen tu cursor.
- **Enjambre de cursores:** punteros falsos vagan por la pantalla, te siguen y hacen clic en los ojos.
- **Ventanas de Windows 95** con citas y errores. *Aceptar* agrega más cursores y *Mehr Licht* sube la luz.
- **Reconocimiento facial:** una malla de puntos, etiquetas de identidad, edad, emoción y deepfake, y un ojo marcado como `NULL`.
- **Notificaciones** de celular de hoy: Goethe.ai, Werther, Mefistófeles…

## Interacción

| Acción | Efecto |
|---|---|
| Mover el ratón | Los ojos te siguen y aparecen glitches leves |
| Clic sobre Goethe | Glitch fuerte, un cursor nuevo y, a veces, una ventana |
| Arrastrar | Embarra la imagen (datamosh) |
| Botón *Mehr Licht* | Destello, más luz y „Mehr Mehr … Licht!“ |

## Ver en local

La página carga `face.png` como archivo aparte, así que conviene servirla con un servidor local:

```bash
python3 -m http.server
# abre http://localhost:8000
```

## Publicar con GitHub Pages

En el repositorio, entra a **Settings → Pages → Build and deployment**, elige **Deploy from a branch**, la rama `main` y la carpeta `/ (root)`. La pieza quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Archivos

- `index.html`: toda la pieza (HTML, CSS y JS, sin dependencias)
- `face.png`: retrato recortado con transparencia
- `preview.png`: captura para el README y las vistas previas al compartir

## Créditos

Retrato: Joseph Karl Stieler, *Johann Wolfgang von Goethe*, 1828, Neue Pinakothek, Múnich. Dominio público.
