# Evidencias del experimento

Capturas aportadas por Álvaro Pérez Cacho (14/12/2026). El vídeo de Premiere es material sintético auxiliar generado con Veo 3.1 mediante Gemini (Google, 2025); no es una grabación real. El vídeo se utilizó con la autorización del profesor, confirmada por el estudiante. El diálogo y el prompt se prepararon con ayuda de ChatGPT. [Declaración de IA](USO_IA.md). Las interfaces pertenecen a sus titulares.

[Volver al ensayo](README.md)

**13 capturas de las pruebas:** 6 de Premiere Pro y 7 de Math Notes. Todas están incorporadas a la carpeta `assets`.

[Premiere Pro](#premiere-pro) · [Apple Math Notes](#apple-math-notes) · [Precisiones metodológicas](#precisiones-metodológicas)

## Premiere Pro

**Objetivo de la prueba:** distinguir la localización de texto por sus referencias temporales de la edición dinámica de la secuencia.

| Acción | Resultado observado |
| :--- | :--- |
| Seleccionar una frase en la transcripción inicial | Se marca un rango temporal; no se documenta un corte en ese estado (P03). |
| Activar la edición basada en texto y eliminar una frase | La secuencia queda en 176 de los 240 fotogramas originales (P04–P05). |
| Eliminar posteriormente un clip directamente desde la línea de tiempo | La transcripción cambia y quedan 66 fotogramas (P06). |

**Medición:** 240 ÷ 24 = 10 s; 176 ÷ 24 ≈ 7,33 s; 66 ÷ 24 = 2,75 s. Las duraciones no miden el tiempo de trabajo ni prueban una ganancia de productividad; son la duración de la secuencia editada.


### P01 — Subtítulos por palabra y vídeo original.
![Subtítulos por palabra y vídeo original.](assets/premiere/01_subtitulos.webp)

### P02 — Transcripción inicial y secuencia de 10 s.
![Transcripción inicial y secuencia de 10 s.](assets/premiere/02_transcripcion_estatica.webp)

### P03 — Selección de texto, rango IN/OUT; duración marcada 00:00:02:05.
![Selección de texto, rango IN/OUT; duración marcada 00:00:02:05.](assets/premiere/03_seleccion_temporal.webp)

### P04 — Menú con opción para generar transcripción de edición basada en texto.
![Menú con opción para generar transcripción de edición basada en texto.](assets/premiere/04_modo_edicion.webp)

### P05 — Tras el corte, dos segmentos de vídeo y audio y duración 00:00:07:08.
![Tras el corte, dos segmentos de vídeo y audio y duración 00:00:07:08.](assets/premiere/05_corte_textual.webp)

### P06 — Tras eliminar un segmento en timeline, queda la primera frase y duración 00:00:02:18.
![Tras eliminar un segmento en timeline, queda la primera frase y duración 00:00:02:18.](assets/premiere/06_corte_timeline.webp)

*P01–P06: capturas propias de Premiere; el personaje visible procede de un vídeo auxiliar generado con Gemini / Veo 3.1 (Google, 2025).*

## Apple Math Notes

**Objetivo de la prueba:** observar cómo las expresiones escritas y las variables modifican resultados relacionados y comprobar la representación gráfica.

| Variable | Prueba inicial | Modificación de horas | Modificación de tarifa |
| :--- | ---: | ---: | ---: |
| Horas | 4 | 6 | 6 |
| Tarifa (€/h) | 30 | 30 | 45 |
| Material (€) | 50 | 50 | 50 |
| Transporte (€) | 30 | 30 | 30 |
| Mano de obra (€) | 120 | 180 | 270 |
| Total (€) | 200 | 260 | 350 |

Modelo de cálculo: **total = horas × tarifa + material + transporte**.

Al modificar directamente la ecuación de 30x + 80 a 45x + 80 se observó un cambio de pendiente. Después, al cambiar la variable tarifa, se esperaba que la recta vinculada pasara por (6, 350), pero en M06 parece conservarse el valor aproximado (6, 260). El presupuesto sí cambió. La [documentación oficial de Apple](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios) indica que las expresiones y gráficas que usan una variable deben actualizarse cuando cambia su valor. La prueba no permite aislar la causa del comportamiento observado.


### M01 — 4 horas; mano de obra 120; total 200.
![4 horas; mano de obra 120; total 200.](assets/math-notes/01_presupuesto_inicial.webp)

### M02 — 6 horas; mano de obra 180; total 260.
![6 horas; mano de obra 180; total 260.](assets/math-notes/02_presupuesto_modificado.webp)

### M03 — Ecuación y=30x+80 y gráfica visualizada en Mac.
![Ecuación y=30x+80 y gráfica visualizada en Mac.](assets/math-notes/03_grafica_mac.webp)

### M04 — Ecuación y=45x+80 y gráfica correspondiente en iPhone.
![Ecuación y=45x+80 y gráfica correspondiente en iPhone.](assets/math-notes/04_grafica_iphone.webp)

### M05 — Ecuación con variables y gráfica correspondiente a la tarifa inicial.
![Ecuación con variables y gráfica correspondiente a la tarifa inicial.](assets/math-notes/05_grafica_variables.webp)

### M06 — Total numérico 350; recta aparentemente correspondiente a 30 por hora.
![Total numérico 350; recta aparentemente correspondiente a 30 por hora.](assets/math-notes/06_desajuste.webp)

### M07 — Dos operaciones manuscritas; 900 visible, primer resultado fuera de cuadro.
![Dos operaciones manuscritas; 900 visible, primer resultado fuera de cuadro.](assets/math-notes/07_manuscrito.webp)

*M01–M07: capturas propias recortadas para preservar la privacidad. No se ha reconstruido ninguna cifra ni gráfica.*

## Precisiones metodológicas

- P03: el rango seleccionado en modo inicial no coincide necesariamente con la duración eliminada después de generar la transcripción dinámica. No confundir ambas medidas.
- P06: la pestaña activa visible se llama 02_EDICION_POR_TEXTO; no prueba que la secuencia 03 esté guardada con ese estado.
- M06: la recta parece mantener la pendiente previa. La causa no está aislada; no es una prueba de fallo universal.
- M07: el alumno confirma 450 para la suma; la captura no muestra ese resultado completo.
- Versiones exactas de Premiere, macOS e iOS no registradas.
