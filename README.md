# MANOVICH RELOADED

*Cuando escribir deja de ser solamente escribir.*

**Álvaro Pérez Cacho** · Cultura Digital · PEC 3  
Universitat Oberta de Catalunya (UOC) · Diciembre de 2026

> **Versión de trabajo privada.** Las aportaciones personales revisadas están incorporadas. Queda desarrollar la interpretación teórica y la narración de las pruebas a partir de las fuentes y evidencias.

[01. Premiere Pro](#caso-1-premiere-pro) · [02. Math Notes](#caso-2-math-notes) · [Evidencias](EVIDENCIAS.md) · [Referencias](REFERENCIAS.md) · [Uso de IA](USO_IA.md) · [Licencia](LICENCIA.md)

---

## Caso 1: Premiere Pro

### Montar imágenes editando palabras

**Adobe Premiere Pro · Text-Based Editing · 2023**

En mi experiencia en producción audiovisual, cuando necesitábamos localizar una frase concreta dentro de una entrevista, solíamos anotarla en la hoja de script o buscarla manualmente durante el montaje, recordando aproximadamente en qué momento del vídeo se había pronunciado.

#### Contexto y marco de lectura

| Fecha | Fuente documental |
| :--- | :--- |
| 2021 | Transcripción y subtitulado automáticos: [Philpott (2021)](https://blog.adobe.com/en/publish/2021/07/20/speech-to-text-available-now-in-premiere-pro). |
| 2023 | Incorporación de operaciones de montaje a través del texto: [Philpott (2023)](https://blog.adobe.com/en/publish/2023/04/13/nab-2023-introducing-text-based-editing-premiere-pro-properties-panel-after-effects-more). |
| 2026 | Documentación de la sincronización dinámica entre transcripción, códigos de tiempo y clips: [Adobe (2026)](https://helpx.adobe.com/premiere/desktop/edit-projects/edit-video-using-text-based-editing/overview-of-text-based-editing.html). |

*Marco conceptual de consulta:* Manovich (2013), «Comparación entre hibridez y multimedia», «Algoritmos y estructuras de datos» y «Una remezclabilidad profunda». Se analiza la funcionalidad de 2023, no el Premiere histórico que aparece en el libro.

#### De la representación a la intervención

Creo que la diferencia entre generar subtítulos y poder editar el vídeo modificando su transcripción es significativa. La edición basada en texto amplía las posibilidades propias del montaje audiovisual y puede ayudar a optimizar los flujos de trabajo y aumentar la productividad.

Además, considero que no se trata solamente de agilizar el montaje, sino también de cambiar la manera de plantearlo. En un documental, por ejemplo, podríamos utilizar las declaraciones transcritas de los entrevistados para localizar las frases que nos interesan y, a partir de ellas, construir el montaje e incorporar imágenes relacionadas con lo que se está diciendo.

**[Pendiente de autor: conectar esta reflexión con la distinción entre multimedia e hibridación de Manovich y explicar la prueba bidireccional a partir de P03–P06. Quedan aproximadamente 241 palabras para alcanzar las 500, sin contar las tablas y pies de figura.]**

#### Evidencias: de la selección al montaje

| Operación | Duración | Captura |
| :--- | ---: | :--- |
| Secuencia original | 10,00 s | [P02](assets/premiere/02_transcripcion_estatica.webp) |
| Eliminación de una frase desde el texto | 7,33 s | [P05](assets/premiere/05_corte_textual.webp) |
| Eliminación posterior de un clip desde la línea de tiempo | 2,75 s | [P06](assets/premiere/06_corte_timeline.webp) |

*Tabla 1. Resultados de la prueba a 24 fps: 240, 176 y 66 fotogramas, respectivamente. La primera operación redujo la secuencia en 64 fotogramas (2,67 s; 26,7 %).*

![Transcripción y línea de tiempo con dos segmentos de vídeo y audio tras el corte](assets/premiere/05_corte_textual.webp)

*Figura 1. Edición desde el texto: duración 00:00:07:08. Captura propia P05, 14/12/2026.*

![Tras eliminar un clip, la línea de tiempo y la transcripción muestran un único segmento y la primera frase](assets/premiere/06_corte_timeline.webp)

*Figura 2. Edición desde la línea de tiempo: duración 00:00:02:18. Captura propia P06, 14/12/2026. El material audiovisual de ambas figuras se generó con Gemini / Veo 3.1 (Google, 2025). Su uso experimental fue autorizado por el profesor, según confirma el autor.*

[Consultar las seis capturas y las precisiones metodológicas](EVIDENCIAS.md#premiere-pro).

#### El papel del montador

Después de realizar la prueba con Text-Based Editing, lo que más me ha sorprendido es que, al seleccionar un fragmento de la transcripción, Premiere identifica directamente su posición en el vídeo y permite trabajar sobre él. Me ha resultado más intuitivo leer el texto que buscar el fragmento en la línea de tiempo, especialmente si pensamos en una entrevista de cuarenta minutos en lugar de un vídeo de diez segundos.

Sin embargo, considero imprescindible revisar siempre la imagen y el sonido antes de exportar o entregar el resultado, ya que las transcripciones automáticas pueden contener errores. Desde mi punto de vista, esta herramienta facilita la localización y selección del material, pero no sustituye la revisión audiovisual ni el criterio del montador.

---

## Caso 2: Math Notes

### Un cuaderno que calcula

**Apple · Math Notes · 2024**

#### Contexto y marco de lectura

| Fuente | Aportación |
| :--- | :--- |
| [Apple (2024)](https://www.apple.com/es/newsroom/2024/06/ipados-18-introduces-powerful-intelligence-features-and-apps-for-apple-pencil/) | Presentación de Math Notes con iPadOS 18. |
| [Apple (s. f.-a)](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios) | Expresiones manuscritas y relaciones entre variables y resultados. |
| [Apple (s. f.-b)](https://support.apple.com/es-es/guide/iphone/iph09ad8b507/ios) | Representación gráfica y actualización al modificar ecuaciones. |
| [GeoGebra (s. f.)](https://geogebra.github.io/docs/manual/es/Vistas/) | Vínculo dinámico entre representaciones matemáticas. Comparación documental, no experimental. |

*Marco conceptual de consulta:* Manovich (2013), «Comparación entre apariencia y función» y «La ampliabilidad permanente». El enfoque de la calculadora como superherramienta procede de la orientación del profesor.

#### La escritura como interfaz de cálculo

Escribir las operaciones con el dedo me ha parecido una forma más natural de utilizar la tecnología. Al fin y al cabo, recuperamos el gesto de escribir sobre el papel con un bolígrafo o un lápiz, pero lo trasladamos a la pantalla de un dispositivo.

**[Pendiente de autor: relacionar el gesto de escribir con la ampliación funcional de Manovich; desarrollar la prueba de las variables, la comparación documental con GeoGebra y la discrepancia gráfica. Quedan aproximadamente 358 palabras para alcanzar las 500, sin contar tablas y pies de figura.]**

#### Evidencias: el presupuesto como documento dinámico

| Variable o resultado | Inicial | Cambio de horas | Cambio de tarifa |
| :--- | ---: | ---: | ---: |
| Horas | 4 | 6 | 6 |
| Tarifa por hora | 30 € | 30 € | 45 € |
| Material | 50 € | 50 € | 50 € |
| Transporte | 30 € | 30 € | 30 € |
| Mano de obra | 120 € | 180 € | 270 € |
| **Total** | **200 €** | **260 €** | **350 €** |

*Tabla 2..*

| [Antes: 4 horas](assets/math-notes/01_presupuesto_inicial.webp) | [Después: 6 horas](assets/math-notes/02_presupuesto_modificado.webp) |
| :--- | :--- |
| ![Presupuesto inicial de 200 euros](assets/math-notes/01_presupuesto_inicial.webp) | ![Presupuesto recalculado a 260 euros](assets/math-notes/02_presupuesto_modificado.webp) |

*Figura 3. Dos estados de la nota tras modificar las horas de trabajo. Capturas propias M01 y M02, 14/12/2026. recortes para preservar la privacidad.*

![Operación manuscrita 450 por 2 con resultado de 900](assets/math-notes/07_manuscrito.webp)

*Figura 4. Operación manuscrita resuelta en el iPhone: 450 × 2 = 900. Captura propia M07, 14/12/2026. El resultado de la suma anterior quedó fuera de cuadro.*

#### Un límite de la prueba

| Ecuación o cambio | Evidencia |
| :--- | :--- |
| y = 30x + 80 | [M03 · Gráfica inicial](assets/math-notes/03_grafica_mac.webp) |
| y = 45x + 80 | [M04 · Cambio de ecuación](assets/math-notes/04_grafica_iphone.webp) |
| y = tarifa × x + material + transporte | [M05 · Variables](assets/math-notes/05_grafica_variables.webp) |
| Tarifa = 45 €/h | [M06 · Desajuste observado](assets/math-notes/06_desajuste.webp) |

![Nota con total numérico de 350 y gráfica aparentemente correspondiente a la tarifa anterior](assets/math-notes/06_desajuste.webp)

*Figura 5. El presupuesto se recalculó a 350 €, pero la recta parecía conservar la pendiente previa. A seis horas se aprecia un valor gráfico aproximado de 260, no 350. Captura propia M06, 14/12/2026. Aunque Apple (s. f.-a) documenta la actualización de las gráficas vinculadas a variables, la causa de esta discrepancia no se ha aislado. recortes para preservar la privacidad.*

[Consultar las siete capturas y las precisiones metodológicas](EVIDENCIAS.md#apple-math-notes).

#### Una utilidad que depende del contexto

Para cálculos simples y básicos, no creo que Math Notes cambie demasiado nuestra forma de calcular. La calculadora convencional es una herramienta suficientemente desarrollada para resolverlos. Sin embargo, considero que un documento escrito que recalcula automáticamente sus resultados puede resultar muy útil para operaciones más complejas, como los presupuestos en los que existen diferentes variables y cálculos relacionados.

Confiaría en esta herramienta para elaborar un presupuesto profesional, pero no sin revisar los resultados. Es el mismo criterio que aplico a Premiere Pro: las posibilidades que ofrece el software no eliminan la necesidad de comprobar el resultado final.

---

## Reflexión comparativa

Creo que la evolución del software tiende a integrar cada vez más funciones en una misma herramienta, aunque no considero que esta sea necesariamente la mejor opción en todos los casos. También hay herramientas que, reduciendo el número de funciones y mejorando cada una de ellas, permiten optimizar los resultados y ofrecer un producto más eficaz.

---

## Referencias y créditos

[Referencias bibliográficas completas](REFERENCIAS.md) · [Galería de evidencias](EVIDENCIAS.md) · [Declaración de uso de IA](USO_IA.md)

**© 2026 Álvaro Pérez Cacho.** Contenidos originales bajo [CC BY-SA 4.0](LICENCIA.md). Los materiales de terceros están excluidos de esta licencia.
