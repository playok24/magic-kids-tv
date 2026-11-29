# Canales del escritorio (sin instalar versiones nuevas)

Los canales de la app de escritorio se leen de
`https://playok24.github.io/magic-kids-tv/canales.json`, igual que la grilla
`programacion.json`. La app lo consulta al abrir, al volver el foco y cada
5 minutos. Si no hay red, usa los canales incluidos en la app.

Para agregar, quitar o cambiar un canal: editar `canales.json` en este repo y
hacer push a `main`. No hace falta recompilar ni reinstalar: basta con cerrar y
abrir la app (o esperar a que vuelva a consultar el archivo).

Formato:

```json
{
  "canales": [
    {
      "nombre": "Nombre que se ve en la sidebar",
      "logo": "URL publica de la imagen (PNG, JPG o WebP)",
      "url": "URL del m3u8",
      "epg": false
    }
  ]
}
```

- `nombre`: texto del botón en la barra lateral.
- `logo`: URL pública de la imagen. Se puede subir el archivo al repo y usar
  `https://playok24.github.io/magic-kids-tv/www/nombre-archivo.png`.
- `url`: manifest HLS (`http://` o `https://`). Es la que usa ffmpeg para el
  HLS local y el respaldo directo.
- `epg`: `true` solo si el canal tiene grilla en `programacion.json`. Hoy solo
  Magic Kids la tiene; los demás deben ir en `false` y muestran
  "Sin programación para este canal".

El orden del array es el orden de los botones. El primer canal es el que se
abre por defecto.
