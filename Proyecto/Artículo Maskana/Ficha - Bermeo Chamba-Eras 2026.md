# Ficha de Análisis Crítico Editorial: Bermeo y Chamba-Eras (2026)

**Propósito:** Análisis crítico, reflexivo y detallado de un artículo publicado en la revista Maskana, valorado como referente de estructura editorial, rigor metodológico y reproducibilidad para Bosque Sonoro (intervención educativa infantil asistida por tecnología interactiva), contrastado sistemáticamente con la Guía Editorial de Maskana. Nota: la afinidad temática es indirecta (visión por computadora aplicada a medicina veterinaria); el valor del artículo para Bosque Sonoro está en su diseño tecnológico modular, su validación experta y sus prácticas de transparencia, no en su población ni en su dominio.

---

## 1. Ficha Bibliográfica y Metadatos

**Título (ES):** Modelo de inteligencia artificial basado en DenseNet-121 para la detección de puntos anatómicos faciales en gatos

**Título (EN):** Artificial Intelligence Model Based on DenseNet-121 for Feline Facial Landmark Detection

**Autores y filiación:** Luis Bermeo y Luis Chamba-Eras (lachamba@unl.edu.ec, autor de correspondencia) — Universidad Nacional de Loja, Ecuador.

**Revista / Edición:** Maskana, 2026, Vol. 17, N.º 1, pp. 25–40. Tipo de documento: Artículo científico (versión original).

**Fechas del proceso editorial:** Recibido: 3 de septiembre de 2025 | Aprobado: 18 de enero de 2026 | Publicado en línea: 30 de junio de 2026.

**DOI:** https://doi.org/10.18537/mskn.17.01.02

**Enlaces de fuente:**

- Página del artículo en Maskana OJS: no consta en el PDF analizado (solo el DOI).
- Archivo analizado: a2.pdf

---

## 2. Análisis Crítico por Componentes y Contraste con la Guía Editorial de Maskana

### 2.1. Introducción

**Contextualización del problema:** Sitúa el análisis automático de expresiones faciales animales como campo emergente en medicina veterinaria, con la evaluación del dolor y del bienestar como necesidad central. Señala que las herramientas manuales de análisis facial son subjetivas y requieren formación especializada, lo que justifica métodos objetivos basados en puntos anatómicos de referencia (landmarks). Describe el sistema CatFACS (48 landmarks felinos), el uso de IA en veterinaria, el reconocimiento automatizado del dolor en gatos y el dataset CatFLW.

**Identificación de la brecha de investigación:** Se formula de forma parcial pero reconocible: persisten limitaciones de tamaño muestral, diversidad racial y condiciones de captura en los datasets felinos, y se justifica DenseNet-121 porque "aún no ha sido implementada" en landmarks felinos. No se enuncia la brecha como un párrafo propio ni se diferencia entre el vacío de datos y el vacío de arquitectura.

**Justificación y antecedentes:** Amplia y actualizada (2019–2025), con base en el grupo de Martvel, Feighelstein y Zamansky, pero con apilamiento sistemático de citas (hasta cinco autores por afirmación) y repetición de las mismas referencias en párrafos consecutivos, lo que alarga el texto sin añadir información. Incluye ejemplos de IA en ganado, cerdos y radiología canina que se alejan del foco facial felino.

**Formulación del objetivo, preguntas e hipótesis:** Cierra con un objetivo claro (evaluar un modelo modular basado en DenseNet-121 en cuatro fases y comparar tres optimizadores, orientado a su utilidad clínica). No plantea preguntas ni hipótesis. Hay incoherencias de formulación: el Resumen y la Introducción dicen "evaluar", pero la sección 3.1 afirma que el objetivo era "proponer" el modelo; además, la Introducción adelanta resultados ("arquitectura escalonada, validada clínicamente", "se evaluó el desempeño de tres algoritmos") y llama "segmentación" a la fase que luego se denomina "detección" de regiones.

**Contraste con la Guía Editorial de Maskana:** Cumplimiento alto. Delimita el problema, sintetiza el estado del arte y termina con el objetivo, tal como exige la guía; se recomienda unificar la redacción del objetivo y reducir el apilamiento de citas.

### 2.2. Materiales y Métodos (Metodología)

**Diseño de investigación:** Estudio experimental computacional estructurado con el marco CRISP-ML(Q) (Studer et al., 2021). Se enumeran las etapas de comprensión del problema, preparación de datos y aumento de datos; no se describen las etapas restantes del marco (modelado, evaluación, despliegue, monitoreo).

