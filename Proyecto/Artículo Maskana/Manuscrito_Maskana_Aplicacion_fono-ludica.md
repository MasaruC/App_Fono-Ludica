# **Prototipo fono-lúdico enfocado en la articulación fonética en aplicaciones educativas en estudiantes de nivel preescolar**

# **Phono-ludic prototype aimed at phonetic articulation in educational applications for preschool students**

**Angel G. León-García¹, Juan M. Campos-Luque², Erick M. A. Sandoval Dominguez³, Alvaro M. Melendez-Bustamante⁴** *(Autor de correspondencia: [completar correo institucional])*

1. Angel G. León-García, [Por completar: cargo/grado], Facultad de Ingeniería de Sistemas e Informática, Universidad Nacional Mayor de San Marcos, Lima, Perú. Correo: [completar] | ORCID: [completar]
2. Juan M. Campos-Luque, [Por completar: cargo/grado], Facultad de Ingeniería de Sistemas e Informática, Universidad Nacional Mayor de San Marcos, Lima, Perú. Correo: [completar] | ORCID: [completar]
3. Erick M. A. Sandoval Dominguez, [Por completar: cargo/grado], Facultad de Ingeniería de Sistemas e Informática, Universidad Nacional Mayor de San Marcos, Lima, Perú. Correo: [completar] | ORCID: [completar]
4. Alvaro M. Melendez-Bustamante, [Por completar: cargo/grado], Facultad de Ingeniería de Sistemas e Informática, Universidad Nacional Mayor de San Marcos, Lima, Perú. Correo: [completar] | ORCID: [completar]

**Recibido:** [Por completar] | **Aprobado:** [Por completar] | **Publicación en línea:** [Por completar]  
**Cómo citar:** [Por completar tras asignación editorial]

---

## **Resumen**

El desarrollo de la articulación fonética entre los 3 y 5 años resulta determinante para la inteligibilidad del habla y el aprendizaje posterior de la lectoescritura. En Lima Metropolitana, la dislalia funcional presenta alta prevalencia en educación inicial; sin embargo, el acceso a terapia presencial se ve restringido por barreras económicas y escasez de especialistas, mientras que la mayoría de las aplicaciones móviles comerciales carece de rigor fonoaudiológico y adecuación a la Interacción Niño-Computador (CCI). El objetivo de este estudio fue diseñar y estructurar la evaluación de usabilidad de un prototipo interactivo fono-lúdico de alta fidelidad (*Bosque Sonoro*) dirigido a preescolares con audición funcional de Lima Metropolitana. Se aplicó la metodología *Design Thinking* en sus cinco fases (empatizar, definir, idear, prototipar y evaluar), integrando criterios de calidad CCI, accesibilidad WCAG 2.2 y dinámicas de juegos verbales. Como resultado del proceso de diseño, se obtuvo un prototipo de arquitectura asimétrica dual compuesto por 13 vistas funcionales, interfaz infantil *Voice-First* libre de texto, cuatro metáforas pedagógicas, objetivos táctiles colosales (≥ 48 dp), ajuste dinámico de dificultad no punitivo y un portal adulto protegido mediante compuerta cognitiva (*MathGate*), junto con un protocolo mixto de evaluación formativa basado en heurísticas de Nielsen, escala MARS, PSSUQ y escala pictográfica infantil. El trabajo aporta un modelo de prototipado reproducible que articula fonoaudiología pediátrica y usabilidad infantil previo a la validación clínica.

***Palabras clave:*** Articulación fonética, prototipo educativo, usabilidad infantil, *Design Thinking*, interacción niño-computador, dislalia funcional.

---

## **Abstract**

The development of phonetic articulation between 3 and 5 years of age is decisive for speech intelligibility and subsequent literacy acquisition. In Metropolitan Lima, functional dyslalia shows high prevalence in early childhood education; however, access to face-to-face therapy is constrained by economic barriers and a shortage of specialists, while most commercial mobile applications lack speech-language rigor and Child–Computer Interaction (CCI) adequacy. The objective of this study was to design and structure the usability evaluation of a high-fidelity interactive phono-ludic prototype (*Bosque Sonoro*) aimed at preschoolers with functional hearing in Metropolitan Lima. The Design Thinking methodology was applied across its five phases (empathize, define, ideate, prototype, and test), integrating CCI quality criteria, WCAG 2.2 accessibility, and verbal game dynamics. As a result of the design process, a dual asymmetric architecture prototype was produced, comprising 13 functional views, a text-free Voice-First child interface, four pedagogical metaphors, colossal touch targets (≥ 48 dp), non-punitive dynamic difficulty adjustment, and an adult portal protected by a cognitive gate (MathGate), together with a mixed formative evaluation protocol based on Nielsen heuristics, the MARS scale, PSSUQ, and a child pictorial scale. This work provides a reproducible prototyping model that bridges pediatric speech therapy and child usability prior to clinical validation.

