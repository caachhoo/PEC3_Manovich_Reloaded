# MANOVICH RELOADED

![Portada de Manovich Reloaded: Premiere Pro, texto y vídeo; Math Notes, escritura y cálculo.](assets/Manovich%20Reloaded_%20Hibridacio%CC%81n%20Digital.png)

*Portada ilustrativa generada con ChatGPT (OpenAI, 2026). No reproduce capturas de las pruebas.*

*Cuando escribir deja de ser solamente escribir.*

**Álvaro Pérez Cacho** · Cultura Digital · PEC 3  
Grado en Multimedia · Universitat Oberta de Catalunya (UOC)  
Diciembre de 2026

[Planteamiento](#planteamiento) · [01. Premiere Pro](#caso-1-premiere-pro) · [02. Math Notes](#caso-2-math-notes) · [Conclusión comparativa](#conclusión-comparativa) · [Evidencias](EVIDENCIAS.md) · [Bibliografía](REFERENCIAS.md) · [Uso de IA](USO_IA.md) · [Licencia](LICENCIA.md)

---

## Planteamiento

| 01 · Edición audiovisual | 02 · Escritura y cálculo |
| :--- | :--- |
| [![Montaje de Premiere con transcripción sincronizada](assets/premiere/05_corte_textual.webp)](#caso-1-premiere-pro) | [![Nota con variables y presupuesto recalculado](assets/math-notes/02_presupuesto_modificado.webp)](#caso-2-math-notes) |
| **El texto permite modificar el vídeo.** | **La escritura permite calcular.** |
| Premiere Pro · Text-Based Editing · 2023 | Apple · Math Notes · 2024 |

*Capturas propias de las pruebas, 14/12/2026. El personaje del vídeo procede del material auxiliar generado con Gemini / Veo 3.1 (Google, 2025).*

**¿Qué ocurre cuando herramientas que antes utilizábamos por separado empiezan a trabajar juntas?**

Para entender los dos casos es importante distinguir entre multimedia e hibridación. En «Comparación entre hibridez y multimedia», [Manovich (2013)](REFERENCIAS.md#marco-teórico) diferencia la convivencia de varios medios de la combinación de sus interfaces y técnicas. También propone observar cómo se relacionan los datos. En «Estrategias de hibridación» analiza cómo esa relación cambia nuestra forma de interactuar con los medios. En esta práctica me interesa comprobar si escribir permite realizar acciones sobre otro medio: editar un montaje o actualizar un cálculo.

---

## Caso 1: Premiere Pro

### Montar imágenes editando palabras

**Text-Based Editing · Adobe · 2023**

En mi experiencia en producción audiovisual, cuando necesitábamos localizar una frase concreta de una entrevista, normalmente la anotábamos en la hoja de script, donde registrábamos información sobre la grabación. Si no, teníamos que buscarla manualmente durante el montaje, recordando más o menos en qué momento del vídeo se decía.

En 2021, Adobe incorporó Speech to Text a Premiere Pro, una función que convierte lo que se dice en un vídeo en texto (una transcripción) y facilita la creación de subtítulos ([Philpott, 2021](https://blog.adobe.com/en/publish/2021/07/20/speech-to-text-available-now-in-premiere-pro)). Dos años después, en abril de 2023, presentó Text-Based Editing, que permite utilizar esa transcripción para editar el propio vídeo ([Philpott, 2023](https://blog.adobe.com/en/publish/2023/04/13/nab-2023-introducing-text-based-editing-premiere-pro-properties-panel-after-effects-more)). Aunque Premiere ya existía cuando Manovich publicó su libro, en este caso me centro en esta nueva forma de edición.

#### ¿Dónde se produce la hibridación en Premiere?

En «Estrategias de hibridación», [Manovich (2013)](REFERENCIAS.md#marco-teórico) explica que un medio puede servir como interfaz de otro, es decir, como una forma de acceder a él y trabajar con él. En Premiere, las palabras de la transcripción están vinculadas al momento del vídeo en el que se pronuncian y a los clips del montaje ([Adobe, 2026b](https://helpx.adobe.com/premiere/desktop/edit-projects/edit-video-using-text-based-editing/overview-of-text-based-editing.html)).

Considero que hay una diferencia importante entre generar subtítulos y editar el vídeo desde su transcripción. No se trata solo de mostrar texto junto al vídeo: las operaciones de selección y corte de palabras se trasladan al montaje. El texto no pierde su función anterior, pero adquiere otra: además de representar lo que alguien dice, permite editar el fragmento correspondiente ([Adobe, 2026a](https://helpx.adobe.com/es/premiere/desktop/edit-projects/edit-video-using-text-based-editing/edit-sequences-using-text-based-editing.html)).

#### ¿Qué ocurrió durante la prueba?

Para comprobar cómo funciona, utilicé un vídeo de diez segundos generado con Gemini (Veo 3.1). En la primera transcripción, al seleccionar una frase, Premiere marcaba el fragmento del vídeo correspondiente. Después activé la edición basada en texto y eliminé una frase, dejando el montaje en 7,33 segundos. A continuación hice la prueba al revés: eliminé un fragmento directamente desde la línea de tiempo, donde organizamos los vídeos y audios del montaje, y la transcripción también cambió. La secuencia quedó en 2,75 segundos. Así pude comprobar la conexión en ambos sentidos: texto y línea de tiempo actúan sobre la misma secuencia. Estas cifras indican la duración del montaje en cada momento, no el tiempo que tardé en editarlo.

| Operación | Duración | Evidencia |
| :--- | ---: | :--- |
| Secuencia original | 10,00 s | [P02](assets/premiere/02_transcripcion_estatica.webp) |
| Corte mediante la transcripción | 7,33 s | [P05](assets/premiere/05_corte_textual.webp) |
| Corte posterior en la línea de tiempo | 2,75 s | [P06](assets/premiere/06_corte_timeline.webp) |

![Dos segmentos de vídeo y audio y transcripción reducida a dos frases](assets/premiere/05_corte_textual.webp)

*Figura 1. Del texto al vídeo: al eliminar una frase de la transcripción, también se elimina el fragmento correspondiente del montaje. Duración: 00:00:07:08. Captura propia P05, 14/12/2026.*

![Tras eliminar un clip, la línea de tiempo contiene un segmento y la transcripción conserva la primera frase](assets/premiere/06_corte_timeline.webp)

*Figura 2. Del vídeo al texto: al eliminar un clip de la línea de tiempo, también se modifica la transcripción. Duración: 00:00:02:18. Captura propia P06, 14/12/2026. Para realizar esta prueba utilicé un vídeo que generé con Gemini / Veo 3.1 (Google, 2025), con la autorización del profesor.*

[Consultar el registro experimental completo y las seis capturas](EVIDENCIAS.md#premiere-pro).

#### Conclusiones: ¿cómo cambia mi forma de montar?

No creo que esta herramienta sirva únicamente para ahorrar tiempo. También puede cambiar nuestra forma de plantear un montaje. Por ejemplo, si estamos editando un documental, podemos leer las declaraciones de las personas entrevistadas, elegir las frases que nos interesan y empezar a construir el vídeo a partir de ellas, incorporando imágenes que tengan relación con lo que se está contando.

Personalmente, me ha resultado más intuitivo buscar una frase leyendo el texto que intentar encontrarla en la línea de tiempo. En un vídeo de diez segundos puede que la diferencia no sea demasiado grande, pero si estuviéramos trabajando con una entrevista de cuarenta minutos, creo que la búsqueda manual podría resultar bastante pesada.

Aun así, considero imprescindible ver y escuchar el vídeo antes de exportarlo o entregarlo, porque las transcripciones automáticas pueden equivocarse. Para mí, la hibridación aporta otra forma de acceder al montaje: puedo localizar y seleccionar los fragmentos leyendo, pero la decisión de cómo montar y la revisión del resultado siguen dependiendo del montador.

[Volver al planteamiento](#planteamiento)

---

## Caso 2: Math Notes

### Un cuaderno que calcula

**Math Notes (Notas matemáticas) · Apple · 2024**

Para cálculos sencillos, la calculadora habitual me parece suficiente. Lo que sí me parece interesante de Math Notes es disponer de un documento cuyos resultados se actualicen automáticamente, sobre todo al trabajar con presupuestos más complejos.

Apple presentó Math Notes el 10 de junio de 2024 junto con iPadOS 18. Esta herramienta permite escribir operaciones con el teclado o a mano, utilizar variables (valores que podemos cambiar) y crear gráficas dentro de una misma nota ([Apple, 2024](https://www.apple.com/es/newsroom/2024/06/ipados-18-introduces-powerful-intelligence-features-and-apps-for-apple-pencil/)). Según su documentación, cuando cambiamos el valor de una variable también se actualizan las operaciones y las gráficas que dependen de ella ([Apple, s. f.](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios)).

#### ¿Dónde se produce la hibridación en Math Notes?

En «La ampliabilidad permanente», [Manovich (2013)](REFERENCIAS.md#marco-teórico) explica que el software permite incorporar nuevas posibilidades a los medios sin modificar el dispositivo físico. La distinción que plantea en «Comparación entre apariencia y función» me ayuda a entender Math Notes como una superherramienta: conserva la apariencia de un cuaderno, pero reúne la escritura y las técnicas de cálculo. La hibridación está en su conexión: al cambiar un dato escrito que funciona como variable, se actualizan las operaciones vinculadas a él, sin tener que copiar las cifras a una calculadora.

Poder escribir las operaciones con el dedo me ha parecido una manera más natural de utilizar la tecnología. Al fin y al cabo, estamos escribiendo como lo haríamos sobre un papel con un bolígrafo o un lápiz, solo que esta vez la escritura de una operación puede activar su cálculo. Lo que me parece interesante no es tener varias herramientas en una misma aplicación, sino las posibilidades que ofrece su conexión.

#### ¿Cómo lo he comprobado?

Para probar la herramienta, planteé un presupuesto audiovisual ficticio con cuatro datos: las horas de trabajo, el precio por hora, el material y el transporte. Primero cambié las horas de cuatro a seis y el total pasó de 200 a 260 euros. Después aumenté el precio por hora de 30 a 45 euros y el presupuesto se actualizó a 350 euros. No tuve que volver a introducir todas las operaciones. También probé a escribir operaciones a mano: el iPhone resolvió la multiplicación 450 × 2 y mostró 900.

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

*Figura 3. El mismo presupuesto antes y después de cambiar las horas de trabajo. Capturas propias M01 y M02, 14/12/2026; recortes para preservar la privacidad.*

<p align="center"><img src="assets/math-notes/07_manuscrito.webp" alt="Operación manuscrita 450 por 2 con resultado de 900" width="300"></p>

*Figura 4. Operación escrita con el dedo y resuelta automáticamente: 450 × 2 = 900. Captura propia M07, 14/12/2026. El resultado de la operación anterior no se ve completo en la captura.*

#### Otras herramientas y una limitación de la prueba

Math Notes no es la primera herramienta que relaciona ecuaciones y gráficas. GeoGebra ya permite actualizar una representación cuando cambia la otra ([GeoGebra, s. f.](https://geogebra.github.io/docs/manual/es/Vistas/)). La diferencia de enfoque está en llevar estas posibilidades a una aplicación de notas que podemos utilizar en situaciones cotidianas. Esta comparación se basa en la documentación de GeoGebra, no en una prueba propia.

También probé a crear una gráfica. Al cambiar directamente la ecuación de 30x + 80 a 45x + 80, la inclinación de la recta cambió. Sin embargo, en la prueba con variables, el presupuesto se actualizó a 350 euros, pero la gráfica parecía seguir mostrando los valores anteriores. No pude determinar por qué ocurrió. Por tanto, comprobé la conexión entre las variables y los resultados numéricos, aunque no pude confirmar que la última gráfica se actualizara correctamente. No puedo generalizar ese desajuste a todos los usos de Math Notes.

| Prueba gráfica | Evidencia |
| :--- | :--- |
| y = 30x + 80 | [M03 · Gráfica inicial](assets/math-notes/03_grafica_mac.webp) |
| y = 45x + 80 | [M04 · Cambio de ecuación](assets/math-notes/04_grafica_iphone.webp) |
| Ecuación expresada con variables | [M05–M06 · Resultado y límite](EVIDENCIAS.md#apple-math-notes) |

<p align="center"><img src="assets/math-notes/06_desajuste.webp" alt="Nota con total numérico de 350 euros y gráfica aparentemente correspondiente a la tarifa anterior" width="360"></p>

*Figura 5. El presupuesto muestra 350 €, pero para seis horas la gráfica parece indicar unos 260 €. Captura propia M06, 14/12/2026; recortes para preservar la privacidad. Véase el [manual de Apple sobre actualización de valores](https://support.apple.com/es-es/guide/iphone/iph46efa613a/ios).*

#### Conclusiones del caso

Utilizaría esta superherramienta para elaborar presupuestos profesionales que tenga que modificar varias veces: las funciones conectadas permiten trabajar de una manera distinta a la de un cuaderno convencional. Al igual que en Premiere, considero imprescindible revisar el resultado final.

[Consultar el registro experimental completo y las siete capturas](EVIDENCIAS.md#apple-math-notes).

[Volver al planteamiento](#planteamiento)

---

## Conclusión comparativa

En ambos casos, escribir deja de ser solamente escribir: en Premiere permite editar el montaje y en Math Notes permite actualizar los cálculos. Relaciono estos ejemplos con «Una remezclabilidad profunda» de [Manovich (2013)](REFERENCIAS.md#marco-teórico), porque lo que se combina no son solo contenidos, sino técnicas de trabajo. Creo que el software tiende a reunir cada vez más funciones en una misma herramienta, pero no pienso que eso tenga que ser siempre mejor. Personalmente, prefiero un programa con menos funciones, pero que estén bien conectadas entre sí, a otro que tenga muchas y funcionen por separado. Hay herramientas que, precisamente por centrarse en hacer menos cosas y hacerlas mejor, nos permiten obtener mejores resultados.

| | Premiere Pro | Math Notes |
| :--- | :--- | :--- |
| ¿Cómo interactuamos? | Editando palabras | Escribiendo operaciones |
| ¿Qué se conecta? | Palabras de la transcripción y clips de la secuencia | Datos escritos (variables) y resultados de las operaciones |
| ¿Qué nos permite hacer? | Aplicar técnicas de edición de texto al montaje | Reutilizar cálculos al modificar los datos de la nota |
| ¿Qué debemos revisar? | Posibles errores de transcripción y el montaje final | Los cálculos y su gráfica |

*Comparación de lo que he observado en mis pruebas, sin medir el rendimiento de las aplicaciones.*

---

## Referencias y créditos

[Bibliografía y fuentes originales](REFERENCIAS.md) · [Documentación experimental](EVIDENCIAS.md) · [Uso de inteligencia artificial](USO_IA.md)

**© 2026 Álvaro Pérez Cacho.** Contenidos originales bajo [CC BY-SA 4.0](LICENCIA.md). Los materiales de terceros están excluidos de la licencia.

[Volver al planteamiento](#planteamiento)
