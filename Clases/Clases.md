---
sticker: emoji//1f4da
color: var(--mk-color-blue)
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - moc
curso: "[[Interacción Humano Computador]]"
---

# 📚 Clases de Interacción Humano-Computador (IHC)

> Repositorio estructurado de **temas, metodologías, técnicas y herramientas de desarrollo** abordados en cada sesión de la asignatura, articulado con el proyecto [[Proyecto/Proyecto|Bosque Sonoro]].

---

## 🗂️ Índice de Sesiones

| Sesión | Tema Principal | Metodologías Clave | Técnicas Principales | Herramientas / Tecnologías | Documento |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **01** | Introducción a la IHC | Diseño Centrado en el Usuario (DCU), Enfoque iterativo y empírico | Análisis sistémico (Usuario–Tarea–Interfaz–Contexto), definición de métricas de usabilidad | Python, Flutter, Rasa/NLP, OpenCV/YOLOv8, Speech-to-Text, Unity/AR, Eye Tracking *(dominios de aplicación)* | [[Sesión 01 - Introducción a la IHC\|Sesión 01]] |
| **02** | Identificación del Usuario y DCU | DCU (4 fases), Diseño Participativo, Centrado en la Actividad, UX, Inclusivo, Universal, Emocional, Persuasivo, Sensible al Contexto | Perfilado de usuarios (9 dimensiones), clasificación (primarios/secundarios/terciarios), prototipado temprano, evaluación iterativa | Herramientas de prototipado UI, guías de entrevistas y observación, presentaciones | [[Sesión 02 - Identificación del Usuario y Diseño Centrado en el Usuario\|Sesión 02]] |
| **03** | Análisis de Tareas en IHC | Metodología General de Análisis de Tareas (5 etapas) integrada al DCU | Observación directa, entrevistas/cuestionarios, grabación de sesiones, talleres, descomposición de tareas, HTA, diagramas de flujo, mapas de interacción | Diagramas de flujo, árboles HTA, tablas de pasos/decisiones, software de grabación de sesiones, wireframes | [[Sesión 03 - Análisis de Tareas en IHC\|Sesión 03]] |
| **04** | Prototipado de Interfaces, MVP y Metodologías UX | UCD, Design Thinking, Lean UX, MPIu+a, Scrum, Doble Diamante, Niveles 0–5 (Boceto a MVP) | Sketching, wireframes, maquetas de papel, storyboards, heurísticas, testeo observacional (5–10 usuarios), patrón MVVM | Balsamiq, Wireframe.cc, Figma, Adobe XD, InVision, Marvel, Proto.io, Justinmind, Uizard, Sketch, Axure; Flutter, React Native, Jetpack Compose, Firebase/SQLite | [[Sesión 04 - Prototipado de Interfaces, MVP y Metodologías UX\|Sesión 04]] |
| **05** | Factores Humanos en el Diseño de Interfaces | Diseño centrado en factores humanos y ergonomía cognitiva, accesibilidad universal multimodal | Reducción de carga en memoria de corto plazo, alineación con modelos mentales, diseño cromático funcional (tono/saturación/luminosidad), 6 principios visuales | Tokens y paletas accesibles (daltonismo/contraste), grillas y jerarquías tipográficas, feedback multimodal (visión, oído, tacto) | [[Sesión 05 - Factores Humanos en el Diseño de Interfaces de Usuario\|Sesión 05]] |
| **06** | Metáforas de Interfaz | Ruta de diseño con metáforas en 6 pasos (usuario/tarea ➔ tipo ➔ justificación ➔ flujo ➔ alta fidelidad ➔ validación) | Mapeo referente–función, matriz comparativa (Visual, Funcional, Organizacional, Interacción), checklist de 7 criterios, manipulación directa | Figma (prototipado de alta fidelidad), componentes UI (Kanban, swipe cards, zoom multitáctil, visores 3D, pestañas, dashboards) | [[Sesión 06 - Metáforas de Interfaz\|Sesión 06]] |
| **07** | Principios, Directrices, Estándares y Guías de Estilo | Diseño basado en evidencia y trazabilidad normativa, ciclo de rediseño justificado | Matriz de decisiones justificadas, auditoría de los 24 principios de Mandel (3 Reglas), pruebas de contraste/teclado, prueba cruzada | Design Systems y Design Tokens, Material Design 3, Apple HIG, ISO 9241 (11/110/210), WCAG 2.2 | [[Sesión 07 - Principios, Directrices, Estándares y Guías de Estilo\|Sesión 07]] |
| **09** | Evaluación de Interfaces: Errores, Ayuda y Métodos | Selección de método según pregunta (Inspección heurística, Recorrido cognitivo, Prueba con usuarios, Revisión accesible) | Clasificación deslices/equivocaciones, 4 preguntas de recorrido cognitivo, *think-aloud*, escala de severidad de Nielsen (0–4), tasa de éxito | Patrones GOV.UK (*Error message*, *Error summary*), fichas de hallazgos, listas WCAG 2.2 (3.3.1–3.3.3, 3.2.6) | [[Sesión 09 - Evaluación de Interfaces - Errores, Ayuda y Métodos\|Sesión 09]] |
| **11** | Pruebas de Usabilidad y Accesibilidad | Evaluación sistemática en Design Thinking (Testear) y Scrum (MVP); Inspección, Indagación y métodos complementarios | *Think Aloud*, *Shadowing*, pruebas con personas con discapacidad, SUS, UEQ, NASA-TLX, NPS, Test A/B, Eye Tracking/Heatmaps, radar charts | WAVE, axe DevTools, Google Lighthouse, TalkBack, VoiceOver, NVDA, JAWS, OBS Studio, Zoom/Teams | [[Sesión 11 - Pruebas de Usabilidad y Accesibilidad\|Sesión 11]] |
| **13** | Internacionalización (`i18n`) y Localización (`l10n`) | Arquitectura desacoplada `i18n`/`l10n`/`g11n`, diseño flexible para expansión de texto | Manejo bidireccional LTR/RTL (`lang`/`dir`), adaptación de 6 elementos UI, formatos por `locale` (`es-PE`, `en-US`, `de-DE`, `ar-SA`) | Unicode, UTF-8 / UTF-16, atributos HTML `lang`/`dir`, APIs nativas de formato por `locale` | [[Sesión 13 - Internacionalización y Localización de Interfaces\|Sesión 13]] |