***Keywords:*** Phonetic articulation, educational prototype, child usability, Design Thinking, child–computer interaction, functional dyslalia.

---

## **1. Introducción**

La etapa preescolar (3 a 5 años) constituye un periodo crítico de plasticidad neurocognitiva en el que los niños consolidan el repertorio fonético-fonológico de su lengua materna y establecen las bases para la adquisición de la lectura y la escritura (Núñez Delgado & Santamarina Sancho, 2014). En este rango etario es frecuente la presencia de Procesos de Simplificación Fonológica (PSF) —omisiones, sustituciones y distorsiones— que deben remitir progresivamente conforme madura el control neuromotor orofacial; cuando persisten en ausencia de lesiones orgánicas o déficit auditivo, configuran una dislalia funcional (Susanibar et al., 2013). En Lima Metropolitana, la estandarización psicométrica del test TEPROSIF-R en 448 preescolares demostró una correlación negativa significativa entre la edad y la persistencia de PSF ($r = -0.64, p < 0.001$), identificando mayor dificultad en grupos consonánticos con líquidas y palabras polisilábicas entre los 3 y 4 años (Albarracín et al., 2013). A su vez, el diagnóstico situacional en instituciones de educación inicial de Lima Metropolitana ($n = 99$ docentes) evidenció que, aunque las maestras reconocen las dificultades fonológicas en el aula, carecen de herramientas tecnológicas validadas para acompañar la estimulación articulatoria y orientar a las familias (Huertas Domínguez & Roque Palacios, 2023).

En el ámbito pedagógico hispanohablante, las intervenciones presenciales basadas en juegos verbales y estimulación metafonológica han demostrado alta eficacia para corregir errores articulatorios antes del ingreso a primaria. En el Perú, un programa cuasiexperimental de juegos verbales y praxias bucofaciales en niños de 5 años redujo drásticamente las omisiones fonéticas de 78 a 1 caso y las sustituciones de 120 a 100 en el post-test (Pucuhuaranga Espinoza, 2016), hallazgo consistente con la correlación positiva ($r = 0.612, p = 0.008$) observada entre juegos verbales y expresión oral fonológica (Condori Larico, 2022) y con programas lúdico-fonológicos que lograron normalizar la articulación en el 74 % de los participantes y erradicar los casos graves de dislalia (Mora Espinoza et al., 2024). Asimismo, la estimulación temprana estructurada de la conciencia fonológica —siguiendo una progresión desde la conciencia silábica hacia la intrasilábica y fonémica— ha probado su eficacia en escolares de transición de sectores vulnerables (Arancibia et al., 2012). No obstante, la continuidad de la práctica presencial enfrenta barreras estructurales de costo, distancia y disponibilidad de especialistas, además de la monotonía percibida en las terapias tradicionales basadas en tarjetas estáticas, calificadas por fonoaudiólogos como poco atractivas e ineficaces para sostener la atención infantil (Du et al., 2023).

Frente a estas limitaciones, el uso de aplicaciones móviles y juegos serios (*serious games*) representa un complemento prometedor para ampliar la dosis de práctica en el hogar y el aula. Ensayos controlados en tabletas táctiles con preescolares ($n = 152$) han confirmado mejoras significativas en comprensión auditiva y vocalizaciones espontáneas (Peña et al., 2024), mientras que revisiones sistemáticas recientes sobre juegos digitales para rehabilitación del habla destacan que la combinación de retroalimentación multimodal y dificultad adaptativa incrementa la autonomía y motivación del menor (Abdoulqadir & Loizides, 2025). Sin embargo, persiste una brecha crítica en la calidad y usabilidad de las aplicaciones disponibles: al evaluar 132 apps comerciales mediante la escala MARS, solo el 14 % mostró potencial de beneficio terapéutico y muchas introducían errores graves de modelado acústico, como añadir la vocal neutra *schwa* tras consonantes aisladas (Furlong et al., 2018). De igual modo, las plataformas autosupervisadas sin diseño de contraste fonológico ni mediación adulta pueden fracasar en mejorar la precisión del habla o reforzar producciones incorrectas (Strömbergsson et al., 2025).

