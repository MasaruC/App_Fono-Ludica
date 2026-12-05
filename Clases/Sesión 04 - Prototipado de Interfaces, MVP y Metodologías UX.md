---
sticker: emoji//1f5a5
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - sesion-04
curso: "[[Interacción Humano Computador]]"
sesion: 4
tema: Prototipado de Interfaces, MVP y Metodologías UX/Ágiles
estado: completo
---

# 📘 Sesión 04: Prototipado de Interfaces, MVP y Metodologías UX

> **Eje temático:** Prototipado de interfaces como el corazón del Diseño Centrado en el Usuario (UCD), niveles de desarrollo hacia un Producto Mínimo Viable (MVP), metodologías de análisis UX/usabilidad y tecnologías móviles modernas.

---

## 1. 🎯 Temas de la Clase

### 1.1 ¿Qué es el Prototipado UX?
- **Réplica inicial:** Versión funcional o simulada que representa apariencia y comportamiento sin requerir código completo.
- **Validación temprana:** Permite validar ideas, funcionalidades e interacciones antes de invertir en desarrollo completo.
- **Minimiza riesgos:** Testea hipótesis reduciendo significativamente riesgos financieros y costos de reprocesamiento.
- **Ciclo iterativo UCD:** Prototipado ➔ Prueba con usuarios ➔ Evaluación ➔ Refinamiento.

### 1.2 Diferenciación de Artefactos de Diseño
- **Wireframes:** Esquemas básicos y funcionales enfocados en *layout* y navegación, sin detalles visuales.
- **Mockups:** Representaciones visuales de alta fidelidad (colores, tipografías, imágenes), **no interactivos**.
- **Prototipos:** Modelos funcionales que simulan navegación e interacción entre pantallas antes de la programación final.
- **Prototipo vs. MVP:** Aunque ambos se usan en desarrollo web/móvil, el prototipo valida ideas/interacción sin necesidad de backend real, mientras el MVP es una versión básica funcional lanzada para obtener feedback real de mercado.

### 1.3 Clasificación según Nivel de Fidelidad
- **Baja Fidelidad:** Rápidos y económicos (papel, lápiz, esquemas básicos). Ideales para exploración temprana y colaboración. *Desventaja:* detalle limitado, interpretación subjetiva y difícil comunicación a no técnicos.
- **Alta Fidelidad:** Detallados, realistas e interactivos. Evalúan usabilidad y UX en etapas avanzadas. *Desventaja:* mayor tiempo/recursos, menor flexibilidad a cambios radicales y riesgo de falsa sensación de completitud.

### 1.4 Escala de Niveles de Desarrollo: Del Boceto al MVP (Niveles 0–5)
| Nivel | Nombre | Objetivo y Alcance | Fidelidad / Estado |
| :---: | :--- | :--- | :--- |
| **0–1** | **Boceto / Wireframe** | Mostrar idea básica, estructura y navegación sin funcionalidad. | Baja fidelidad |
| **2** | **Prototipo Interactivo** | Simular experiencia de usuario (clics entre pantallas) sin backend ni guardado real. | Alta fidelidad sin lógica funcional |
| **3** | **Prototipo Funcional Parcial** | Probar una funcionalidad clave con código básico (ej. login simulado, guardado local). | Zona intermedia |
| **4** | **MVP Técnico** | Versión básica funcional con registro, BD real (Firebase/SQL) y publicación cerrada (beta testers). | MVP inicial |
| **5** | **MVP con Valor Validado** | Publicado en App Store, Play Store o web para medir uso real, errores y satisfacción. | Base para producto final |

### 1.5 Principios y Buenas Prácticas de Diseño Móvil (GUI y UX)
- **Principios en entornos móviles:** Adaptabilidad (*responsive design*), Simplicidad (minimizar carga cognitiva), Consistencia, Accesibilidad y **Optimización para el tacto** (tamaño adecuado para dedos y márgenes de error).
- **Buenas prácticas GUI:** Jerarquía visual clara, Legibilidad (tipografía y contraste), Retroalimentación inmediata, Minimización de entradas del usuario (autocompletado, opciones predefinidas) y Consistencia gráfica.
- **Buenas prácticas UX:** Facilidad de aprendizaje, Reducir número de pasos, Anticipar errores (validación en tiempo real y mensajes constructivos), Personalización y Feedback continuo con usuarios reales.

---

