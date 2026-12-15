# MANOVICH RELOADED

*Cuando escribir deja de ser solamente escribir.*

**Álvaro Pérez Cacho** · Cultura Digital · PEC 3  
Grado en Multimedia · Universitat Oberta de Catalunya (UOC)  
Diciembre de 2026

[Planteamiento](#planteamiento) · [01. Premiere Pro](#caso-1-premiere-pro) · [02. Math Notes](#caso-2-math-notes) · [Reflexión comparativa](#reflexión-comparativa) · [Evidencias](EVIDENCIAS.md) · [Bibliografía](REFERENCIAS.md) · [Uso de IA](USO_IA.md) · [Licencia](LICENCIA.md)



---

## Planteamiento

| 01 · Edición audiovisual | 02 · Escritura y cálculo |
| :--- | :--- |
| [![Montaje de Premiere con transcripción sincronizada](assets/premiere/05_corte_textual.webp)](#caso-1-premiere-pro) | [![Nota con variables y presupuesto recalculado](assets/math-notes/02_presupuesto_modificado.webp)](#caso-2-math-notes) |
| **El texto permite modificar el vídeo.** | **La escritura permite calcular.** |
| Premiere Pro · Text-Based Editing · 2023 | Apple · Math Notes · 2024 |

*Capturas propias de las pruebas, 14/12/2026. El personaje del vídeo procede del material auxiliar generado con Gemini / Veo 3.1 (Google, 2025).*

**Pregunta de análisis:** ¿qué nuevas posibilidades aparecen cuando técnicas procedentes de medios distintos se interconectan dentro del software?

**Marco de lectura.** Manovich (2013), en «Comparación entre hibridez y multimedia», distingue la coexistencia de medios que conservan sus propios lenguajes y herramientas de los híbridos en los que esos lenguajes intercambian propiedades. En «Estrategias de hibridación» examina también los híbridos que transforman las interfaces y las operaciones con los medios.

---

## Caso 1: Premiere Pro

### Montar imágenes editando palabras

**Text-Based Editing · Adobe · 2023**

En mi experiencia en producción audiovisual, cuando necesitábamos localizar una frase concreta dentro de una entrevista, solíamos anotarla en la hoja de script o buscarla manualmente durante el montaje, recordando aproximadamente en qué momento del vídeo se había pronunciado.

**Contexto documental.** Adobe incorporó Speech to Text en 2021 para automatizar la transcripción y la creación de subtítulos ([Philpott, 2021](https://blog.adobe.com/en/publish/2021/07/20/speech-to-text-available-now-in-premiere-pro)). En abril de 2023 presentó Text-Based Editing, que permitía utilizar la transcripción para construir y modificar el montaje ([Philpott, 2023](https://blog.adobe.com/en/publish/2023/04/13/nab-2023-introducing-text-based-editing-premiere-pro-properties-panel-after-effects-more)). El objeto de análisis es esta funcionalidad posterior a la publicación del libro, no Premiere como programa histórico.

#### Del texto como representación al texto como interfaz

**Marco teórico.** En «Estrategias de hibridación», Manovich (2013) distingue varias formas de relación entre medios, entre ellas la que describe como «usando un tipo de medios como interfaz para otro tipo». En Premiere, la documentación técnica confirma que la transcripción contiene referencias temporales y se sincroniza con los clips ([Adobe, 2026](https://helpx.adobe.com/premiere/desktop/edit-projects/edit-video-using-text-based-editing/overview-of-text-based-editing.html)).

Considero que la diferencia entre generar subtítulos y poder editar el vídeo modificando su transcripción es significativa. El texto adquiere una nueva función dentro del medio audiovisual sin perder las que tenía anteriormente: además de representar lo que se dice en un vídeo, permite intervenir sobre su montaje. De este modo, se amplían las posibilidades de la edición audiovisual, con un potencial importante para optimizar los flujos de trabajo.

#### Una conexión comprobada en ambos sentidos

**Registro experimental.** Para la prueba se utilizó un vídeo de diez segundos generado mediante Gemini con Veo 3.1. En la transcripción inicial, la selección de una frase marcaba su posición temporal. Después de activar la edición basada en texto, se eliminó una frase: la secuencia pasó de 10 a 7,33 segundos. Al eliminar posteriormente un clip desde la línea de tiempo, la transcripción se actualizó y la duración quedó en 2,75 segundos. El registro documenta la conexión en ambos sentidos, no una medición del ahorro de tiempo de trabajo.

| Operación | Duración | Evidencia |
| :--- | ---: | :--- |
| Secuencia original | 10,00 s | [P02](assets/premiere/02_transcripcion_estatica.webp) |
| Corte mediante la transcripción | 7,33 s | [P05](assets/premiere/05_corte_textual.webp) |
| Corte posterior en la línea de tiempo | 2,75 s | [P06](assets/premiere/06_corte_timeline.webp) |

![Dos segmentos de vídeo y audio y transcripción reducida a dos frases](assets/premiere/05_corte_textual.webp)

*Figura 1. Texto → montaje. Tras activar el modo dinámico y eliminar una frase, la secuencia dura 00:00:07:08. Captura propia P05, 14/12/2026.*

![Tras eliminar un clip, la línea de tiempo contiene un segmento y la transcripción conserva la primera frase](assets/premiere/06_corte_timeline.webp)

*Figura 2. Montaje → texto. Al eliminar posteriormente un clip, se actualiza la transcripción y la duración queda en 00:00:02:18. Captura propia P06, 14/12/2026. El material audiovisual de ambas figuras fue generado con Gemini / Veo 3.1 (Google, 2025); uso experimental autorizado por el profesor, según confirma el estudiante.*

[Consultar el registro experimental completo y las seis capturas](EVIDENCIAS.md#premiere-pro).

#### Un cambio en la metodología del montador

No se trata solamente de agilizar el montaje, sino también de cambiar la manera de plantearlo. En un documental, por ejemplo, podríamos utilizar las declaraciones transcritas de los entrevistados para localizar las frases que nos interesan y, a partir de ellas, construir el montaje e incorporar imágenes relacionadas con lo que se está diciendo.

Durante la prueba me ha resultado más intuitivo leer la transcripción que buscar manualmente un fragmento en la línea de tiempo. Aunque trabajé con un vídeo de diez segundos, creo que su utilidad podría ser especialmente significativa en una entrevista de cuarenta minutos.

Sin embargo, considero imprescindible revisar siempre la imagen y el sonido antes de exportar o entregar el resultado, ya que las transcripciones automáticas pueden contener errores. La herramienta facilita la localización y selección del material, pero no sustituye la revisión audiovisual ni el criterio del montador.

[Volver al planteamiento](#planteamiento)

---

## Caso 2: Math Notes

### Un cuaderno que calcula

**Math Notes (Notas matemáticas) · Apple · 2024**

Para cálculos simples y básicos, no creo que Math Notes cambie demasiado nuestra forma de calcular. La calculadora convencional es una herramienta suficientemente desarrollada para resolverlos. Sin embargo, un documento escrito que recalcula automáticamente sus resultados puede resultar muy útil para operaciones más complejas, como los presupuestos en los que intervienen diferentes variables.

**Contexto documental.** Apple presentó Math Notes el 10 de junio de 2024 como parte de iPadOS 18. La propuesta permite resolver expresiones introducidas con el teclado o a mano, asignar valores a variables e incorporar gráficas dentro de la nota ([Apple, 2024](https://www.apple.com/es/newsroom/2024/06/ipados-18-introduces-powerful-intelligence-features-and-apps-for-apple-pencil/)). Su documentación también describe la actualización automática de expresiones y gráficas cuando cambian los valores de los que dependen ([Apple, s. f.-a](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios)).

#### La escritura como interfaz de cálculo

**Marco teórico.** En «La ampliabilidad permanente», Manovich (2013) explica que el software permite añadir propiedades a medios ya existentes sin modificar su soporte físico. Este apartado, junto a «Comparación entre apariencia y función», proporciona el marco de lectura para valorar la transformación del cuaderno y la calculadora. El enfoque de la superherramienta procede de la orientación del profesor.

Escribir las operaciones con el dedo me ha parecido una forma más natural de utilizar la tecnología. Al fin y al cabo, recuperamos el gesto de escribir sobre el papel con un bolígrafo o un lápiz, pero lo trasladamos a la pantalla de un dispositivo. Considero que estamos ante una nueva herramienta que reúne funciones de otras ya existentes, pero que ofrece más posibilidades de las que proporcionaría cada una de ellas por separado.

#### La prueba: un presupuesto audiovisual dinámico

**Registro experimental.** El presupuesto ficticio se definió mediante cuatro variables: horas de trabajo, tarifa por hora, material y transporte. Al modificar las horas de cuatro a seis, la mano de obra pasó de 120 a 180 euros y el total de 200 a 260. Al cambiar después la tarifa de 30 a 45 euros por hora, la mano de obra se recalculó a 270 y el total a 350 euros. La prueba manuscrita registró además la multiplicación 450 × 2 = 900.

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

*Figura 3. Presupuesto ficticio: dos estados de la nota al modificar la variable horas. Capturas propias M01 y M02, 14/12/2026; recortes para preservar la privacidad.*

<p align="center"><img src="assets/math-notes/07_manuscrito.webp" alt="Operación manuscrita 450 por 2 con resultado de 900" width="300"></p>

*Figura 4. Operación manuscrita resuelta en el iPhone: 450 × 2 = 900. Captura propia M07, 14/12/2026; el resultado anterior quedó fuera de cuadro.*

#### Un contraste y un límite

**Contraste documental.** La representación gráfica de ecuaciones tampoco es exclusiva de Math Notes. GeoGebra vincula dinámicamente sus representaciones algebraicas y gráficas ([GeoGebra, s. f.](https://geogebra.github.io/docs/manual/es/Vistas/)). Esta comparación documental permite distinguir la integración del cálculo en un entorno de notas de las herramientas orientadas a las matemáticas dinámicas. No se realizó una prueba comparativa con GeoGebra.

**Registro experimental.** Al cambiar directamente la ecuación de 30x + 80 a 45x + 80, se observó una variación de la pendiente. Sin embargo, en la prueba posterior con variables, el presupuesto se actualizó a 350 euros y la gráfica parecía mantener la pendiente anterior. No se determinó la causa de la discrepancia. Por tanto, la prueba confirma el recálculo numérico, pero no demuestra la actualización gráfica en ese último estado.

| Prueba gráfica | Evidencia |
| :--- | :--- |
| y = 30x + 80 | [M03 · Gráfica inicial](assets/math-notes/03_grafica_mac.webp) |
| y = 45x + 80 | [M04 · Cambio de ecuación](assets/math-notes/04_grafica_iphone.webp) |
| Ecuación expresada con variables | [M05–M06 · Resultado y límite](EVIDENCIAS.md#apple-math-notes) |

<p align="center"><img src="assets/math-notes/06_desajuste.webp" alt="Nota con total numérico de 350 euros y gráfica aparentemente correspondiente a la tarifa anterior" width="360"></p>

*Figura 5. Discrepancia observada: a seis horas se aprecia un valor gráfico aproximado de 260 €, aunque el presupuesto se recalculó a 350 €. Captura propia M06, 14/12/2026; recortes para preservar la privacidad. Véanse los [manuales de Apple](https://support.apple.com/es-es/guide/iphone/iph09ad8b507/ios).*

Confiaría en esta herramienta para elaborar un presupuesto profesional, pero no sin revisar los resultados. Es el mismo criterio que aplico a Premiere Pro: las posibilidades que ofrece el software no eliminan la necesidad de comprobar el resultado final.

[Consultar el registro experimental completo y las siete capturas](EVIDENCIAS.md#apple-math-notes).

[Volver al planteamiento](#planteamiento)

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

## Referencias y créditos

[Bibliografía y fuentes originales](REFERENCIAS.md) · [Documentación experimental](EVIDENCIAS.md) · [Uso de inteligencia artificial](USO_IA.md)

**© 2026 Álvaro Pérez Cacho.** Contenidos originales bajo [CC BY-SA 4.0](LICENCIA.md). Los materiales de terceros están excluidos de la licencia.

[Volver al planteamiento](#planteamiento)