Desde la perspectiva de la Interacción Niño-Computador (CCI), una revisión de alcance PRISMA-ScR sobre 103 estudios identificó nueve dimensiones esenciales de calidad agrupadas en adecuación niño-interfaz, diseño pedagógico, mediación relacional y gobernanza ética (Liu et al., 2026), coincidiendo con revisiones de *mHealth* pediátrico que reportan la necesidad de apoyo adulto en el 64 % de las intervenciones colaborativas (Pardal et al., 2026). Por ello, antes de abordar el despliegue productivo de un sistema completo, resulta indispensable diseñar y validar un prototipo de alta fidelidad centrado en las pantallas, las metáforas de interacción y la usabilidad pediátrica. En consecuencia, el objetivo general de este estudio es diseñar y estructurar la evaluación de usabilidad de un prototipo interactivo fono-lúdico (*Bosque Sonoro*) bajo la metodología *Design Thinking*, orientado a apoyar la articulación fonética en estudiantes preescolares (3 a 5 años) con audición funcional en Lima Metropolitana. Los objetivos específicos son: (1) definir los requerimientos de interacción pediátrica, curaduría fonética en la norma de Lima Metropolitana y accesibilidad para usuarios pre-lectores; (2) diseñar las pantallas del prototipo mediante metáforas tangibles, ergonomía motriz y separación asimétrica de roles; y (3) establecer un protocolo mixto de inspección heurística y evaluación de usabilidad adaptado al contexto preescolar y a mediadores adultos.

---

## **2. Materiales y métodos**

### 2.1. Enfoque y diseño de la investigación

La investigación se enmarca en un estudio de tipo aplicado y diseño tecnológico con alcance descriptivo-exploratorio, orientado a la concepción de interfaces y evaluación formativa de usabilidad sin pretensión de establecer eficacia clínica causal en esta etapa. Se adoptó la metodología **Design Thinking** en sus cinco fases iterativas —empatizar, definir, idear, prototipar y evaluar—, en convergencia con experiencias recientes de optimización de experiencia de usuario (UX) en programas gamificados de terapia del habla mediante marcos de diseño iterativo (Kim et al., 2026). Para la fase de evaluación del prototipo se plantea un diseño no experimental, transversal y de métodos mixtos, combinando métricas cuantitativas de desempeño e inspección con observación cualitativa de la interacción.

### 2.2. Fases de *Design Thinking* aplicadas al prototipo

La Figura 1 sintetiza el flujo metodológico seguido para traducir los hallazgos fonoaudiológicos y de CCI en las pantallas del prototipo *Bosque Sonoro*.

```
[Fase 1: Empatizar] ──▶ [Fase 2: Definir] ──▶ [Fase 3: Idear] ──▶ [Fase 4: Prototipar] ──▶ [Fase 5: Evaluar]
  Perfil preescolar       Requisitos duales      4 metáforas        13 vistas interactivas   Inspección Nielsen,
  Lima (3-5 años) y       Voice-First y          pedagógicas y      (entorno niño + portal   MARS, PSSUQ y escala
  brechas en apps         tokens WCAG 2.2        DDA no punitivo    adulto MathGate)         pictográfica infantil
        ▲                                                                                           │
        └─────────────────────────── Iteración y refinamiento de pantallas ─────────────────────────┘
```
*Figura 1.* Flujo metodológico de *Design Thinking* aplicado al diseño y evaluación del prototipo fono-lúdico *Bosque Sonoro*. Fuente: Elaboración propia.

1. **Empatizar:** Se caracterizó al usuario infantil preescolar (3 a 5 años) de Lima Metropolitana con audición funcional y dislalia funcional, identificando tres restricciones críticas: condición pre-lectora estricta, motricidad fina en maduración y baja tolerancia a la frustración. Paralelamente, se caracterizó al usuario adulto mediador (docente de inicial, padre de familia o fonoaudiólogo), considerando las barreras de tiempo y necesidad de seguimiento comprensible identificadas en la literatura local (Huertas Domínguez & Roque Palacios, 2023) y en evaluaciones realistas de telepráctica parental (Leafe et al., 2025).
2. **Definir:** Se delimitaron los requerimientos funcionales y de experiencia de usuario bajo un **Modelo Asimétrico Dual** (Tabla 1), estableciendo la erradicación total de texto instructivo en las pantallas infantiles (*Voice-First*), la pureza acústica sin vocal *schwa* en la norma culta de Lima Metropolitana, el límite de sesiones breves de 15 minutos recomendado por especialistas (Du et al., 2023) y la protección de datos de voz.

*Tabla 1.* Síntesis de brechas empíricas y criterios de diseño adoptados en el prototipo *Bosque Sonoro*.

