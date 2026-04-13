
# Análisis - Propósito
## El módulo de análisis es responsable de procesar el texto resumen enviado desde el frontend y transformarlo en tarjetas de estudio estructuradas, listas para ser utilizadas en el sistema de repaso.
### Este módulo constituye el núcleo lógico del sistema.

## 🔄 Flujo General de Procesamiento
````
Texto Resumen
      ↓
Extracción de Palabras Clave
      ↓
Análisis Emocional
      ↓
Generación de Cartas
      ↓
Generación y Validación de Preguntas
      ↓
Creación de Tarjetas

````

***


### 📥 1. Recepción del Texto

> * El sistema recibe un texto resumen desde el frontend.

> * Este texto representa el contenido base que será procesado.

### 🔎 2. Extracción de Información

En esta etapa el sistema:

> * Extrae palabras clave relevantes.

> * Identifica conceptos centrales.

> * Detecta patrones semánticos básicos.

> * El objetivo es estructurar el texto en elementos analizables.

### 💭 3. Análisis Emocional

El texto es evaluado para detectar:

> * Tono emocional predominante.

> * Intensidad emocional.

> * Variaciones dentro del contenido.

> * Las emociones detectadas influyen directamente en la generación de cartas.

### 🃏 4. Generación de Cartas

En función de:

> * Las palabras clave

> * Las emociones detectadas

> * Las ideas centrales

> * El sistema crea “cartas intermedias”.

> * Estas cartas representan unidades estructuradas de conocimiento.

### ❓ 5. Generación y Validación de Preguntas

El sistema recorre cada carta generada:

> * Construye una pregunta asociada.

> * Ejecuta validaciones semánticas.

> * Descarta preguntas inconsistentes o débiles.

> * Solo las preguntas que superan las validaciones continúan en el flujo.

### 🗂 6. Creación de Tarjetas Finales

Con las preguntas validadas:

> * Se crean tarjetas estructuradas.

> * Se asocian al usuario.

> * Quedan disponibles para el sistema de repaso.

### 🧩 Diseño Interno

El módulo se compone de analizadores especializados:

> * Analizador emocional

> * Analizador temático

> * Analizador explicativo

> * Procesador de texto

> * Coordinador principal (AnalizadorMaestro)

Cada analizador tiene una responsabilidad específica, favoreciendo separación de responsabilidades y mantenibilidad. 