---

## 🧭 Mapa Consolidado de Conocimiento

### 🔬 Metodologías
- **Diseño Centrado en el Usuario (DCU / UCD):** Comprender ➔ Prototipar ➔ Evaluar iterativamente ➔ Rediseñar con evidencia (Maguire, 2001; Gould & Lewis, 1985).
- **Enfoques Complementarios:** Diseño Participativo, Diseño Centrado en la Actividad, Diseño UX, Diseño Inclusivo, Diseño Universal (POUR), Diseño Emocional, Diseño Persuasivo, Diseño Sensible al Contexto.
- **Metodología de Análisis de Tareas (5 etapas):** Objetivo ➔ Usuario y Contexto ➔ Recolección ➔ Descomposición ➔ Representación.
- **Metodologías UX y Ágiles (Sesión 04):** Design Thinking (5 etapas), Lean UX, MPIu+a, Doble Diamante, integración Design Thinking + Scrum con trazabilidad documental y escala de madurez Niveles 0–5 (Boceto ➔ MVP validado).
- **Ergonomía Cognitiva y Metáforas (Sesiones 05–06):** Factores humanos (percepción, memoria, modelos mentales) y ruta de diseño con metáforas en 6 pasos.
- **Estándares, Guías y Evaluación (Sesiones 07, 09, 11):** Trazabilidad con las 3 Reglas de Theo Mandel (24 principios), ISO 9241 (11/110/171/210), WCAG 2.1/2.2, métodos de inspección (heurística, recorrido cognitivo), indagación (*user testing*, SUS/NASA-TLX/UEQ) y pruebas con personas con discapacidad.
- **Internacionalización y Localización (Sesión 13):** Separación `i18n` / `l10n` / `g11n` con arquitectura desacoplada y diseño adaptable.

### 🛠️ Técnicas
- **Investigación y Recolección:** Observación directa, entrevistas y cuestionarios, grabación de sesiones, talleres con usuarios, perfilado en 9 características, testeo observacional (5–10 usuarios), *Think Aloud*, *Shadowing*.
- **Modelado y Prototipado:** Descomposición de tareas/subtareas, **HTA**, diagramas de flujo, tablas de pasos y decisiones, mapas de interacción, escenarios narrativos, *sketching*, *wireframes*, maquetas de papel, *storyboards*, *mockups* y prototipos interactivos.
- **Diseño Visual, Cognitivo, Metafórico e i18n:** 6 principios visuales (jerarquía, alineación, contraste, proximidad, repetición, equilibrio), diseño cromático accesible (tono, saturación, luminosidad + redundancia), mapeo de los 4 tipos de metáforas, checklist de 7 criterios, **24 principios de Mandel**, prevención/recuperación de deslices y equivocaciones, diseño flexible para expansión de texto y soporte bidireccional LTR/RTL.
- **Evaluación y Arquitectura:** Medición empírica (**Eficacia, Eficiencia, Satisfacción**), escala de severidad de Nielsen (0–4), recorrido cognitivo (4 preguntas), Test A/B, Eye Tracking/Heatmaps, SUS/NASA-TLX/UEQ/NPS, radar charts, patrón arquitectónico **MVVM** (`views`).

### 💻 Herramientas de Diseño, Evaluación y Desarrollo
- **Baja Fidelidad:** Papel y lápiz, Balsamiq, Wireframe.cc.
- **Alta Fidelidad, Design Systems y Guías:** Figma, Adobe XD, InVision, Marvel, Proto.io, Justinmind, Uizard, Sketch, Axure; Material Design 3, Apple HIG, GOV.UK Design System, Design Tokens.
- **Evaluación y Accesibilidad:** WAVE, axe DevTools, Google Lighthouse, TalkBack, VoiceOver, NVDA, JAWS, OBS Studio, Zoom/Teams.
- **Desarrollo Móvil, Web e i18n:** Flutter (Dart, `flutter_local_notifications`, `Provider`/`setState`, `SharedPreferences`/`SQLite`), React Native (JS/TS), Jetpack Compose (Kotlin `@Composable`), Firebase/SQL, Unicode/UTF-8, APIs de `locale`.

---

## 📝 Plantilla para Futuras Clases

Al agregar una nueva sesión (`Sesión XX - Título.md`), mantener la siguiente estructura:
1. **Temas de la Clase** (Agenda y desarrollo conceptual)
2. **Metodologías**
3. **Técnicas**
4. **Herramientas de Desarrollo y Diseño**
5. **Actividades o Casos Prácticos**
6. **Referencias Bibliográficas**