| Brecha identificada en la literatura | Sustento empírico | Criterio de diseño aplicado al prototipo |
| :--- | :--- | :--- |
| Baja calidad clínica y errores de modelado acústico (*schwa*) | Solo 14 % de apps comerciales muestra beneficio terapéutico (Furlong et al., 2018) | Curaduría de estímulos puros en español limeño y progresión silábica-fonémica |
| Sobrecarga visual y menús complejos para pre-lectores | 40 % de preescolares presentó dificultades ante menús multinivel (Tasiouli et al., 2025) | Interfaz *Voice-First* sin texto, orientada por mascota animada (*Ava*) e iconos grandes |
| Frustración infantil ante errores repetidos o retroalimentación punitiva | 56 % de fallos mal calificados en ASR desmotiva sin guía (Strömbergsson et al., 2025) | Gamificación no punitiva con "Estrella por esfuerzo" y Ajuste Dinámico de Dificultad (DDA) |
| Necesidad de mediación adulta y prevención de salidas accidentales | 64 % de apps pediátricas requiere apoyo adulto (Pardal et al., 2026) | Portal adulto independiente protegido por compuerta aritmética (*MathGate*) |

3. **Idear:** Se conceptualizaron las dinámicas interactivas transformando ejercicios de praxias y juegos verbales en cuatro metáforas de interfaz (visual, funcional, organizacional y de interacción) articuladas con los minijuegos de carrera de fonemas, bingo sonoro y pares mínimos (Mora Espinoza et al., 2024; Saeedi et al., 2024), además de la representación sagital 2D de movimientos labio-linguales y la gamificación adaptativa para sostener la atención ejecutiva (Eng et al., 2024).
4. **Prototipar:** Se elaboró el prototipo interactivo de alta fidelidad en orientación horizontal (*Landscape* 16:9) optimizada para tabletas de 10 a 12 pulgadas, estructurando 13 vistas que cubren el flujo infantil y el panel del mediador adulto, junto con un modo de alto contraste para accesibilidad visual.
5. **Evaluar:** Se diseñó la estrategia de evaluación formativa en dos capas: inspección técnica interna previa (heurísticas, accesibilidad y pureza fonoacústica) y prueba piloto formativa con participantes de Lima Metropolitana conforme a ISO 9241-11 (eficacia, eficiencia y satisfacción).

### 2.3. Población objetivo y muestreo piloto

La población objetivo está conformada por estudiantes de nivel inicial de **3 a 5 años de Lima Metropolitana** con audición funcional y dificultades de articulación fonética, junto con sus mediadores adultos (docentes de educación inicial, padres de familia o tutores). Para la evaluación formativa del prototipo se contempla un muestreo no probabilístico por conveniencia acorde con estudios de usabilidad temprana: una inspección heurística cruzada realizada por cuatro evaluadores del equipo de diseño —suficiente para detectar entre el 75 % y 85 % de los problemas graves de interfaz antes de exponer a menores— seguida de una prueba piloto con 4 a 5 díadas niño-mediador en Lima Metropolitana.

### 2.4. Instrumentos de evaluación de usabilidad y accesibilidad

Se triangulan instrumentos validados en ingeniería de usabilidad e informática fonoaudiológica (Tabla 2): (a) las 10 heurísticas de Nielsen con escala de severidad de 0 a 4, siguiendo su aplicación en juegos serios pediátricos del habla donde la prevención de errores resultó crítica (Saeedi et al., 2024); (b) la escala *Mobile Application Rating Scale* (MARS) en sus dimensiones de compromiso, funcionalidad, estética y calidad de información (Furlong et al., 2018); (c) el cuestionario *Post-Study System Usability Questionnaire* (PSSUQ) y una lista de verificación WCAG 2.2 para mediadores adultos; y (d) una ficha de observación estructurada acompañada de una escala pictográfica de 3 caritas sonrientes (*Smileyometer* adaptado) para capturar la satisfacción infantil sin exigir lectura, validada en estudios recientes de usabilidad preescolar con alta consistencia interna ($\alpha = 0.82$) (Tasiouli et al., 2025).

*Tabla 2.* Matriz de instrumentos, dimensiones evaluadas e indicadores del protocolo formativo.

| Instrumento | Perfil evaluador | Dimensiones / Variables | Indicadores clave |
| :--- | :--- | :--- | :--- |
| Heurísticas de Nielsen (0–4) | Equipo técnico / evaluadores | Visibilidad, prevención de errores, control y consistencia | Severidad promedio ≤ 1.50; prevención de errores < 1.0 |
| Escala MARS (1–5) | Evaluadores / docentes | Compromiso, funcionalidad, estética e información | Puntaje global ≥ 4.20 / 5.00 |
| Cuestionario PSSUQ (1–7) | Mediadores adultos | Utilidad del sistema, calidad de información e interfaz | Puntaje global y subescalas ≥ 5.50 / 7.00 |
| Ficha de observación y escala pictográfica | Niños preescolares (3–5 años) | Eficacia, eficiencia, intervenciones de ayuda y disfrute | Tasa de completitud (%), tiempo de tarea, toques erróneos y nivel de agrado |

