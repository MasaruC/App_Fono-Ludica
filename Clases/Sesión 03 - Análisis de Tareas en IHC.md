---
sticker: emoji//1f9e9
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - sesion-03
curso: "[[Interacción Humano Computador]]"
sesion: 3
tema: Análisis de Tareas en IHC
estado: completo
---

# 📘 Sesión 03: Análisis de Tareas en IHC

> **Subtítulo:** Importancia, metodología y aplicación en el diseño de interfaces centradas en el usuario.

---

## 1. 🎯 Temas de la Clase

### 1.1 ¿Por qué empezar desde las tareas?
- **Error habitual:** Arrancar el diseño desde criterios exclusivamente visuales o tecnológicos (paleta de colores, framework, tendencias de UI), produciendo sistemas modernos en apariencia pero desconectados de las necesidades reales.
- **Enfoque correcto:** Partir de la comprensión profunda de lo que el usuario **necesita hacer**, desplazando el foco del *"cómo se ve"* hacia el *"cómo ayuda"* a cumplir metas de forma clara, eficiente y satisfactoria.

### 1.2 ¿Qué es el Análisis de Tareas?
Proceso mediante el cual se estudian, describen y descomponen las acciones que un usuario realiza para completar una actividad dentro de un sistema.
- **Una tarea no es una acción aislada:** Hacer clic en un botón o escribir un dato son *acciones elementales*. Una **tarea** es un proceso orientado a una meta (ej. registrarse, reservar una cita, subir un archivo, consultar historial médico).
- **Estructura interna:** Pasos encadenados, decisiones intermedias, subtareas de apoyo, validaciones necesarias, posibles errores y resultados esperados.
- **Importancia:** Comprensión de necesidades reales, mejora de la usabilidad (menor carga cognitiva), organización lógica de la interfaz, prevención de errores y puente del supuesto a la evidencia.

### 1.3 Los 6 Elementos que se Analizan en una Tarea
1. **Objetivo del usuario:** Propósito general y criterio de éxito o fracaso.
2. **Acciones principales y subtareas:** Pasos concretos y subtareas de apoyo (buscar, comparar, confirmar).
3. **Decisiones intermedias:** Puntos de elección, priorización o resolución de ambigüedades (fuentes frecuentes de error).
4. **Información necesaria y controles utilizados:** Datos requeridos y elementos de UI empleados (botones, formularios, menús, calendarios).
5. **Errores potenciales y dificultades:** Fallos habituales, confusiones y puntos de abandono o bloqueo.
6. **Contexto de la interacción:** Factores físicos, tecnológicos, organizacionales o emocionales.

### 1.4 Dimensiones del Contexto de Uso
- **Contexto físico:** Entorno (oficina, espacio ruidoso, transporte, sala de espera), iluminación, ruido, posición corporal e interrupciones.
- **Contexto tecnológico:** Dispositivo, velocidad de conexión, sistema operativo, accesibilidad activada y familiaridad digital.
- **Contexto organizacional:** Normas, procedimientos, flujos de trabajo y responsabilidades por rol.
- **Contexto emocional:** Estado anímico, estrés, urgencia percibida y confianza en el sistema.

### 1.5 Aporte del Análisis de Tareas a cada Fase del DCU
- **Investigación:** Identifica tareas prioritarias y modelos mentales del usuario.
- **Definición:** Fundamenta requisitos funcionales con evidencia real.
- **Diseño:** Orienta la arquitectura de información y los flujos de navegación.
- **Prototipado:** Permite crear escenarios de prueba realistas y significativos.
- **Evaluación:** Proporciona criterios claros para medir el éxito de la interacción.
- **Iteración:** Señala con precisión qué aspectos del flujo deben revisarse.

### 1.6 Aplicación al Diseño de Interfaces y Usabilidad
- **Traducciones concretas al diseño:** Flujo de navegación (orden natural de pantallas), organización de contenidos (jerarquía y agrupación), formularios y controles (orden de datos y validaciones), retroalimentación y manejo de errores.
- **Relación inseparable con la Usabilidad (3 dimensiones):**
  1. **Efectividad (1/3):** Completar la tarea con éxito y sin errores críticos.
  2. **Eficiencia (2/3):** Completar la tarea con el menor esfuerzo, tiempo y pasos posibles.
  3. **Satisfacción (3/3):** Percibir la interacción como clara, coherente y agradable.

