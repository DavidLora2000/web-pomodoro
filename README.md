# Pomodoro · Aviso cada 30 min

Página web de un solo archivo (HTML + CSS + JavaScript, sin dependencias externas) que muestra un reloj en tiempo real y reproduce un aviso sonoro cada **30 minutos** dentro de una jornada fija de **08:00 a 17:30**.

---

## ✨ Características

- ⏰ **Reloj en vivo** en formato `HH:MM:SS`.
- 🔔 **Aviso automático** cada 30 minutos entre las 08:00 (incluida) y las 17:30 (incluida).
- 📊 **Barra de progreso** del bloque actual de 30 minutos.
- 📌 **Indicadores** de *Próximo aviso*, *Faltan* (cuenta atrás) y *Último aviso*.
- 🎵 **5 sonidos distintos** seleccionables:
  - **Campanilla** — tres notas ascendentes suaves.
  - **Digital** — cuatro pitidos cortos y agudos.
  - **Alarma** — tonos alternos tipo despertador.
  - **Marimba** — tres notas cálidas y redondas.
  - **Gong** — grave con cola larga.
- 🔊 **Barra de volumen** (0 % – 100 %, por defecto 70 %).
- 💡 **Feedback visual**: la tarjeta parpadea en verde al disparar el aviso.
- 📳 **Vibración** del dispositivo cuando el navegador lo soporta.
- 🧪 **Botón de prueba** para escuchar el sonido seleccionado al instante.

---

## 🚀 Cómo usarlo

1. Guarda el archivo como `index.html`.
2. Ábrelo con cualquier navegador moderno (Chrome, Edge, Firefox, Safari).
3. **Haz clic una vez en cualquier parte de la página** para desbloquear el audio (los navegadores bloquean la reproducción automática hasta la primera interacción del usuario).
4. Listo. La página funcionará sola: cada 30 minutos dentro del horario sonará el aviso.

> 💡 Para que los avisos suenen mientras no estás mirando la pestaña, **mantenla abierta**. Los navegadores pausan los temporizadores en pestañas inactivas; si necesitas fiabilidad total, deja la pestaña visible o en una ventana aparte.

---

## ⚙️ Personalización

Todo el comportamiento está controlado por constantes al inicio del `<script>`:

```js
var STEP_MIN  = 30;              // intervalo entre avisos (minutos)
var START_MIN = 8 * 60;          // 08:00
var END_MIN   = 17 * 60 + 30;    // 17:30