### 2.5. Procedimiento de evaluación y consideraciones éticas

Las sesiones piloto se estructuran en bloques de 12 a 15 minutos por niño en presencia de su padre, madre o docente, ejecutando tres tareas estandarizadas sobre las pantallas del prototipo: (1) navegación autónoma en el menú y realización de un ejercicio fono-lúdico guiado por la mascota; (2) respuesta ante el andamiaje de rescate (animación de praxia y refuerzo por esfuerzo); y (3) acceso del adulto al portal mediante la compuerta cognitiva *MathGate* para revisar el registro de sesión. Los datos cuantitativos se procesarán mediante estadística descriptiva (frecuencias, porcentajes, medias y tiempos) y los hallazgos cualitativos mediante categorización temática de incidentes de navegación. Toda participación infantil requiere consentimiento informado escrito de los padres o tutores, asentimiento verbal adaptado al menor, anonimización alfanumérica de registros y el resguardo ético de que el prototipo constituye un apoyo educativo lúdico y no reemplaza la evaluación ni terapia fonoaudiológica profesional.

---

## **3. Resultados**

### 3.1. Arquitectura asimétrica dual y pantallas del prototipo

Como producto principal de las fases de ideación y prototipado del *Design Thinking*, se consolidó la arquitectura de navegación de **13 vistas interactivas** organizadas en dos entornos estrictamente separados (Figura 2): un espacio inmersivo infantil orientado al juego sin texto y un entorno analítico adulto protegido por una compuerta aritmética (*MathGate*), respondiendo a la recomendación de delimitar claramente los controles de gestión para evitar salidas accidentales (Du et al., 2023; Liu et al., 2026).

```
┌───────────────────────────────────────────────────────────────────────────────────┐
│                         PROTOTIPO "BOSQUE SONORO" (16:9)                          │
├─────────────────────────────────────────┬─────────────────────────────────────────┤
│     ENTORNO INFANTIL (Voice-First)      │     PORTAL ADULTO (Protegido MathGate)  │
│  01. Menú principal: Tren de vagones    │  08. Compuerta cognitiva MathGate       │
│  02. Ejercicio fonético (3 zonas)       │  09. Calibración fonoaudiológica        │
│  03. Minijuego: Carrera fónica en río   │  10. Curva de evolución de PSF          │
│  04. Minijuego: Bingo sonoro táctil 2x2 │  11. Bóveda de muestras de audio        │
│  05. Discriminación: Pares mínimos      │  12. Modo alto contraste (CVI)          │
│  06. Espejo mágico: Praxia 2D sagital   │  13. Matriz de trazabilidad de diseño   │
│  07. Cueva del avatar y esfuerzo        │                                         │
└─────────────────────────────────────────┴─────────────────────────────────────────┘
```
*Figura 2.* Arquitectura asimétrica dual y mapa de las 13 vistas del prototipo *Bosque Sonoro*. Fuente: Elaboración propia.

`[Insertar Figura 3 aquí]`

*Figura 3.* Panel compuesto de las pantallas del entorno infantil *Voice-First* (vistas 01 a 07): (a) Menú principal Tren de Vagones; (b) Ejercicio fonético de tres zonas; (c) Minijuego Carrera fónica; (d) Bingo sonoro táctil 2×2; (e) Pares mínimos; (f) Espejo mágico con praxia 2D sagital; y (g) Cueva del avatar y recompensa por esfuerzo. Fuente: Elaboración propia (mín. 300 dpi, JPEG/TIFF).

`[Insertar Figura 4 aquí]`

*Figura 4.* Panel compuesto de las pantallas del portal adulto y accesibilidad (vistas 08 a 13): (a) Compuerta cognitiva *MathGate*; (b) Calibración fonoaudiológica; (c) Curva de evolución de PSF; (d) Bóveda de muestras de audio; (e) Modo de alto contraste CVI; y (f) Matriz de trazabilidad de diseño. Fuente: Elaboración propia (mín. 300 dpi, JPEG/TIFF).

### 3.2. Operacionalización de metáforas pediátricas y ergonomía de pantallas