---

## 2. 🔬 Metodologías

### Metodología General del Análisis de Tareas (5 Etapas)
Secuencia ordenada y rigurosa donde cada etapa alimenta a la siguiente:
1. **Objetivo (5.1):** Seleccionar las tareas **críticas, frecuentes, complejas o sensibles** para el éxito del usuario.
2. **Usuario y Contexto (5.2):** Analizar la tarea vinculada a un perfil de usuario específico y sus condiciones contextuales (dispositivo, lugar, estrés, conectividad, privacidad, frecuencia).
3. **Recolectar Información (Etapa 3):** Obtener evidencia sobre cómo actúa *realmente* el usuario (no cómo se supone que debería actuar).
4. **Descomponer la Tarea (5.4):** Dividir la tarea principal en pasos y subtareas progresivamente más específicas para detectar redundancias y oportunidades de simplificación.
5. **Representar de Forma Estructurada (5.5):** Visualizar la tarea descompuesta para analizarla y comunicarla al equipo de diseño.

---

## 3. 🛠️ Técnicas

### 3.1 Técnicas de Recolección de Información
- **Observación directa:** Captar comportamientos espontáneos y errores naturales en acción.
- **Entrevistas y cuestionarios:** Explorar percepciones, motivaciones y criterios de decisión.
- **Grabación de sesiones:** Revisar en detalle secuencia de acciones, pausas, errores y retrocesos.
- **Talleres con usuarios:** Sesiones colaborativas para describir, ordenar y priorizar tareas con escenarios de uso.

### 3.2 Técnicas de Descomposición y Representación
- **Descomposición secuencial:** Desglose paso a paso (ej. *"Registrar cuenta"* ➔ ingresar nombre ➔ correo ➔ contraseña ➔ confirmar ➔ aceptar términos ➔ enviar ➔ confirmar).
- **Diagramas de flujo:** Secuencia lógica, bifurcaciones y decisiones.
- **Jerarquías de tareas (HTA — *Hierarchical Task Analysis*):** Descomposición jerárquica de metas en subtareas y planes.
- **Tablas de pasos y decisiones:** Registro tabular de acciones, datos requeridos, decisiones y validaciones.
- **Mapas de interacción:** Relación entre pasos del usuario y respuestas del sistema.
- **Escenarios narrativos:** Relatos contextualizados del flujo de uso real.

---

## 4. 💻 Herramientas de Desarrollo y Modelado
- **Modelado de Flujos y Tareas:** Diagramas de flujo, árboles HTA, tablas de pasos/decisiones y mapas de interacción (ej. Mermaid, Figma/FigJam, draw.io/Lucidchart).
- **Captura y Evidencia:** Software de grabación de sesiones de usuario y guías de observación/entrevista.
- **Diseño de UI Derivado:** Wireframes de flujo de navegación, componentes de barra de progreso, mensajes de estado en tiempo real, validaciones de formularios y pantallas de resultados jerarquizadas.

---

## 5. 🧩 Ejemplos Prácticos Analizados en Clase

### Caso 1: Solicitar una cita médica desde app móvil
- **Flujo:** Especialidad ➔ Fecha y hora ➔ Médicos ➔ Confirmar datos ➔ Notificación.
- **Condicionantes críticos:** Comprensión de terminología de especialidades, interpretación del calendario de disponibilidad, claridad para elegir médico, visibilidad del estado y gestión de errores de validación.

### Caso 2: App de Diagnóstico Médico por IA (*"Subir imagen MRI y consultar resultado"*)
- **Pasos identificados (7):** 1. Iniciar sesión ➔ 2. Ingresar al módulo de diagnóstico ➔ 3. Seleccionar imagen ➔ 4. Confirmar carga ➔ 5. Esperar procesamiento ➔ 6. Visualizar resultado ➔ 7. Guardar o revisar historial.
- **Problemas detectados:** Desconocimiento del formato de imagen, incertidumbre sobre si el archivo subió, desconocimiento del tiempo de análisis, confusión del resultado con un diagnóstico definitivo.
- **Soluciones de diseño derivadas:** Instrucciones previas de formatos, barra de progreso, mensaje de procesamiento en tiempo real, pantalla de resultado jerarquizada y advertencia ética sobre el carácter de apoyo del resultado.
