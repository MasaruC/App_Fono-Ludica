# Guía de Repaso y Defensa Oral — Proyecto Final *Bosque Sonoro* (Semana 15 · 20 min)

> **Propósito:** Material de repaso rápido para los 4 integrantes del Grupo G7 (Campos Luque, León García, Sandoval Dominguez, Melendez Bustamante) previo a la exposición final ante el Dr. Ivan Carlo Petrlik Azabache.  
> **Presentación en Canva:** [Editar diseño](https://www.canva.com/d/YUz7RPfLG5cuS95) | [Vista de presentación](https://www.canva.com/d/a3FOgZRFXm6j9Pt)  
> **Guion completo (20 min):** [Guion Canva 20 min](file:///d:/.Antigravity/IHC/Proyecto/Artículo%20Maskana/Guion%20-%20Presentación%20Final%20Canva%20Bosque%20Sonoro%20y%20Maskana%20(20%20min).md)

---

## 1. Cobertura de los 4 Pilares de la Evaluación (Sin Nombrar la Rúbrica en Pantalla)

| Eje Evaluado (25 % c/u) | Dónde se cubre en Canva | Puntos clave que debes dominar |
| :--- | :---: | :--- |
| **Documentación de Temas del Curso** | **Slides 3 – 5** | Todas las sesiones (`01, 02, 03, 04, 05, 06, 07, 09, 11, 13`), metodologías, técnicas y herramientas (Figma, Vite 6, Capacitor 6, Web Audio API `<300 ms`, Canvas 2D, WCAG 2.2) + adaptación `es-PE` sin *schwa* ni ceceo. |
| **Artículo Científico *Maskana*** | **Slides 6 – 8** | Estructura IMRaD (16 págs.), título (11/10 pal.), resumen bilingüe, 6 keywords, problemática Lima, brecha comercial, trazabilidad de objetivos, *Design Thinking* (Tablas 1–2, Fig. 1), resultados, discusión, 4 limitaciones (`4.1`) y 19 refs. APA 7.ª. |
| **Prototipo Funcional** | **Slides 9 – 12** | Arquitectura Asimétrica Dual (`7 + 6` vistas, 16:9), Vite 6 + Capacitor 6 (`Bosque_Sonoro.apk`), *Voice-First* sin texto, ergonomía táctil, gamificación no punitiva + praxia 2D al 3.er intento, *MathGate*, curva *TEPROSIF-R*, Modo CVI (`≥ 12:1`) y consola remota Micro-SCED (`evaluador.html`). |
| **Pruebas, Mejoras y Evidencia** | **Slides 13 – 15** | Etapa 1 (`4 eval.` Nielsen `1.31`, MARS `4.40`, WCAG `88.5 %`), Etapa 2 (`5 díadas` Eficacia/Eficiencia/Satisfacción), problemas detectados (`1.60` visibilidad, P04–P05, registro adulto), mejoras implementadas y evidencia post-iteración (`40.4 / 115.0 s`, *MathGate* `3.8 s`). |

---

## 2. Regla de Oro y Deslinde Clínico (Cero Confusión Sensorial)

> [!CAUTION] Error crítico si se confunde en la defensa
> *Bosque Sonoro* **NO es, nunca ha sido y NO debe presentarse como una app para discapacidad auditiva, hipoacusia, sordera ni usuarios con implante coclear.**

- **Población real:** Preescolares de **3 a 5 años** de **Lima Metropolitana** con **audición normal / funcional** que presentan **dislalia funcional** (dificultades de articulación fonética y Procesos de Simplificación Fonológica — PSF: **Omisión, Sustitución, Distorsión**).
- **Por qué la audición es indispensable:** El método se basa en discriminación auditivo-verbal, modelado fónico humano (`44.1 kHz`, norma limeña sin *schwa* `[ə]` ni ceceo) y biofeedback contingente (`<300 ms`).
- **Fonemas foco:** `/r/`, `/rr/`, `/s/`, `/l/`, `/ch/` y sinfones (`/pl/`, `/tr/`, `/gl/`).
- **Alcance institucional:** Apoyo educativo y lúdico; **no sustituye** la evaluación ni la terapia de un profesional en fonoaudiología.

---

## 3. Mapa Rápido de las 10 Sesiones del Curso (`Documentación de Temas`)

| Sesión | Tema del Curso | Técnica / Estándar | Evidencia Directa en *Bosque Sonoro* |
| :-: | :--- | :--- | :--- |
| **01** | Introducción a la IHC | Relación sistémica (Usuario + Tarea + Interfaz + Contexto) | Contexto Lima, latencia `< 300 ms`, eficacia/eficiencia/satisfacción. |
| **02** | Usuario y DCU | Perfilado en 9 características + Diseño Inclusivo | Primarios (3–5 años, prelectores, audición normal); Secundarios/Terciarios (padres, docentes, fonoaudiólogos). |
| **03** | Análisis de Tareas | Metodología de 5 etapas | 3 tareas críticas (**T1** menú+ejercicio, **T2** praxia 2D+esfuerzo, **T3** *MathGate*+registro). |
| **04** | Prototipado y MVP | *Design Thinking* (5 fases), Doble Diamante, escala fidelidad | Bocetos/wireframes Figma → 13 vistas → Vite 6 + Capacitor 6 (`Bosque_Sonoro.apk`). |
| **05** | Factores Humanos | Memoria corto plazo, modelos mentales, teoría del color | *Voice-First* con *Ava*, máx. 3–4 opciones/vista, paleta biofílica y Modo CVI. |
| **06** | Metáforas de Interfaz | 4 Metáforas CCI | Visual (*Bosque Sonoro*), Organizacional (*Tren de Vagones*), Funcional (*Espejo Mágico 2D* y *Carrera*), Interacción (*Tocar y Hablar* + *Bingo 2×2*). |
| **07** | Principios y Guías | 3 Reglas de Theo Mandel (24 principios), ISO 9241 (11/110/210), WCAG 2.2 AA | Blancos `64–76 px` (`≥ 48 dp`), botón central `80–100 px`, sep. `≥ 16 px`, margen palmar `24–32 px`, *Design System* + tokens. |
| **09** | Errores y Ayuda | Prevención de deslices, recorrido cognitivo, Nielsen (0–4) | Cero *buzzers*, *"Estrella por esfuerzo"*, rescate 3.er intento y 16 hallazgos resueltos (`1.31 ≤ 1.50`). |
| **11** | Usabilidad y Accesibilidad | ISO 9241-11, WCAG 2.2 POUR, *User Testing*, *Think Aloud*, MARS, PSSUQ, *Smileyometer* | Piloto 5 díadas (`100 %` fin., `80 %` agrado, MARS `4.40`, PSSUQ `5.69`, `88.5 %` lista WCAG). |
| **13** | i18n y l10n | Desacoplamiento `i18n/l10n`, UTF-8, localización `es-PE` | Banco de audio humano limeño (`44.1 kHz`, sin *schwa* `[ə]` ni ceceo) y vocabulario sin jerga clínica. |

---

## 4. Hoja Maestra de Cifras Clave (Artículo y Pruebas)

- **Literatura / Problema:**
  - Albarracín et al. (2013): *TEPROSIF-R* en $n = 448$ preescolares de Lima ($r = -0.64, p < 0.001$).
  - Huertas & Roque (2023): $n = 99$ docentes de inicial en Lima sin herramientas tecnológicas válidas.
  - Furlong et al. (2018): solo **14 %** de 132 *apps* mostró beneficio en MARS; error grave de vocal *schwa* `[ə]`.
  - Strömbergsson et al. (2025): **56 %** de fallos mal calificados en ASR sin guía desmotiva al niño.
  - Tasiouli et al. (2025): **40 %** falla en menús multinivel; *Smileyometer* con $\alpha = 0.82$.
  - Pardal et al. (2026): **64 %** de *apps* mHealth pediátricas requiere apoyo adulto activo.
  - Mora et al. (2024): **74 %** normalización | Pucuhuaranga (2016): omisiones de **78 a 1** | Peña et al. (2024, *Nature*): $n = 152$ | Liu et al. (2026): 103 estudios, 9 dimensiones CCI | Du et al. (2023): límite **15 min/día**.
- **Etapa 1 (4 evaluadores):**
  - Nielsen (0–4): **1.31** global (16 hallazgos; meta $\le 1.50$); Prevención de errores **0.90** (vs. **3.83** en *Ava* de Saeedi et al., 2024); Visibilidad **1.60**.
  - MARS (1–5): **4.40** global (Estética **4.60**, Func. **4.50**, Comp. **4.40**, Info **4.10**; meta $\ge 4.20$).
  - Lista interna WCAG: **88.5 %** en contraste y blancos `≥ 48 dp` (*sin implicar conformidad integral WCAG 2.2*).
- **Etapa 2 (5 díadas en Lima, sesiones 12–15 min, prom. 13.6 min):**
  - Eficacia: **100.0 %** finalización T1 y T2 (**60.0 %** autonomía T1; **40.0 %** T2); **100 %** éxito adulto T3.
  - Eficiencia: **2.6** toques erróneos prom., **1.6** ayudas/díada; T3 adulto **45.2 s** (*MathGate* **3.8 s**).
  - Tiempos T1/T2 (por separado): fichas originales **99.8 s / 127.2 s**; medición complementaria **40.4 s / 115.0 s** (`4/5` en rango, pendiente respaldo formal).
  - Satisfacción: **80.0 %** *Smileyometer* nivel máximo; compuesto local PSSUQ **5.69 / 7.00** (Interfaz **5.92**, Utilidad **5.72**, Info **5.44**; meta $\ge 5.50$).

---

## 5. Banco de Preguntas Probables del Jurado (Con Respuestas Modelo)

1. **¿Cómo evidencian que aplicaron TODOS los temas del semestre y no solo diseño visual?**  
   Mostrando la trazabilidad de las 10 sesiones (Slides 3–5): desde el perfilado de 9 características y tareas T1–T3 (S01–S03), pasando por Figma → MVP Vite/Capacitor, memoria de corto plazo y 4 metáforas (S04–S06), 3 Reglas de Mandel y tokens WCAG/CVI (S07), hasta prevención no punitiva (S09), pruebas mixtas (S11) y localización `es-PE` sin *schwa* ni ceceo (S13).

2. **¿Cómo implementaron las mejoras tras las pruebas y qué evidencia tienen de su efectividad?**  
   A partir de la visibilidad (1.60 en Nielsen), fricciones táctiles en P04–P05 y feedback adulto sobre claridad del registro, reforzamos la separación y visibilidad de controles, simplificamos consignas de *Ava*, mejoramos el contraste del portal adulto y suavizamos transiciones. Tras los ajustes, los 16 hallazgos quedaron en severidad controlada (`1.31 ≤ 1.50`), `88.5 %` en verificación WCAG interna, y en la medición complementaria `4/5` niños cumplieron la ventana temporal (`40.4 s` T1 y `115.0 s` T2; *MathGate* `3.8 s`), declarando con rigor que esa medición complementaria requiere respaldo documental formal.

3. **¿Por qué no hicieron pruebas pre/post de eficacia clínica con TEPROSIF-R todavía?**  
   Por rigor metodológico: primero validamos usabilidad formativa, ergonomía pediátrica y pureza acústica bajo ISO 9241-11 (*Design Thinking*) antes de exponer a niños a un ensayo cuasiexperimental longitudinal (proyectado tras la auditoría clínica por fonoaudiólogos externos y el envío a *Maskana*).

4. **¿Por qué el prototipo excluye discapacidad auditiva / hipoacusia?**  
   Porque atiende **dislalia funcional** (barrera neuromotriz articulatoria y fonológica en niños de 3–5 años con **audición normal**). La audición funcional es indispensable para el modelado acústico y el biofeedback vocal `< 300 ms`.

5. **¿Qué diferencia al PSSUQ 5.69 y al 88.5 % WCAG respecto a puntuaciones estándar?**  
   *Matiz clave de transparencia:* `5.69` es un compuesto local (promedio simple de las 3 dimensiones orientado a mayor satisfacción con valores altos) y `88.5 %` refleja una lista interna de contraste y blancos táctiles (`≥ 48 dp`), sin pretender conformidad integral con todo WCAG 2.2.

---

## 6. División de la Exposición para 4 Personas (20 Minutos · Grupo G7)

| Expositor | Integrante Sugerido *(intercambiable)* | Slides | Intervalo | Tiempo | Qué domina y qué responde en la ronda de preguntas |
| :---: | :--- | :---: | :---: | :---: | :--- |
| **Expositor 1** | **León García, Angel Gabriel** | **1 – 5** | `00:00 – 05:30` | `5:30` | Portada, agenda y los **10 temas del curso (`S01–S13`)** aplicados al proyecto (DCU, tareas T1–T3, 4 metáforas CCI, 3 Reglas de Mandel, `es-PE` sin *schwa* ni ceceo). **Responde:** preguntas de metodología IHC, deslinde clínico y trazabilidad con el sílabo (Pregunta 1 y 4). |
| **Expositor 2** | **Campos Luque, Juan Masaru** | **6 – 8** | `05:30 – 09:30` | `4:00` | **Artículo científico *Maskana*** completo en estructura IMRaD: brecha Lima y *apps* comerciales, trazabilidad de 3 objetivos, *Design Thinking* (Tablas 1–2, Fig. 1), discusión, 4 limitaciones (`4.1`) y 19 refs. APA 7.ª. **Responde:** rigor metodológico, estado del arte y por qué aún no se mide eficacia clínica pre/post (Pregunta 3). |
| **Expositor 3** | **Sandoval Dominguez, Erick Marco A.** | **9 – 12** | `09:30 – 14:30` | `5:00` | **Prototipo funcional**: Arquitectura `7+6` (16:9), Vite 6 + Capacitor 6 (`Bosque_Sonoro.apk`), Web Audio `<300 ms`, Canvas 2D, `evaluador.html` Micro-SCED, ergonomía `64–76 px`/`≥48 dp`, rescate DDA al 3.er intento, *MathGate* y Modo CVI `≥12:1`. **Responde:** arquitectura técnica, audio `44.1 kHz` y demostración en vivo. |
| **Expositor 4** | **Melendez Bustamante, Alvaro M.** | **13 – 16** | `14:30 – 20:00` | `5:30` | **Pruebas de usabilidad y cierre**: Etapa 1 (`4 eval.`, Nielsen `1.31`, MARS `4.40`, lista WCAG `88.5 %`), Etapa 2 (`5 díadas`, Eficacia/Eficiencia/Satisfacción, PSSUQ `5.69`), hallazgos, mejoras implementadas, evidencia post-ajuste y proyección *TEPROSIF-R*. **Responde:** análisis de métricas, mejoras y matices del PSSUQ/WCAG (Preguntas 2 y 5). |

> [!TIP] Coordinación rápida en vivo
> - **Control de reloj:** Cada expositor vigila el corte de su bloque (`05:30`, `09:30`, `14:30`, `20:00`) para no robar tiempo al siguiente.
> - **Si desean tiempos exactos de 5:00 min por persona:** **Expositor 2** puede abrir también la **Slide 2 (Agenda)** antes del bloque *Maskana*, dejando los bloques en `4:45 / 4:45 / 5:00 / 5:30`.