Para superar la barrera pre-lectora y las restricciones de motricidad fina entre los 3 y 5 años, el diseño de las pantallas infantilizadas integró cuatro metáforas de interfaz con parámetros ergonómicos explícitos (Tabla 3). Las instrucciones habladas son guiadas por la mascota animada (*Ava*, una abeja) mediante vocabulario concreto infantil libre de jerga clínica, mientras que los estímulos sonoros evitan la inserción de vocales parásitas y se ajustan a la variedad limeña del español.

*Tabla 3.* Operacionalización de metáforas de interfaz y tokens ergonómicos en el prototipo.

| Dimensión / Metáfora | Manifestación en pantalla | Regla ergonómica / de accesibilidad |
| :--- | :--- | :--- |
| Metáfora visual (*El Bosque Sonoro*) | Escenario natural sereno, paleta armónica y modo de alto contraste CVI | Contraste cromático WCAG 2.2 AA/AAA; ausencia total de anuncios o distractores |
| Metáfora organizacional (*Tren de Vagones*) | Progresión secuencial de niveles (sonido, sílaba, palabra, rima) en vagones | Navegación plana sin menús desplegables ni texto instructivo |
| Metáfora funcional (*Espejo Mágico* y *Carrera*) | Simulación sagital 2D de lengua/labios y avance lúdico por fonación | Retroalimentación auditivo-visual contingente y rescate al tercer intento |
| Metáfora de interacción (*Tocar y Hablar*) | Pulsador central de fonación y tarjetas pictográficas de Bingo 2×2 | Blancos táctiles de 64–76 px (pulsador 80–100 px; mínimo ≥ 48 dp), separación ≥ 16 px y margen palmar de 24–32 px |

### 3.3. Resultados de la evaluación formativa en campo

[Por completar: una vez ejecutadas la Fase 1 de inspección heurística interna y las sesiones piloto con díadas niño-mediador en Lima Metropolitana, se incorporarán aquí las tablas y gráficos de severidad heurística (Nielsen), puntajes MARS y PSSUQ, tasas de completitud de tareas, tiempos de ejecución, errores táctiles y resultados de la escala pictográfica infantil.]

---

## **4. Discusión**

El diseño del prototipo *Bosque Sonoro* responde a una doble exigencia documentada en la literatura reciente: la necesidad de ofrecer apoyo fono-lúdico accesible en contextos urbanos como Lima Metropolitana (Albarracín et al., 2013; Huertas Domínguez & Roque Palacios, 2023) y la urgencia de superar las deficiencias de usabilidad que invalidan a la mayoría de aplicaciones infantiles comerciales (Furlong et al., 2018; Liu et al., 2026). Al centrar el alcance en la concepción de pantallas, metáforas y evaluación formativa mediante *Design Thinking*, el trabajo adopta una ruta metodológica equivalente a la validada en programas gamificados de rehabilitación del habla bajo el marco del Doble Diamante, donde la identificación temprana de fricciones de navegación y retroalimentación permitió elevar sustancialmente la satisfacción de padres y especialistas (Kim et al., 2026).

Una decisión estructural clave del prototipo es la erradicación total de texto instructivo en el entorno infantil (*Voice-First*) acompañada de blancos táctiles colosales y márgenes de resguardo palmar. Esta decisión encuentra respaldo empírico directo en evaluaciones recientes con preescolares de 4 a 6 años, donde el 40 % experimentó dificultades frente a menús multinivel o sobrecarga visual y requirió andamiaje auditivo y botones amplios para mantener un alto disfrute (Tasiouli et al., 2025). Asimismo, la incorporación de un portal adulto separado mediante *MathGate* atiende la evidencia de revisiones pediátricas que confirman que el 64 % de las intervenciones móviles infantiles requiere mediación activa de padres o docentes (Pardal et al., 2026), permitiendo que los tutores se perciban como un eslabón articulado del proceso de acompañamiento (Leafe et al., 2025) sin que el menor abandone accidentalmente la actividad lúdica.

De igual manera, el mecanismo de rescate al tercer intento mediante modelado sagital 2D y la "Estrella por esfuerzo" abordan uno de los riesgos más críticos señalados en el entrenamiento digital del habla infantil: la frustración derivada de fallos repetidos o de retroalimentaciones automatizadas mal calibradas, como ocurrió en evaluaciones experimentales donde la ausencia de acompañamiento y los errores de calificación del reconocimiento de voz impidieron mejoras significativas (Strömbergsson et al., 2025). Al priorizar el refuerzo no punitivo y la progresión gradual de conciencia fonológica desde la sílaba hasta el fonema (Arancibia et al., 2012; Núñez Delgado & Santamarina Sancho, 2014), las pantallas del prototipo buscan sostener la motivación intrínseca y preparar la transición hacia la validación tecnológica.