**Población, muestra y criterios:** Dataset CatFLW con 2079 imágenes anotadas con 48 landmarks, dividido 80 % entrenamiento y 20 % prueba. Para validación externa se recolectaron 36 imágenes de gatos mediante encuesta, revisadas por una médica veterinaria especialista. No se describen criterios de inclusión de las imágenes externas, el origen de los participantes de la encuesta ni su consentimiento. La cifra de imágenes de CatFLW es inconsistente con la Introducción y la Discusión (2091).

**Entorno y procedimientos:** Pipeline modular de cuatro etapas (detección de rostro, detección de regiones, localización de landmarks y ensamblaje; Figura 1) con DenseNet-121 como extractor de características y capa final lineal de 96 salidas (x, y de 48 puntos). Entrenamiento de 300 épocas, lote de 16, tres optimizadores (Adam, AdaMax, AdamW), preprocesamiento a 224×224 px y aumento de datos (rotación, brillo, contraste, ruido gaussiano, desenfoque). Entorno: GPU NVIDIA GTX 1660 Ti, Python y PyTorch; código y resultados en GitHub y Google Drive. Se justifica la elección de DenseNet-121 frente a DenseNet-169 y ResNet-101, pero sin reportar esos experimentos.

**Instrumentos y técnicas de recolección/análisis:** Métricas NME y MSE; comparación de optimizadores con prueba t de Student y ANOVA de una vía (α = 0.05), aclarando que el análisis es comparativo y no inferencial. Validación clínica por una médica veterinaria con puntuación de 1 a 100 por imagen según correspondencia anatómica (CatFACS/CatFLW). Se declara exención de revisión del CEISH de la Universidad Nacional de Loja por usar imágenes públicas y encuestas sin datos sensibles.

**Contraste con la Guía Editorial de Maskana:** Cumplimiento parcial-alto. Cubre los cinco bloques metodológicos (diseño, datos, entorno, tecnología y análisis estadístico) y dedica un apartado específico a reproducibilidad (2.7), lo que es una fortaleza. Aspectos mejorables:

- Faltan hiperparámetros clave (tasa de aprendizaje, función de pérdida, semillas, número de corridas) y no se aclara sobre qué unidades se aplican las pruebas t y ANOVA (corridas, épocas o imágenes).
- Se emplean "pérdida de validación" y conjunto de "prueba" sin describir un conjunto de validación separado.
- Las normalizaciones de NME difieren entre apartados (1.54 en prueba, 0.08–0.29 por región, 0.0177 en validación externa) sin explicación.
- El apartado 2.3 contiene resultados (mejor modelo por etapa, NME de 1.5444), que corresponden a Resultados.
- Incluye un tercer nivel de numeración (2.3.1), contra la regla de limitar la subdivisión a un solo nivel.
- Los repositorios se citan con enlaces acortados (goo.su), frágiles para la reproducibilidad a largo plazo, y no se indican versiones de software.
- La exención del CEISH corresponde a un comité de seres humanos; no se menciona un comité de bienestar animal ni el consentimiento de los tutores de los gatos fotografiados.

### 2.3. Resultados

**Organización y presentación:** Siete subsecciones (3.1–3.7) que recorren validación del modelo, desempeño global, precisión por región, visualizaciones, validación externa y clínica, comparación con otros modelos y cumplimiento del objetivo. Tras cada bloque aparece una "Interpretación clínica" en cursiva.

**Tablas, figuras e indicadores:** 3 tablas y 7 figuras (10 recursos en total, incluida la Figura 1 de Métodos). Resultados clave:

- Tabla 1: NME similar entre optimizadores (1.5417–1.5454); pérdida de validación de 81.63 (Adam), 92.30 (AdaMax) y 81.51 (AdamW); diferencia significativa solo Adam vs. AdaMax (t = 2.31).
- Tabla 2 (rotulada "Tabla 1" por error): NME por región, mejor en orejas (≈ 0.08) y nariz (≈ 0.12), peor en ojos (≈ 0.29); ANOVA con p entre 0.01 y 0.05.
- Tabla 3: validación externa con NME 0.0177, MSE 143.87 y puntaje clínico promedio de 99.56/100 (33 imágenes con 99–100 % y 3 con 98 %).
- Comparación referencial con EfficientNetV2S (NME 2.83) y ConvNeXtTiny (2.78).

**Contraste con la Guía Editorial de Maskana:**

