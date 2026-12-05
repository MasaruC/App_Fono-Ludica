---
sticker: emoji//1f4d0
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - sesion-07
curso: "[[Interacción Humano Computador]]"
sesion: 7
tema: Principios, Directrices, Estándares y Guías de Estilo
estado: completo
---

# 📘 Sesión 07: Principios, Directrices, Estándares y Guías de Estilo

> **Unidad II · Semana 7 · Docente:** Dr. Iván Carlo Petrlik Azabache  
> **Resultado de aprendizaje:** Justifica decisiones de diseño mediante criterios verificables, distinguiendo principio, directriz, estándar y guía de estilo, aplicando las **3 Reglas de Theo Mandel** y documentando mejoras en una matriz trazable.

---

## 1. 🎯 Temas de la Clase

### 1.1 Niveles de Orientación del Diseño
- **Principio:** Expresa una intención amplia (ej. *control*).
- **Directriz:** Indica una acción contextual (ej. *ofrecer deshacer*).
- **Estándar:** Especificación acordada que aporta criterios definidos y verificables (ej. *acción reversible*, *contraste 4.5:1*).
- **Guía de estilo:** Documenta convenciones de un producto: vocabulario, tipografía, colores, componentes y estados (ej. *ubicación y etiqueta exacta*).

### 1.2 Fundamentos Operativos de Diseño de Interfaces
- **Usuario, tarea y contexto:** Capacidades, idioma, tecnologías de apoyo, riesgos de equivocación, dispositivo, conectividad y presión de tiempo.
- **Jerarquía y claridad informativa:** Prioridad, legibilidad y complejidad controlada.
- **Visibilidad y retroalimentación:** Distinguir inicio, procesamiento, éxito y fallo; mensajes útiles con objeto afectado y siguiente acción; continuidad del contexto.
- **Correspondencia y controles comprensibles:** Vocabulario de la tarea, señales de acción y correspondencia entre control y resultado.
- **Divulgación progresiva:** Nivel inicial con resumen esencial y profundización bajo demanda manteniendo el contexto.

### 1.3 Las Tres Reglas de Oro de Theo Mandel (1997, Cap. 5) — 24 Principios
1. **Regla 1 · Dar el control al usuario (10 principios):**
   - `1.1` Usar los modos con criterio (*modeless*)
   - `1.2` Permitir usar teclado, mouse o toque (*flexible*)
   - `1.3` Permitir cambiar el foco (*interruptible*)
   - `1.4` Mostrar mensajes y textos descriptivos (*helpful*)
   - `1.5` Acciones reversibles y retroalimentación (*forgiving*)
   - `1.6` Ofrecer rutas y salidas significativas (*navigable*)
   - `1.7` Atender distintos niveles de habilidad (*accessible*)
   - `1.8` Hacer transparente la interfaz (*facilitative*)
   - `1.9` Permitir personalizar la interfaz (*preferences*)
   - `1.10` Permitir la manipulación directa (*interactive*)
2. **Regla 2 · Reducir la carga de memoria del usuario (9 principios):**
   - `2.1` Aliviar la memoria de corto plazo (*remember*)
   - `2.2` Reconocer en lugar de recordar (*recognition*)
   - `2.3` Proporcionar indicaciones visuales (*inform*)
   - `2.4` Valores por defecto, deshacer y rehacer (*forgiving*)
   - `2.5` Proporcionar atajos de interfaz (*frequency*)
   - `2.6` Promover la sintaxis objeto–acción (*intuitive*)
   - `2.7` Usar metáforas del mundo real (*transfer*)
   - `2.8` Usar la divulgación progresiva (*context*)
   - `2.9` Promover la claridad visual (*organize*)
3. **Regla 3 · Lograr una interfaz consistente (5 principios):**
   - `3.1` Mantener el contexto de la tarea (*continuity*)
   - `3.2` Consistencia dentro y entre productos (*experience*)
   - `3.3` Conservar iguales los resultados (*expectations*)
   - `3.4` Ofrecer atractivo estético e integridad (*attitude*)
   - `3.5` Fomentar la exploración (*predictable*)