### 4.1. Limitaciones

El presente trabajo presenta tres limitaciones principales que delimitan el alcance de sus aportes. En primer lugar, la investigación se circunscribe al diseño del prototipo interactivo, sus pantallas y su protocolo de evaluación formativa, por lo que no reporta todavía mediciones de eficacia clínica longitudinal sobre la reducción de PSF en niños de Lima Metropolitana. En segundo lugar, el tamaño muestral previsto para el pilotaje formativo (4 a 5 díadas mediante muestreo por conveniencia) resulta adecuado para detectar problemas críticos de usabilidad, pero impide generalizar los hallazgos a toda la población preescolar capitalina. En tercer lugar, la inspección heurística preliminar recae en evaluadores del equipo de diseño y mediadores educativos, quedando pendiente la auditoría formal por fonoaudiólogos clínicos externos en una fase posterior.

---

## **5. Conclusiones**

El proceso iterativo de *Design Thinking* permitió estructurar un prototipo fono-lúdico de alta fidelidad (*Bosque Sonoro*) alineado con las necesidades comunicativas, motrices y cognitivas de estudiantes preescolares de 3 a 5 años con audición funcional en Lima Metropolitana. En correspondencia con los objetivos planteados, se logró: (1) formalizar los requerimientos de curaduría fonética en español limeño y accesibilidad pre-lectora; (2) materializar una arquitectura asimétrica dual de 13 vistas gobernada por cuatro metáforas pedagógicas, ergonomía táctil infantil, gamificación no punitiva y protección parental mediante *MathGate*; y (3) definir un protocolo mixto y ético de evaluación de usabilidad que triangula heurísticas de Nielsen, escalas MARS y PSSUQ, observación directa y escala pictográfica infantil.

Como contribución principal, este trabajo ofrece un marco de diseño de pantallas centrado en el niño que integra la evidencia fonoaudiológica hispanohablante con estándares internacionales de calidad en Interacción Niño-Computador. Como líneas futuras de investigación, se proyecta ejecutar la prueba piloto formativa en instituciones de educación inicial de Lima Metropolitana, incorporar el refinamiento iterativo de las vistas a partir de los incidentes detectados y, posteriormente, desarrollar estudios cuasiexperimentales pre/post con el test TEPROSIF-R adaptado para evaluar el impacto clínico en la articulación fonética.

---

## **6. Agradecimientos**

Los autores agradecen a la Facultad de Ingeniería de Sistemas e Informática de la Universidad Nacional Mayor de San Marcos por el respaldo académico en el marco de la asignatura de Interacción Humano-Computador. [Completar o ajustar según corresponda.]

---

## **7. Referencias bibliográficas**

Abdoulqadir, C., & Loizides, F. (2025). Interaction, artificial intelligence, and motivation in children's speech learning and rehabilitation through digital games: A systematic literature review. *Information*, *16*(7), Artículo 599. https://doi.org/10.3390/info16070599

Albarracín, É., Carranza, P., & Meléndez, E. (2013). Adaptación psicométrica del test para evaluar procesos de simplificación fonológica (Teprosif-R). *Persona*, (16), 73–91. https://doi.org/10.26439/persona2013.n016.3

Arancibia, B., Bizama, M., & Sáez, K. (2012). Aplicación de un programa de estimulación de la conciencia fonológica en preescolares de nivel transición 2 y alumnos de primer año básico pertenecientes a escuelas vulnerables de la Provincia de Concepción, Chile. *Revista Signos. Estudios de Lingüística*, *45*(80), 236–256. https://doi.org/10.4067/S0718-09342012000300001

Condori Larico, Y. M. (2022). *Aplicación de juegos verbales para desarrollar la expresión oral en niños y niñas de la Institución Educativa Huayruruni 1049, 2021* [Tesis de licenciatura, Universidad José Carlos Mariátegui].

Du, Y., Lubniewski, K., Price, L., Breslin, G., Thomson, P., Jinadasa, N., & Soni, N. (2023). “They can’t believe they’re a tiger”: Insights from pediatric speech-language pathologist mobile app users and app designers. *International Journal of Language & Communication Disorders*, *58*(5), 1717–1737. https://doi.org/10.1111/1460-6984.12898

Eng, C. M., Siew, C. S. Q., & Fisher, A. V. (2024). Incorporating evidence-based gamification and machine learning to assess preschool executive function: A feasibility study. *Brain Sciences*, *14*(5), Artículo 451. https://doi.org/10.3390/brainsci14050451

