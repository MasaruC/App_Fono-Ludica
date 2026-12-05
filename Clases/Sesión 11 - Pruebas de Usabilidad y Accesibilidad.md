---
sticker: emoji//1f9ea
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - sesion-11
curso: "[[Interacción Humano Computador]]"
sesion: 11
tema: Pruebas de Usabilidad y Accesibilidad
estado: completo
---

# 📘 Sesión 11: Pruebas de Usabilidad y Accesibilidad

> **Docente:** Dr. Iván Petrlik Azabache (`ipetrlika@unmsm.edu.pe`)  
> **Contexto:** Evaluaciones sistemáticas en Design Thinking (fase *Testear*) y Scrum (MVP en producción), con énfasis en métricas ISO 9241-11, estándares WCAG 2.1/2.2 e inclusión de personas con discapacidad.

---

## 1. 🎯 Temas de la Clase

### 1.1 Usabilidad (ISO 9241-11:2018)
- **Eficacia:** % de tareas completadas con precisión y sin errores.
- **Eficiencia:** Tiempo promedio y número de pasos/clics frente a un objetivo.
- **Satisfacción:** Comodidad y aceptación percibida (encuestas Likert 1–5, SUS, NPS, observación no verbal).
- **Indicadores adicionales:** Tasa de errores, Aprendizaje (*learnability*) y Memorabilidad (% de éxito tras reuso diferido).

### 1.2 Accesibilidad y Estándares Internacionales
- **WCAG 2.1 / 2.2 (W3C):** 4 principios **POUR** (*Perceptible, Operable, Comprensible, Robusto*), 13 directrices y 78 criterios en niveles **A** (básico), **AA** (recomendado) y **AAA** (avanzado). WCAG 2.1 añade 17 criterios para móviles, baja visión y cognición.
- **Indicadores técnicos de accesibilidad:** Conformidad WCAG, compatibilidad con tecnologías asistivas (AT), contraste mínimo **4.5:1** en texto normal, adaptabilidad móvil/orientación, atributo `alt` en imágenes y navegabilidad completa por teclado.
- **Otros estándares y marcos legales:** **ISO 9241-171:2008** (accesibilidad en software), **EN 301 549** (Europa), Convención ONU, **Ley N.° 29973** (Perú) y ADA (EE. UU.).

### 1.3 Valor de las Pruebas según Fase del Proyecto
- **En fase de Prototipo (Design Thinking):** Valida hipótesis tempranas, evita errores antes de codificar (10× más barato), permite iterar en minutos y alinea prioridades.
- **En fase de MVP / Producto Funcional (Scrum):** Valida criterios de aceptación en producción, detecta cuellos de botella reales, expone deuda de usabilidad/accesibilidad y alimenta el *Product Backlog*.

### 1.4 Pruebas con Usuarios con Discapacidad
- Detectan barreras invisibles a validadores automáticos (errores de foco, mensajes no anunciados por lectores de pantalla, fatiga cognitiva).
- Validan compatibilidad real con tecnologías asistivas (**TalkBack**, **VoiceOver**, **NVDA**, **JAWS**, **Switch Control**, ampliadores).
- Impulsan innovación universal (modo oscuro, navegación por teclado, lectores de texto) y exigen **lenguaje inclusivo centrado en la persona** en los informes (ej. *"personas con discapacidad visual"*).

---

## 2. 🔬 Metodologías de Evaluación (Design Thinking)

### 2.1 Flujo de Construcción de la Prueba (5 Pasos)
1. Definir objetivos de evaluación.
2. Seleccionar tareas representativas (frecuentes/críticas, con inicio y fin claros).
3. Diseñar protocolo (guion neutro del moderador, instrucciones, formato de observación, consentimiento informado y anonimización RGPD/LGPD).
4. Definir métodos de recolección cuantitativos y cualitativos.
5. Preparar entorno (dispositivos, grabación, AT, **prueba piloto**).

### 2.2 Clasificación de Métodos
- **I. Métodos de Inspección (expertos, sin usuarios finales):** Evaluación heurística (10 principios de Nielsen), Revisión de estándares (WCAG/ISO), Inspección cognitiva (*Cognitive Walkthrough*).
- **II. Métodos de Indagación (con usuarios reales):** Entrevistas abiertas, Pruebas de usabilidad (*User Testing*), Técnica *Think Aloud*, Cuestionarios estandarizados (**SUS**, **UEQ**, **NASA-TLX**, **NPS**).
- **III. Métodos Complementarios:** Pruebas con lectores de pantalla, Análisis de tareas comparativo, **Test A/B**, **Eye Tracking / Heatmaps**.

---

## 3. 🛠️ Técnicas y Visualización de Resultados
- **Técnicas de observación:** *Think Aloud* (pensamiento en voz alta) y *Shadowing* (seguimiento en contexto real).
- **Métricas clave:** Tasa de éxito, Tiempo de tarea, **SUS** (0–100), **NASA-TLX** (carga mental 0–100), **NPS**, compatibilidad con AT.
- **Visualización de resultados:**
  - *Radar charts* (comparación multidimensional: Éxito %, Tiempo, Errores, Cumplimiento WCAG %).
  - *Histogramas / gráficos de barras* por tarea.
  - *Mapas de calor* (*eye-tracking*) y tendencias por perfil (con/sin discapacidad).
- **Estructura del Informe de Usabilidad y Accesibilidad:** Índice ➔ Objetivo ➔ Perfil de participantes ➔ Tareas asignadas ➔ Métodos ➔ Resultados cuantitativos ➔ Hallazgos cualitativos ➔ Problemas detectados (distinguiendo **usabilidad** vs. **accesibilidad**, clasificados en leve/moderado/crítico) ➔ Recomendaciones priorizadas.
- **Rigor analítico:** Evitar generalizaciones o comparaciones simplistas sin contextualizar perfil, tarea y entorno.

---

## 4. 💻 Herramientas de Evaluación y Desarrollo
- **Auditoría Automática de Accesibilidad Web:** **WAVE**, **axe DevTools**, **Google Lighthouse**.
- **Lectores de Pantalla y Tecnologías Asistivas:** **TalkBack** (Android), **VoiceOver** (iOS), **NVDA** y **JAWS** (Windows), Switch Control.
- **Grabación y Pruebas Remotas:** **OBS Studio** (pantalla, video y voz), **Zoom**, **Microsoft Teams**.
- **Guías de Diseño de Referencia:** Material Design (Google), Human Interface Guidelines (Apple), Heurísticas de Nielsen, WCAG 2.1/2.2, ISO 9241.
