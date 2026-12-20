# 🥁 Percusión de bolsillo

App web para el celular con 9 instrumentos de percusión. Elige uno arriba y **sacude el celular** o **toca la pantalla**.

| Instrumento | Cómo se toca |
|---|---|
| Pandereta | Sacude, o toca: centro = parche, borde = sonajas |
| Maracas | Sacude al ritmo o toca |
| Guacharaca | Desliza el dedo de arriba abajo, o sacude |
| Timbales | Izquierdo agudo, derecho grave, aro = cáscara (sirve con dos dedos) |
| Platillo | Toca el plato para el choque; el centro (campana) da un «ping» |
| Triángulo | Dentro = abierto, fuera = apagado; sacudir hace trémolo |
| Cencerro | Abajo = abierto, arriba = seco |
| Claves | Toca o sacude |
| Bombo | Centro = profundo, borde = seco |

- Todos los sonidos se sintetizan en el navegador, así que no usa archivos de audio.
- Con el **modo sacudir**, cuanto más fuerte sacudes, más fuerte suena.
- La app recuerda el último instrumento. Cada uno tiene enlace directo, por ejemplo `.../pandereta/#maracas`.
- Se instala en la pantalla de inicio y funciona sin internet.

## Publicar en GitHub Pages

1. Crea un repositorio público llamado `pandereta`.
2. Sube `index.html`, `manifest.json`, `sw.js`, `README.md` y la carpeta `icons`.
3. Entra a **Settings → Pages → Branch: `main` / `(root)` → Save**.
4. Abre `https://TU-USUARIO.github.io/pandereta/` en el celular.

> El sensor de movimiento solo funciona con **https**: ábrela desde GitHub Pages y no como archivo local.
