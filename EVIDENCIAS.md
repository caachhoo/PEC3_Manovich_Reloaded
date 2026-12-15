# Evidencias del experimento

Estas son las capturas de las pruebas realizadas el 14/12/2026 por Álvaro Pérez Cacho. Para probar Premiere se utilizó un vídeo generado con Gemini (Veo 3.1; Google, 2025), con autorización del profesor, según confirma el estudiante. ChatGPT ayudó a preparar el diálogo y el prompt. [Uso de IA](USO_IA.md). Las interfaces pertenecen a sus respectivos titulares.

[Volver al ensayo](README.md)

**13 capturas de las pruebas:** 6 de Premiere Pro y 7 de Math Notes. Todas están incorporadas a la carpeta `assets`.

[Premiere Pro](#premiere-pro) · [Apple Math Notes](#apple-math-notes) · [Detalles de las pruebas](#detalles-que-conviene-tener-en-cuenta)

## Premiere Pro

**¿Qué quería comprobar?** Si seleccionar o eliminar palabras de una transcripción permite trabajar sobre el vídeo y si, al editar el vídeo, cambia también la transcripción.

| Acción | Resultado observado |
| :--- | :--- |
| Seleccionar una frase en la transcripción inicial | Premiere marca la parte del vídeo donde aparece la frase. En esta fase no se realiza un corte (P03). |
| Activar la edición basada en texto y eliminar una frase | La secuencia queda en 176 de los 240 fotogramas originales (P04–P05). |
| Eliminar posteriormente un clip directamente desde la línea de tiempo | La transcripción cambia y quedan 66 fotogramas (P06). |

**Duración de los vídeos:** a 24 fotogramas por segundo, 240 ÷ 24 = 10 s; 176 ÷ 24 ≈ 7,33 s; 66 ÷ 24 = 2,75 s. Estos datos muestran cómo se reduce la duración del vídeo al editarlo, no cuánto tiempo se ahorra trabajando.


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

**¿Qué quería comprobar?** Si al cambiar un dato del presupuesto se actualizan los demás cálculos y cómo se comportan las gráficas.

| Variable | Prueba inicial | Modificación de horas | Modificación de tarifa |
| :--- | ---: | ---: | ---: |
| Horas | 4 | 6 | 6 |
| Tarifa (€/h) | 30 | 30 | 45 |
| Material (€) | 50 | 50 | 50 |
| Transporte (€) | 30 | 30 | 30 |
| Mano de obra (€) | 120 | 180 | 270 |
| Total (€) | 200 | 260 | 350 |

Modelo de cálculo: **total = horas × tarifa + material + transporte**.

Al cambiar directamente la ecuación de 30x + 80 a 45x + 80, la recta cambió de inclinación. Después, al modificar la variable tarifa, la gráfica debería haber mostrado 350 € para seis horas. Sin embargo, en la captura M06 parece seguir marcando aproximadamente 260 €. El total escrito del presupuesto sí cambió. La [documentación oficial de Apple](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios) indica que las operaciones y gráficas vinculadas a una variable se actualizan cuando cambia su valor. No se ha podido determinar la causa de esta diferencia.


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

## Detalles que conviene tener en cuenta

- P03: el intervalo seleccionado en la primera transcripción y la duración que se eliminó después son dos medidas distintas.
- P06: la captura muestra la secuencia activa 02_EDICION_POR_TEXTO, no permite saber si el mismo resultado se guardó también en la secuencia 03.
- M06: la gráfica parece conservar los valores anteriores. Esto ocurrió en esta prueba, pero no permite afirmar que suceda siempre.
- M07: el resultado de la primera suma fue 450 según el estudiante, aunque no aparece completo en la captura.
- No se anotaron las versiones exactas de Premiere, macOS e iOS.