- **Aciertos:** Tablas con título y fuente, líneas horizontales, intervalos de confianza al 95 % y figuras con pie explicativo; el volumen de recursos se ubica exactamente en el máximo de 10 tablas y figuras; se declara con transparencia que la comparación con otros modelos es solo referencial.
- **Aspectos mejorables:**
  - La conclusión de que Adam fue el mejor optimizador no se sostiene con los datos: AdaMax tiene el menor NME, AdamW tiene la menor pérdida de validación y Adam no difiere significativamente de AdamW.
  - El texto afirma que el ANOVA mostró diferencias significativas "en los ojos" y que esa zona es la más sensible, pero la Tabla 2 muestra p ≤ 0.05 en todas las regiones, con el valor más bajo en la nariz (p = 0.01).
  - Se reportan valores de p solo como umbral y sin grados de libertad ni tamaños del efecto.
  - Los apartados 3.1, 3.6, 3.7 y las "Interpretaciones clínicas" son discusión o conclusión dentro de Resultados.
  - La puntuación de 99.56/100 es la valoración subjetiva de una sola evaluadora, no una métrica de exactitud, y no se informa acuerdo interobservador.
  - La comparación con modelos entrenados en otras tareas y datasets (detección de contenido NSFW y diagnóstico de ganglios linfáticos) no es válida como evidencia de superioridad.
  - Mezcla pasado con presente ("se observa", "demuestra"), cuando la guía recomienda redactar Resultados en pasado; los textos internos de las Figuras 4–6 son poco legibles en el PDF.

### 2.4. Discusión

**Ubicación estructural:** Sección 4 independiente, delimitada antes de las Conclusiones, tal como recomienda la guía para manuscritos experimentales.

**Interpretación crítica y comparación con estudios previos:** Explica por qué el enfoque modular es adecuado en visión animal (variabilidad morfológica, pelaje, escasez de datos anotados), compara con trabajos en ganado, aves y con datasets previos (CAF/CAFM, Zhang et al., 2008) y destaca la ventaja del dataset CatFLW. Afirma que modelos más complejos "fueron menos precisos (NME > 2.7)", contradiciendo la cautela de la sección 3.6 sobre la comparación referencial. El nombre del modelo de Sun y Murata aparece como CAFM en la Introducción y como CAF en la Discusión.

**Aportes, limitaciones e implicaciones:** Enumera tres contribuciones (primera implementación modular de DenseNet-121 en landmarks felinos, aumento de datos avanzado y comparación de optimizadores). Reconoce limitaciones reales: mayor variabilidad en ojos, solo 36 imágenes externas, entrenamiento solo en gatos y comparación acotada de optimizadores. Plantea implicaciones (viabilidad en clínicas con pocos recursos, vínculo con la Feline Grimace Scale) y líneas futuras (apps móviles, otras especies, más datos). No discute que el modelo detecta landmarks y no dolor: la evaluación del dolor es una aplicación propuesta, no un resultado probado.

**Contraste con la Guía Editorial de Maskana:** Cumplimiento alto, con matices. Compara con la literatura, explica resultados menos favorables (ojos) y declara limitaciones. Se recomienda mantener la redacción en presente (guía), retirar el párrafo final que repite las Conclusiones y evitar afirmaciones de novedad ("primera implementación", "aporte metodológico novedoso") sin una revisión sistemática que las respalde.

### 2.5. Conclusiones

**Correspondencia con objetivos:** Responde al objetivo declarado: precisión alta y NME estable, pipeline jerárquico, utilidad como herramienta complementaria que reduce la subjetividad. Sin embargo, repite resultados y afirma que el modelo es "más eficiente y preciso que arquitecturas de mayor complejidad" y que la relevancia clínica está "comprobada", afirmaciones más fuertes que la evidencia presentada.

**Contribuciones y líneas futuras:** Incluye limitaciones (dependencia de datasets etiquetados, validación externa reducida, condiciones extremas de iluminación y expresiones atípicas) y propone ampliar el conjunto externo, incorporar evaluación interobservador y explorar Vision Transformers y enfoques multimodales.

**Contraste con la Guía Editorial de Maskana:** Cumplimiento alto. Cubre síntesis de objetivos, impacto de los resultados, limitaciones y desarrollos futuros; se recomienda moderar el lenguaje de certeza y evitar duplicar las limitaciones ya expuestas en la Discusión.

### 2.6. Referencias Bibliográficas

**Aplicación de normas de citación:** 35 referencias en orden alfabético, con cursivas en revistas y volúmenes y DOI en casi todas (algunas con URL, preprint de arXiv o enlace de web.archive.org). Citas en el texto autor-año; uso de "y" como conector, según APA 7 en español.

**Contraste con la Guía Editorial de Maskana:** Cumplimiento alto con APA 7.ª edición, con fallas puntuales de trazabilidad:

- GAIDeT (2025) se cita en la declaración de IA pero no aparece en el listado.
- Feighelstein et al. (2023) figura antes que Feighelstein et al. (2022), contra el orden cronológico dentro de un mismo primer autor.
- La referencia de PyTorch parece incluir nombres de empresas (Xamla, Nabla) como apellidos de autores.
- Algunas fuentes citadas para comparar rendimiento (Saxena et al., 2023; Bouamrane et al., 2025) pertenecen a tareas distintas del problema.
- Las citas en bloque de la Introducción dificultan verificar qué fuente respalda cada afirmación.

### 2.7. Otros Aspectos Editoriales

**Título:** 16 palabras en español y 11 en inglés. La versión en inglés cumple el rango recomendado de 10 a 12 palabras; la versión en español lo supera.

**Resumen y Palabras clave:** Resumen bilingüe (ES/EN) en un solo párrafo, claramente inferior a 250 palabras, estructurado en objetivo, método, resultados y conclusión, con 5 palabras clave en ambos idiomas (dentro del rango de 3–7 / máx. 6). Se redacta en pasado, salvo la conclusión final en presente. El Resumen presenta "99–100 %" de precisión anatómica, cifra que en el cuerpo del artículo corresponde a un puntaje subjetivo de una evaluadora.

**Estructura y numeración:** IMRaD con 8 secciones numeradas (1 Introducción, 2 Materiales y métodos, 3 Resultados, 4 Discusión, 5 Conclusiones, 6 Agradecimientos, 7 Declaración de uso de IA generativa, 8 Referencias bibliográficas). Subsecciones de segundo nivel (2.1–2.8, 3.1–3.7) y un tercer nivel en 2.3.1. Total de 3 tablas y 7 figuras (10), en el límite del máximo. La segunda tabla repite el rótulo "Tabla 1" y el texto la llama "Tabla 2".

**Metadatos y políticas:** Muestra íconos ORCID de ambos autores, correo de correspondencia, filiación completa, fechas de recepción, aprobación y publicación en línea, DOI, licencia CC BY-NC-SA 4.0 y bloque "Cómo citar". En ese bloque el año es 2025 (la publicación es de 2026) y el título contiene un error tipográfico ("gaciales"). Incluye declaración de uso de IA generativa con la taxonomía GAIDeT (ChatGPT 5, NotebookLM y Gemini; tareas delegadas: diseño de la investigación, análisis de datos, generación y resumen de texto, conclusiones, traducción y reformateo) y reconoce que la responsabilidad recae en los autores. No se observan en el PDF declaraciones de financiamiento, conflicto de intereses ni contribución de autores.

---

## 3. Síntesis de Buenas Prácticas y Lecciones para Bosque Sonoro

1. **Qué replicar:** La arquitectura expositiva del Método con un diagrama de flujo modular (Figura 1) y una subsección propia de entorno computacional y reproducibilidad (2.7); el uso de un marco metodológico explícito (CRISP-ML(Q)); la validación por una experta en un escenario real, que Bosque Sonoro puede adaptar a la rúbrica de evaluación fonolúdica y al protocolo de usabilidad infantil; las tablas con intervalos de confianza y fuente; la declaración explícita de que la comparación con otros modelos es solo referencial; una sección de limitaciones y líneas futuras; y la declaración de uso de IA generativa, útil si Bosque Sonoro emplea herramientas de IA en diseño, análisis o redacción.

2. **Qué mejorar respecto a este referente:** Acortar el título en español a 10–12 palabras; formular una brecha y una hipótesis explícitas; mantener los resultados fuera de Métodos y las interpretaciones fuera de Resultados; no declarar un "mejor" tratamiento sin que lo respalden los estadísticos (reportar p exactos, grados de libertad y tamaño del efecto); verificar la coherencia de cifras entre secciones (2079 vs. 2091 imágenes); contar con más de un evaluador y reportar acuerdo interobservador; usar un repositorio permanente con versión citable en lugar de enlaces acortados; en el caso de niños, incorporar consentimiento parental y asentimiento, y un comité de ética adecuado a la población; y evitar afirmar utilidad clínica o pedagógica más allá de lo medido.

3. **Precaución editorial:** Mantener un solo nivel de subdivisión (evitar apartados como 2.3.1); no exceder el máximo de 10 entre tablas y figuras (este artículo ya está en el límite); numerar y rotular correctamente cada tabla; verificar que todas las citas, incluidas normas o taxonomías, tengan entrada en el listado; revisar el bloque "Cómo citar" (año y título); y confirmar el ORCID de todos los coautores al momento del envío.