## 2. 🔬 Metodologías
- **Diseño Centrado en el Usuario (UCD):** Empatía, investigación exhaustiva y alternancia continua prototipado–testeo.
- **Design Thinking (5 etapas):** Empatizar ➔ Definir (Problem Statement / POV) ➔ Idear (pensamiento divergente luego convergente) ➔ Prototipar ➔ Testear (planificar, seleccionar 5–10 usuarios, observar sin intervenir, recoger feedback cualitativo/cuantitativo, analizar, iterar).
- **Integración Design Thinking + Scrum:** Combinación de descubrimiento centrado en el usuario con ciclos ágiles (*sprints*) y pruebas de usabilidad continuas hasta el producto terminado, manteniendo **trazabilidad documental** entre etapas.
- **Metodología UX:** Investigación de usuarios, diseño de interacción/visual, arquitectura de información, pruebas de usabilidad y accesibilidad.
- **Lean UX:** Adaptación de Lean Startup al diseño UX (Idea ➔ Construcción ➔ Producto ➔ Medición ➔ Datos ➔ Aprendizaje), minimizando desperdicio.
- **MPIu+a (Modelo de Proceso de Ingeniería de la Usabilidad y la Accesibilidad):** Fases: Análisis de Requisitos ➔ Diseño ➔ Prototipado ➔ Evaluación ➔ Implementación ➔ Lanzamiento.
- **Doble Diamante (*Double Diamond*):** 4 fases (Descubrir, Definir, Desarrollar, Entregar) con dos ciclos de divergencia y convergencia.

---

## 3. 🛠️ Técnicas
- **Técnicas de Prototipado:**
  - *Sketching* (papel y lápiz).
  - *Wireframes* (estructura y lógica de uso).
  - Maquetas de papel (representaciones 3D tempranas).
  - *Storyboards* (secuencia gráfica paso a paso de la experiencia).
  - Prototipos digitales interactivos.
- **Heurísticas de Usabilidad:** Aplicación de principios como visibilidad del estado del sistema y control del usuario.
- **Técnicas de Testeo en Design Thinking:** Pruebas observacionales individuales o grupales (5 a 10 usuarios), preguntas abiertas (*"¿Qué crees que hace este botón?"*), escalas de satisfacción, encuestas breves y grabaciones con consentimiento.
- **Arquitectura de Código UI:** Aplicación del patrón **MVVM** (*Model-View-ViewModel*) con carpeta especializada `views` para construir pantallas basadas en el prototipo.

---

## 4. 💻 Herramientas y Tecnologías de Desarrollo

### 4.1 Herramientas de Prototipado y Wireframing
- **Baja fidelidad:** Papel y lápiz, **Balsamiq**, **Wireframe.cc**.
- **Alta fidelidad e interactivos:** **Figma**, **Adobe XD**, **InVision**, **Marvel**, **Proto.io**, **Justinmind**, **Uizard**, **Sketch**, **Axure**.

### 4.2 Tecnologías de Desarrollo Móvil (Comparativa)
| Característica | Flutter | React Native | Jetpack Compose |
| :--- | :--- | :--- | :--- |
| **Creador** | Google | Facebook (Meta) | Google |
| **Lenguaje** | Dart | JavaScript / TypeScript | Kotlin |
| **Plataformas** | Android, iOS, Web, Desktop | Android, iOS | Android (nativo) |
| **Enfoque UI** | Widgets propios (motor Skia, declarativo) | Componentes nativos vía bridge JS | Funciones declarativas (`@Composable`) |

### 4.3 Stack del Caso MVP ("App Móvil Recordatorio de Medicación")
- **Flutter:** `flutter_local_notifications` (alarmas locales), `Provider` o `setState` (gestión de estado), `SharedPreferences` o `SQLite` (persistencia local).
- **Backend/BD en MVP Nivel 4:** Firebase, SQL.

---

## 5. 🧩 Caso Práctico de MVP y Actividad
- **Ejemplo MVP — App Recordatorio de Medicación:**
  - *Objetivo:* Registrar medicamentos y recibir notificación local a la hora indicada.
  - *Funcionalidades mínimas:* Pantalla de inicio sencilla, formulario (nombre, dosis, hora, días), lista de activos y notificación local simple (sin animaciones, perfiles ni nube en la primera iteración; desarrollable en 1–2 semanas).
- **Actividad de la Sesión 04:** Aplicación de prototipado / trazabilidad metodológica en el proyecto del curso.
