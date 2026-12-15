# MANOVICH RELOADED

*Cuando escribir deja de ser solamente escribir.*

**Álvaro Pérez Cacho** · Cultura Digital · PEC 3  
Grado en Multimedia · Universitat Oberta de Catalunya (UOC) · Diciembre de 2026

[Planteamiento](#planteamiento) · [01. Premiere Pro](#caso-1-premiere-pro) · [02. Math Notes](#caso-2-math-notes) · [Reflexión comparativa](#reflexión-comparativa) · [Evidencias](EVIDENCIAS.md) · [Bibliografía](REFERENCIAS.md) · [Uso de IA](USO_IA.md) · [Licencia](LICENCIA.md)

> **Revisión editorial privada.** Texto personal revisado a partir de las aportaciones dictadas por el estudiante. Los recuadros de documentación son apoyo a la redacción: quedan dos pasajes de aplicación teórica por cerrar antes de publicar.

---

## Planteamiento

| 01 · Edición audiovisual | 02 · Escritura y cálculo |
| :--- | :--- |
| [![Montaje de Premiere con transcripción sincronizada](assets/premiere/05_corte_textual.webp)](#caso-1-premiere-pro) | [![Nota con variables y presupuesto recalculado](assets/math-notes/02_presupuesto_modificado.webp)](#caso-2-math-notes) |
| **El texto permite modificar el vídeo.** | **La escritura permite calcular.** |
| Premiere Pro · Text-Based Editing · 2023 | Apple · Math Notes · 2024 |

*Capturas propias de las pruebas, 14/12/2026. El personaje del vídeo procede del material auxiliar generado con Gemini / Veo 3.1 (Google, 2025).*

**Pregunta de análisis:** ¿qué nuevas posibilidades aparecen cuando técnicas procedentes de medios distintos se interconectan dentro del software?

*Apoyo documental para el planteamiento:* Manovich (2013), en «Comparación entre hibridez y multimedia», diferencia la coexistencia de medios que conservan sus propios lenguajes y herramientas de los híbridos en los que esos lenguajes intercambian propiedades. En «Estrategias de hibridación» distingue también los híbridos que transforman las representaciones de aquellos que transforman las interfaces y las operaciones para trabajar con ellas.

**[Nota de revisión: el autor puede enlazar aquí su investigación del Atari ST en PEC1 y su práctica de montaje en PEC2, si considera que esta continuidad expresa su propia experiencia.]**

---

## Caso 1: Premiere Pro

### Montar imágenes editando palabras

**Text-Based Editing · Adobe · 2023**

En mi experiencia en producción audiovisual, cuando necesitábamos localizar una frase concreta dentro de una entrevista, solíamos anotarla en la hoja de script o buscarla manualmente durante el montaje, recordando aproximadamente en qué momento del vídeo se había pronunciado.

Considero que la diferencia entre generar subtítulos y poder editar el vídeo modificando su transcripción es significativa. El texto adquiere una nueva función dentro del medio audiovisual sin perder las que tenía anteriormente: además de representar lo que se dice en un vídeo, permite intervenir sobre su montaje. De este modo, se amplían las posibilidades de la edición audiovisual, con un potencial importante para optimizar los flujos de trabajo.

**Contexto documental:** Adobe presentó la transcripción automática y el subtitulado en 2021 ([Philpott, 2021](https://blog.adobe.com/en/publish/2021/07/20/speech-to-text-available-now-in-premiere-pro)). En abril de 2023 anunció Text-Based Editing, todavía en beta y con lanzamiento previsto para mayo ([Philpott, 2023](https://blog.adobe.com/en/publish/2023/04/13/nab-2023-introducing-text-based-editing-premiere-pro-properties-panel-after-effects-more)). El objeto de estudio es esta nueva funcionalidad, no el Premiere histórico citado en el libro de Manovich.

#### Del texto como representación al texto como interfaz

*Lectura de apoyo:* Manovich (2013), «Comparación entre hibridez y multimedia» y «Estrategias de hibridación». En este último apartado distingue la combinación de distintos medios del empleo de un tipo de medio como interfaz de otro. El manual ([Adobe, 2026](https://helpx.adobe.com/premiere/desktop/edit-projects/edit-video-using-text-based-editing/overview-of-text-based-editing.html)) describe la sincronización de la transcripción y los clips mediante referencias temporales.

**[Pasaje de autor pendiente: explicar con el propio criterio por qué las operaciones de cortar y seleccionar texto permiten intervenir sobre otro medio y cómo la prueba de ambas direcciones apoya la interpretación desde Manovich. Relacionar también con «Una remezclabilidad profunda».]**

#### La prueba: texto y montaje conectados

| Operación | Duración | Evidencia |
| :--- | ---: | :--- |
| Secuencia original | 10,00 s | [P02](assets/premiere/02_transcripcion_estatica.webp) |
| Corte mediante la transcripción | 7,33 s | [P05](assets/premiere/05_corte_textual.webp) |
| Corte posterior en la línea de tiempo | 2,75 s | [P06](assets/premiere/06_corte_timeline.webp) |

**Secuencia de observación:** transcripción inicial → selección temporal → activación del modo de edición → corte desde el texto → corte desde la línea de tiempo. El primer corte redujo la duración en 64 fotogramas (2,67 s a 24 fps). El rango marcado en la selección inicial no equivale necesariamente al intervalo eliminado después.

![Dos segmentos de vídeo y audio y transcripción reducida a dos frases](assets/premiere/05_corte_textual.webp)

*Figura 1. Texto → montaje. Tras activar el modo dinámico y eliminar una frase, la secuencia dura 00:00:07:08. Captura propia P05, 14/12/2026.*

![Tras eliminar un clip, la línea de tiempo contiene un segmento y la transcripción conserva la primera frase](assets/premiere/06_corte_timeline.webp)

*Figura 2. Montaje → texto. Al eliminar posteriormente un clip, se actualiza la transcripción y la duración queda en 00:00:02:18. Captura propia P06, 14/12/2026. El material audiovisual de ambas figuras fue generado con Gemini / Veo 3.1 (Google, 2025); uso experimental autorizado por el profesor, según confirma el estudiante.*

[Registro completo de la prueba, transcripción inicial, cálculos y limitaciones](EVIDENCIAS.md#premiere-pro).

#### Un cambio en la metodología del montador

No se trata solamente de agilizar el montaje, sino también de cambiar la manera de plantearlo. En un documental, por ejemplo, podríamos utilizar las declaraciones transcritas de los entrevistados para localizar las frases que nos interesan y, a partir de ellas, construir el montaje e incorporar imágenes relacionadas con lo que se está diciendo.

Durante la prueba me ha resultado más intuitivo leer la transcripción que buscar manualmente un fragmento en la línea de tiempo. Aunque trabajé con un vídeo de diez segundos, creo que su utilidad podría ser especialmente significativa en una entrevista de cuarenta minutos.

Sin embargo, considero imprescindible revisar siempre la imagen y el sonido antes de exportar o entregar el resultado, ya que las transcripciones automáticas pueden contener errores. La herramienta facilita la localización y selección del material, pero no sustituye la revisión audiovisual ni el criterio del montador.

---

## Caso 2: Math Notes

### Un cuaderno que calcula

**Math Notes (Notas matemáticas) · Apple · 2024**

Para cálculos simples y básicos, no creo que Math Notes cambie demasiado nuestra forma de calcular. La calculadora convencional es una herramienta suficientemente desarrollada para resolverlos. Sin embargo, un documento escrito que recalcula automáticamente sus resultados puede resultar muy útil para operaciones más complejas, como los presupuestos en los que intervienen diferentes variables.

**Contexto documental:** Apple presentó Math Notes el 10 de junio de 2024 como parte de iPadOS 18, con resolución de expresiones escritas, variables y gráficas ([Apple, 2024](https://www.apple.com/es/newsroom/2024/06/ipados-18-introduces-powerful-intelligence-features-and-apps-for-apple-pencil/)). Sus manuales detallan el recálculo de operaciones vinculadas y la modificación de gráficas ([Apple, s. f.-a](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios); [Apple, s. f.-b](https://support.apple.com/es-es/guide/iphone/iph09ad8b507/ios)).

#### La escritura como interfaz de cálculo

Escribir las operaciones con el dedo me ha parecido una forma más natural de utilizar la tecnología. Al fin y al cabo, recuperamos el gesto de escribir sobre el papel con un bolígrafo o un lápiz, pero lo trasladamos a la pantalla de un dispositivo.

Considero que estamos ante una nueva herramienta que reúne funciones de otras ya existentes, pero que ofrece más posibilidades de las que proporcionaría cada una de ellas por separado.

*Lectura de apoyo:* Manovich (2013), «Comparación entre apariencia y función» y «La ampliabilidad permanente». Se conserva una forma de interacción conocida y se incorporan operaciones que no están disponibles en el papel. El enfoque de la calculadora como superherramienta procede de la orientación del profesor.

**[Pasaje de autor pendiente: relacionar las operaciones y variables del presupuesto con el marco de Manovich. Diferenciar la mera coexistencia de funciones de la dependencia entre escritura, cálculo y gráfica; interpretar los resultados y compararlos con GeoGebra sin atribuir a Apple la invención del cálculo dinámico.]**

#### La prueba: un presupuesto audiovisual dinámico

| Variable o resultado | Inicial | Cambio de horas | Cambio de tarifa |
| :--- | ---: | ---: | ---: |
| Horas | 4 | 6 | 6 |
| Tarifa por hora | 30 € | 30 € | 45 € |
| Material y transporte | 80 € | 80 € | 80 € |
| Mano de obra | 120 € | 180 € | 270 € |
| **Total** | **200 €** | **260 €** | **350 €** |

| [Antes: 4 horas](assets/math-notes/01_presupuesto_inicial.webp) | [Después: 6 horas](assets/math-notes/02_presupuesto_modificado.webp) |
| :--- | :--- |
| ![Nota con cuatro horas y total de 200 euros](assets/math-notes/01_presupuesto_inicial.webp) | ![Nota con seis horas y total recalculado de 260 euros](assets/math-notes/02_presupuesto_modificado.webp) |

*Figura 3. Resultados de la prueba del presupuesto ficticio al cambiar la variable horas. Capturas propias M01 y M02, 14/12/2026; recortes para preservar la privacidad.*

![Operación manuscrita 450 por 2 con resultado de 900](assets/math-notes/07_manuscrito.webp)

*Figura 4. Operación manuscrita resuelta en el iPhone: 450 × 2 = 900. Captura propia M07, 14/12/2026; el resultado anterior quedó fuera de cuadro.*

#### Un contraste y un límite

| Estado de la prueba gráfica | Resultado |
| :--- | :--- |
| [M03 · y = 30x + 80](assets/math-notes/03_grafica_mac.webp) | Recta correspondiente al presupuesto inicial. |
| [M04 · y = 45x + 80](assets/math-notes/04_grafica_iphone.webp) | Cambio de pendiente al editar directamente la ecuación. |
| [M05–M06 · Ecuación con variables](EVIDENCIAS.md#apple-math-notes) | Recálculo numérico correcto; actualización gráfica no demostrada en la última prueba. |


*Referencia comparativa:* GeoGebra dispone de vistas algebraicas y gráficas que pueden actualizarse entre sí ([GeoGebra, s. f.](https://geogebra.github.io/docs/manual/es/Vistas/)). La comparación es documental; no se ha experimentado con GeoGebra.

![Nota con total numérico de 350 euros y gráfica aparentemente correspondiente a la tarifa anterior](assets/math-notes/06_desajuste.webp)

*Figura 5. Discrepancia observada: el presupuesto se recalculó a 350 €, pero la recta parecía conservar la pendiente previa. A seis horas se aprecia un valor gráfico aproximado de 260 €, no 350 €. La guía de Apple (s. f.-a) describe la actualización automática de resultados y gráficas al modificar variables vinculadas; no se ha aislado la causa de la discrepancia. Captura propia M06, 14/12/2026; recortes para preservar la privacidad.*

[Registro completo de la prueba, ecuaciones, siete capturas y límites](EVIDENCIAS.md#apple-math-notes).

Confiaría en esta herramienta para elaborar un presupuesto profesional, pero no sin revisar los resultados. Es el mismo criterio que aplico a Premiere Pro: las posibilidades que ofrece el software no eliminan la necesidad de comprobar el resultado final.

---

## Reflexión comparativa

Creo que la evolución del software tiende a integrar cada vez más funciones en una misma herramienta, aunque no considero que esta sea necesariamente la mejor opción en todos los casos. Personalmente, me parece más interesante un programa con menos funciones, pero realmente conectadas entre sí, que otro con muchas funciones que operan de forma independiente. También hay herramientas que, reduciendo el número de funciones y mejorando cada una de ellas, permiten optimizar los resultados y ofrecer un producto más eficaz.

| | Premiere Pro | Math Notes |
| :--- | :--- | :--- |
| Forma de interacción | Edición de texto | Escritura de expresiones |
| Conexión observada | Transcripción y montaje | Variables y resultados |
| Nueva posibilidad | Modificar la secuencia desde las palabras | Recalcular operaciones en la nota |
| Límite | Errores de transcripción; revisión audiovisual | Discrepancia gráfica; revisión de resultados |

*Síntesis documental de las pruebas, no una comparación de rendimiento.*

---

[Volver al planteamiento](#planteamiento)

## Referencias y créditos

[Bibliografía y fuentes originales](REFERENCIAS.md) · [Documentación experimental](EVIDENCIAS.md) · [Uso de inteligencia artificial](USO_IA.md)

**© 2026 Álvaro Pérez Cacho.** Contenidos originales bajo [CC BY-SA 4.0](LICENCIA.md). Los materiales de terceros están excluidos de la licencia.
