---
sticker: emoji//1f50d
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - sesion-09
curso: "[[Interacción Humano Computador]]"
sesion: 9
tema: Evaluación de Interfaces - Errores, Ayuda al Usuario y Métodos de Evaluación
estado: completo
---

# 📘 Sesión 09: Evaluación de Interfaces — Errores, Ayuda al Usuario y Métodos de Evaluación

> **Unidad III · Competencia esperada:** Evalúa interfaces hombre-computador mediante métodos, técnicas e instrumentos de evaluación, valorando usabilidad, experiencia del usuario y cumplimiento de criterios de calidad.

---

## 1. 🎯 Temas de la Clase

### 1.1 Usabilidad, Experiencia y Criterios de Calidad (ISO 9241-11 / 9241-210)
- **Usabilidad en contexto:** Eficacia (logro de tarea), Eficiencia (resultados vs. recursos) y Satisfacción (valoración de uso).
- **Experiencia del usuario (UX):** Percepciones y respuestas antes, durante y después del uso (expectativas, emociones y contexto).
- **Criterios explícitos:** Usuarios, tareas, entorno + requisitos verificables de accesibilidad, prevención y recuperación de errores.

### 1.2 Deslices y Equivocaciones (Norman, 2013; Laubheimer, 2015)
- **Desliz (*Slip* — falla en la ejecución):** Intención adecuada, pero se ejecuta otra acción (ej. pulsar "eliminar" contiguo a "guardar"). *Respuesta de diseño:* diferenciar controles y facilitar recuperación.
- **Equivocación (*Mistake* — falla en el plan):** Interpretación incorrecta del funcionamiento (ej. creer que "archivar" envía a aprobación). *Respuesta de diseño:* aclarar conceptos, consecuencias y funcionamiento.
- **Clasificación de incidentes:** Desliz de ejecución (diferenciar controles), Lapso de memoria (mostrar progreso), Equivocación (aclarar consecuencia), Fallo del sistema (informar y recuperar).

### 1.3 Prevención, Recuperación y Mensajes de Error
- **Prevención de errores (Nielsen #5):** Restricciones comprensibles (ej. fecha de retorno ≥ fecha de salida), reconocimiento/anticipación (etiquetas claras, vistas previas) y **confirmación proporcional** (solo en acciones destructivas para evitar habituación).
- **Recuperación y control (Nielsen #3):** Acciones reversibles (deshacer, restaurar, cancelar), continuidad del trabajo (conservar datos válidos y borradores) y cierre verificable.
- **Mensajes de error comprensibles (Nielsen #9 y GOV.UK Design System):** Identifican problema, ubicación y proponen corrección con lenguaje claro y respetuoso (evitar códigos crípticos como *"Error 102"*). Aparecen junto al dato afectado y, si hay múltiples errores, se acompañan de un **resumen de errores** enlazado a cada campo.
- **Errores y accesibilidad (WCAG 2.2):**
  - `3.3.1 (A)`: Describir en texto el error detectado.
  - `3.3.2 (A)`: Proporcionar etiquetas o instrucciones.
  - `3.3.3 (AA)`: Sugerir corrección si se conoce.
  - `1.4.1 (A)`: No comunicar el error solo mediante el color.

### 1.4 Mecanismos y Evaluación de la Ayuda (Nielsen #10 y WCAG 2.2)
- **Niveles de ayuda:** Ayuda durante la tarea (instrucciones breves, ejemplos de formato), ayuda para procesos complejos (guías por pasos, documentación con buscador) y escalamiento a soporte.
- **Consistencia (`WCAG 3.2.6 A`):** Si los mecanismos de ayuda se repiten en varias páginas, deben mantener su orden relativo.
- **Evaluación:** Verificar si el usuario localiza la ayuda, la entiende con vocabulario de su tarea, la aplica y retoma la tarea sin asistencia del moderador.

---

## 2. 🔬 Metodologías de Evaluación
La pregunta de evaluación determina el método y la evidencia necesaria:
| Método | Pregunta Principal | Instrumento | Referencia |
| :--- | :--- | :--- | :--- |
| **Inspección heurística** | *¿Qué principios incumple?* | Lista de criterios (Heurísticas 3, 5, 9, 10 de Nielsen) | Nielsen (1994), NN/G |
| **Recorrido cognitivo** | *¿Se comprende cada paso?* | Guion de 4 preguntas (facilidad de aprendizaje) | Wharton et al. (1993/1994) |
| **Prueba con usuarios** | *¿Cómo realizan la tarea?* | Protocolo, prueba piloto y registro de observación | Moran (2019), NN/G |
| **Revisión accesible** | *¿Qué barreras existen?* | Lista WCAG 2.2 y pruebas con teclado/tecnologías de apoyo | W3C WCAG 2.2 |

---

## 3. 🛠️ Técnicas
- **Las 4 Preguntas del Recorrido Cognitivo (*Cognitive Walkthrough*):**
  1. ¿Intentará lograr el efecto adecuado en este paso?
  2. ¿Advertirá que la acción correcta está disponible?
  3. ¿Asociará esa acción con el efecto que busca?
  4. ¿Comprenderá, por la respuesta del sistema, que avanzó?
- **Protocolo de Prueba de Usabilidad con Usuarios:** Preparación (perfiles, tareas realistas, prueba piloto) ➔ Observación (**pensamiento en voz alta** / *think-aloud*, sin indicar solución) ➔ Entrevista de cierre.
- **Escala de Severidad de Nielsen (0–4)** *(considerando frecuencia, impacto y persistencia)*:
  - `0`: No constituye problema de usabilidad.
  - `1`: Problema cosmético.
  - `2`: Problema menor.
  - `3`: Problema importante, prioridad alta.
  - `4`: Problema crítico, impide la liberación.
- **Métricas Descriptivas:**
  - $\text{Éxito de tarea} = \frac{\text{tareas completadas}}{\text{intentos válidos}}$ (+ tiempo, errores definidos, recuperación sin asistencia).
  - Pregunta docente de facilidad de 1 a 5 (complementaria, sin validación psicométrica declarada).

---

## 4. 💻 Herramientas y Patrones de Desarrollo
- **Patrones GOV.UK Design System:** Componentes *Error message* (junto al campo) y *Error summary* (resumen superior con traslado de foco y enlaces a cada campo).
- **Instrumentos de Registro:** Ficha de hallazgos (`tarea`, `evidencia`, `criterio`, `impacto`, `severidad`, `propuesta`), guiones de recorrido cognitivo y listas de verificación WCAG 2.2 / teclado / foco.

---

## 5. 🧩 Caso Real y Actividad Grupal
- **Caso real documentado:** Formularios GOV.UK (*Error message* + *Error summary*) evaluado frente a navegación solo con teclado.
- **Actividad grupal vinculada al proyecto:** Seleccionar una tarea de interfaz real, registrar errores y ayudas con capturas/fecha/versión, contrastar con el prototipo propio, aplicar inspección + breve prueba de tarea y entregar **3 hallazgos con evidencia, clasificación razonada, severidad y propuesta de corrección**.