Furlong, L. M., Morris, M. E., Serry, T. A., & Erickson, S. (2018). Mobile apps for treatment of speech disorders in children: An evidence-based analysis of quality and efficacy. *PLOS ONE*, *13*(8), Artículo e0201513. https://doi.org/10.1371/journal.pone.0201513

Huertas Domínguez, K., & Roque Palacios, J. A. (2023). *Conocimiento sobre el desarrollo y dificultades fonológicas en docentes del nivel inicial de instituciones educativas privadas de Piura y Lima Metropolitana* [Tesis de maestría, Pontificia Universidad Católica del Perú]. Repositorio Digital PUCP. https://tesis.pucp.edu.pe/repositorio/handle/20.500.12404/26508

Kim, S., Kwon, E., Yu, J., Choi, Y., Ko, M.-H., Jo, Y.-J., Kim, H.-G., & You, H. (2026). User experience enhancement of a gamified speech therapy program using the Double Diamond design framework. *Applied Sciences*, *16*(2), Artículo 826. https://doi.org/10.3390/app16020826

Leafe, N., Pagnamenta, E., Taggart, L., Donnelly, M., Hassiotis, A., & Titterington, J. (2025). 'To know that you are a link in the chain': A realist evaluation to explore how digital, intensive, parent‐implemented interventions work for children with speech sound disorder, why, and for whom. *International Journal of Language & Communication Disorders*, *60*(3), Artículo e70049. https://doi.org/10.1111/1460-6984.70049

Liu, W., Chen, X., & Abdul Razak, R. (2026). Child–computer interaction quality criteria for preschool educational applications: A PRISMA-ScR-informed scoping review. *Computers*, *15*(8), Artículo 485. https://doi.org/10.3390/computers15080485

Mora Espinoza, L. M., Mora Espinoza, C. de los Á., Quintero Espinoza, C. V., Villon Gonzabay, W. O., & Yagual Montoya, V. V. (2024). Programa lúdico fonológico para mejorar la dislalia funcional en niños de educación inicial. *Universidad, Ciencia y Tecnología*, *28*(Especial), 259–267. https://doi.org/10.47460/uct.v28iSpecial.819

Núñez Delgado, M.ª P., & Santamarina Sancho, M. (2014). Prerrequisitos para el proceso de aprendizaje de la lectura y la escritura: conciencia fonológica y destrezas orales de la lengua. *Lengua y Habla*, (18), 72–92. https://www.redalyc.org/pdf/5119/511951374006.pdf

Pardal, S., O'Hagan, R., Abaya-Kotey, E., Schnittker, J. A., & Glista, D. (2026). Child-focused mHealth apps used in collaborative, real-world interventions: A scoping review. *Digital Health*, *12*, Artículo 20552076261490207. https://doi.org/10.1177/20552076261490207

Peña, M., Vásquez-Venegas, C., Cortés, P., Pittaluga, E., Herrera, M., Pino, E. J., Escobar, R. G., Dehaene-Lambertz, G., & Guevara, P. (2024). A brief tablet-based intervention benefits linguistic and communicative abilities in toddlers and preschoolers. *npj Science of Learning*, *9*(1), Artículo 38. https://doi.org/10.1038/s41539-024-00249-3

Pucuhuaranga Espinoza, T. N. (2016). Juegos verbales en el desarrollo de la articulación verbal de niños y niñas de cinco años de edad. *Horizonte de la Ciencia*, *6*(11), 191–204. https://www.redalyc.org/articulo.oa?id=570960869017

Saeedi, S., Ghazisaeedi, M., Ramezanghorbani, N., Seifpanahi, M.-S., & Bouraghi, H. (2024). Design and evaluation of a serious video game to treat preschool children with speech sound disorders. *Scientific Reports*, *14*(1), Artículo 17299. https://doi.org/10.1038/s41598-024-68119-x

Strömbergsson, S., Getman, Y., Phan, N., Al-Ghezi, R., & Ylinen, S. (2025). Self-supervised app-based speech training for children with speech sound disorder—A single-case experimental design study. *International Journal of Language & Communication Disorders*, *60*(1), Artículo e70163. https://doi.org/10.1111/1460-6984.70163

Susanibar, F., Huamaní, O., & Dioses, A. (2013). Adquisición fonética-fonológica. *Revista Digital EOS Perú*, *1*(1), 22–36. https://eosperu.net/revista/wp-content/uploads/2015/10/revista-05.pdf

Tasiouli, G., Konstantakis, M., & Heliades, G. (2025). Exploring the usability and interaction experience of the Artsteps virtual exhibition platform by preschool children. *Electronics*, *14*(13), Artículo 2690. https://doi.org/10.3390/electronics14132690
