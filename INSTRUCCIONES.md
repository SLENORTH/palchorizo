# PALCHORIZO · Ventas e inventario diario

App para el celular (Android) que lleva las ventas y el inventario de cada día.

| Producto | Precio | Gasta |
|---|---|---|
| Choriperro | $10.000 | 1 chorizo + 1 pan |
| Chorizo con papa | $8.000 | 1 chorizo + 1 papa |
| Chorizo con arepa | $8.000 | 1 chorizo + 1 arepa (cuando se acaban las papas) |
| Pincho de pollo | $10.000 | 1 pincho + 1 papa |
| Pincho con arepa | $10.000 | 1 pincho + 1 arepa (cuando se acaban las papas) |

Los precios se cambian en ⚙️ **Ajustes**.

## Cómo se usa (cada día)

1. **☀️ Empezar el día**: toca el botón verde.
2. **📦 Inventario**: anota cuánto entregas de panes, papas, arepas, chorizos y pinchos (con **+ / −**, con los atajos +5 +10 +20, o tocando el número para escribirlo). Si sobró algo de ayer, el botón **♻️ Traer lo que sobró** lo suma.
3. **🔥 Vender**: cada venta es un toque en **+**. Si te equivocas, toca **−**. La app descuenta el inventario sola y te avisa cuando algo se está acabando.
4. **✂️ Corte**: al final cuenta lo que te quedó. La app compara:
   - lo que se registró con los botones, contra
   - lo que dice el inventario (**entregado − lo que quedó**).

   Si no cuadra, te dice cuánta plata falta y de qué producto. También puedes anotar la plata que hay en la caja.
   - Si faltan las dos cosas de un producto (por ejemplo, un pincho y una arepa), lo cuenta como **vendido sin anotar**.
   - Si falta una sola cosa (solo una papa o solo un chorizo), lo avisa como **pérdida** (¿se dañó o se regaló?).
   - Ojo: un *chorizo con papa + pincho con arepa* gasta lo mismo que un *chorizo con arepa + pincho de pollo*. En ese caso la app no puede saber cuál de los dos pares fue, pero la plata da igual con los precios actuales.
5. **Cerrar el día**: queda guardado en **📅 Historial** y lo puedes mandar por WhatsApp.

> El día sigue abierto hasta que hagas el corte, así que si vendes después de medianoche no se parte en dos.

## Datos

Todo se guarda **solo en el celular** (no necesita internet). En ⚙️ Ajustes → **Guardar copia** se descarga un archivo de respaldo; guárdalo en WhatsApp o Drive de vez en cuando.

## Archivos

- `index.html`: toda la app (pantallas, dibujos y lógica)
- `manifest.webmanifest`: nombre e ícono para instalarla en Android
- `sw.js`: permite que funcione sin internet. **Si cambias la app, sube la versión** (`palchorizo-v1` → `palchorizo-v2`) para que los celulares se actualicen.
- `icons/`: ícono de la app

## Instalarla en Android

La app está publicada en: **https://slenorth.github.io/palchorizo/**

1. Abre esa dirección en **Chrome** en el celular.
2. Toca el botón verde **📲 Instalar la app** (o el menú ⋮ → *Instalar aplicación*).
3. Queda el ícono de PALCHORIZO en el celular y funciona sin internet.

## Probarla en el computador

```bash
cd ~/Desktop/chorizos && python3 -m http.server 8765
```
Luego abre http://localhost:8765
