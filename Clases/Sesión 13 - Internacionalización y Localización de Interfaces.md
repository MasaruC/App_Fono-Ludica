---
sticker: emoji//1f30d
tags:
  - universidad
  - ciclo-6
  - interaccion-humano-computador/clases
  - sesion-13
curso: "[[Interacción Humano Computador]]"
sesion: 13
tema: Internacionalización y Localización de Interfaces
estado: completo
---

# 📘 Sesión 13: Internacionalización y Localización de Interfaces

> **Subtítulo:** Diseño centrado en las personas para productos digitales multilingües y multiculturales.

---

## 1. 🎯 Temas de la Clase

### 1.1 Tres Conceptos Fundamentales (No Confundir)
- **Internacionalización (`i18n`):** Preparación técnica del producto (arquitectura/motor flexible) para admitir idiomas, escrituras, direcciones y convenciones regionales **sin reprogramar cada versión**.
- **Localización (`l10n`):** Adaptación de contenido, diseño, formatos, recursos y experiencias a un idioma o contexto regional específico (ej. `es-PE` español de Perú).
- **Globalización (`g11n`):** Estrategia integral para operar un producto en múltiples países, mercados, requisitos y audiencias.

### 1.2 Los 6 Elementos de la Interfaz que Deben Adaptarse
1. **Texto:** Etiquetas, ayudas, mensajes de error, *microcopy*.
2. **Navegación:** Menús, pestañas, *breadcrumbs*, orden lógico.
3. **Formularios:** Nombres, direcciones, teléfonos y reglas de validación.
4. **Medios e íconos:** Imágenes, símbolos, gestos y referencias culturales.
5. **Accesibilidad:** Pronunciación, idioma del documento, lectores de pantalla, foco.
6. **Datos visibles:** Fechas, monedas, medidas y formatos numéricos.

### 1.3 Escrituras, Direcciones de Lectura y Codificación
- **Direcciones de escritura:**
  - **LTR** (*Left-to-Right*): Latina (Español, Inglés, Francés), Devanagari (हिन्दी).
  - **RTL** (*Right-to-Left*): Árabe (العربية), Hebrea (עברית).
  - **Variable:** Han / Kana (中文, 日本語).
  - *Nota:* La dirección de lectura no se deduce solo del idioma; el contenido puede mezclar escrituras (**texto bidireccional**).
- **Unicode vs. UTF-8:**
  - **Unicode** define los puntos de código de los caracteres (ej. `ñ` = `U+00F1`), mientras que **UTF-8** es el esquema de codificación variable (1 a 4 bytes, ej. `C3 B1`).
  - **Comparativa de codificación:** ASCII (7 bits, insuficiente), **UTF-8** (1–4 bytes, compatible con ASCII, estándar web), UTF-16 (1–2 unidades de 16 bits, común en plataformas/APIs).

### 1.4 Convenciones Culturales y Locales
- El **`locale`** describe preferencias de idioma y región (ej. `es-PE`, `en-US`, `de-DE`, `ar-SA`), pero **no sustituye** la zona horaria, la moneda ni la ubicación real del usuario.
- Ejemplos de variación por `locale`:
  - `es-PE`: `13/11/2026` | `S/ 1,234.50`
  - `en-US`: `11/13/2026` | `$1,234.50`
  - `de-DE`: `13.11.2026` | `1.234,50 €`

---

## 2. 🔬 Metodologías y Buenas Prácticas UX
- **Arquitectura Desacoplada (`i18n`):** Separar contenido (cadenas traducibles), reglas de negocio y presentación para que la lógica permanezca intacta entre regiones.
- **Diseño Flexible para Expansión de Texto:** Reservar espacio adaptable en componentes UI porque la longitud varía drásticamente entre idiomas (ej. inglés vs. alemán).

---

## 3. 🛠️ Técnicas
- **Diseño de Interfaces Localizables:**
  - Evitar textos incrustados en imágenes y componentes con ancho rígido.
  - Adaptar el significado cultural de iconos, colores y fotografías.
  - Probar navegación por teclado, foco, contraste y lectura tras localizar.
- **Manejo de Texto Bidireccional (LTR / RTL / Mixto):**
  - Declarar explícitamente atributos `lang` y `dir`.
  - Aislar fragmentos de dirección mixta con elementos HTML adecuados.
  - Revisar espejado de **iconos direccionales** (flechas de navegación, progreso).
- **Estandarización de Codificación:** Utilizar **UTF-8 de extremo a extremo**, validar normalización Unicode y asegurar que las fuentes tipográficas contengan todos los glifos requeridos.

---

## 4. 💻 Herramientas y Estándares de Desarrollo
- **Estándares de Codificación y Web:** Unicode, **UTF-8** (archivos web e intercambio de texto), atributos HTML `lang` y `dir`.
- **APIs de Formateo e Internacionalización:** APIs nativas de formato dependiente de `locale` (fechas, monedas, números) y pruebas con locales reales (`es-PE`, `en-US`, `ar-SA`, `de-DE`).
- **Validación:** Verificación de fuentes/glifos y pruebas de accesibilidad multilingüe (lectores de pantalla y pronunciación por idioma).

---

## 5. 🧩 Actividad / Cierre
- **Presentación del Proyecto:** Integración final de las sesiones del curso en la defensa del proyecto.