### 1.4 Consistencia en Tres Dimensiones
- **Consistencia semántica:** Vocabulario controlado y etiquetas de acción unívocas (no alternar *"Guardar"*, *"Enviar"* y *"Confirmar"* para lo mismo).
- **Consistencia visual:** Jerarquía tipográfica, escala de espaciado/alineación y colores de estado con respaldo textual o simbólico.
- **Consistencia funcional:** Comportamiento previsible en búsqueda, filtros, estados (carga/disponibilidad/fallo) y adaptación móvil/escritorio.

### 1.5 Estándares Internacionales y Accesibilidad Verificable
- **ISO 9241-210:2019:** Diseño centrado en las personas.
- **ISO 9241-110:2020:** Principios de interacción (adecuación a la tarea, autodescripción, controlabilidad).
- **ISO 9241-11:2018:** Marco de usabilidad (eficacia, eficiencia, satisfacción).
- **WCAG 2.2 (Criterios verificables):**
  - Contraste de texto (`1.4.3 AA`): ≥ 4.5:1 texto normal, ≥ 3:1 texto grande.
  - Teclado y foco: operación completa por teclado, sin trampas, foco visible y no oculto en AA.
  - Tamaño de objetivos (`2.5.8 AA`): mínimo `24 × 24 px` CSS o separación suficiente (distinto de `44 × 44` en AAA `2.5.5`).

### 1.6 Guías de Plataforma, Guías de Estilo y Design Systems
- **Guías de plataforma:** Material Design (`m3.material.io`) y Apple Human Interface Guidelines (`developer.apple.com/design/`).
- **Guía de estilo:** Lenguaje/glosario, sistema visual, componentes y estados.
- **Sistema de diseño (*Design System*):** Design Tokens reutilizables (colores semánticos, espaciado), componentes implementados con estados/accesibilidad y gobernanza de versiones.

---

## 2. 🔬 Metodologías
- **Diseño Basado en Evidencia y Trazabilidad Normativa:** Vinculación explícita de cada decisión de diseño con principios de Mandel, estándares ISO/WCAG y criterios de aceptación verificables.
- **Ciclo de Rediseño Justificado:** Análisis de flujo actual ➔ Detección de rupturas (control, memoria, consistencia) ➔ Propuesta de rediseño ➔ Verificación por tareas sin instrucciones adicionales.

---

## 3. 🛠️ Técnicas
- **Matriz de Decisiones Justificadas:** Estructura `Problema – Decisión – Criterio (Mandel/ISO/WCAG/Guía) – Evidencia`.
- **Auditoría de los 24 Principios de Mandel:** Evaluación mediante preguntas guía por principio (ej. *¿Al volver atrás se mantienen filtros y selección?*).
- **Pruebas Manuales de Accesibilidad:** Medición de contraste y recorrido completo solo con teclado (`Tab` / `Enter` / `Esc`).
- **Prueba Cruzada entre Equipos:** Ejecución de tarea principal + escenario de error por otro equipo sin instrucciones adicionales.

---

## 4. 💻 Herramientas de Desarrollo y Diseño
- **Sistemas de Diseño y Tokens:** Design Tokens (roles de color, tipografía, espaciado) y librerías de componentes gobernadas.
- **Guías de Referencia:** Material Design 3, Apple HIG, W3C WCAG 2.2.
- **Prototipado de Flujos:** Herramientas de prototipado interactivo para validar recorrido principal y manejo de errores.

---

## 5. 🧩 Casos y Taller de Aplicación
- **Caso didáctico (Matrícula universitaria):** Detección de códigos sin nombre, pérdida de selección y confirmación sin resumen ➔ Rediseño con resumen persistente, borradores, prevención de conflictos horarios y etiquetas uniformes.
- **Transferencia:** Aplicación del mismo método al caso *CitaClara* y al proyecto del curso (Rúbrica: Fundamentación 30%, Consistencia 25%, Accesibilidad 25%, Evidencia 20%).
