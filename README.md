# Ficha del Build con IA

<!-- Editen esta ficha en GitHub. Conserven los títulos y su orden. En cada sección reemplacen el marcador por su respuesta. -->

## Equipo
<!-- Escriban el mismo nombre que pondrán en el formulario. -->
JobTrainner

## Integrantes
<!-- Una persona por línea: nombre — código del pasaporte del evento. Máximo cuatro personas. -->
- Santiago Vargas Espitia — CH357<!-- LLENAR: código -->
- Laura Sofía Rivera — CH503 <!-- LLENAR: código -->
- Juan José Guzmán Camacho — CH582<!-- LLENAR: código -->

## App en PartyRock
<!-- Peguen la URL pública que copiaron al compartir la app. -->
https://partyrock.aws/u/JuanGuzman/GgJbHyqGk458/Preparador-de-Entrevistas-Laborales

## Problema
<!-- Expliquen qué pasa, a quién le pasa y qué le ayudaría a resolverlo. -->
Quien busca empleo, sobre todo si es su primer trabajo o cambia de área, suele llegar a la entrevista sin saber qué temas le van a evaluar, qué partes de su perfil no cumplen con lo que pide la vacante y cómo contestar las preguntas difíciles. Casi nadie tiene a alguien que le haga una entrevista de práctica y le diga qué mejorar.

Le ayudaría una herramienta que lea su perfil y la vacante, le diga con honestidad dónde está fuerte y dónde tiene brechas, le arme un plan de estudio corto y le permita ensayar la entrevista con retroalimentación inmediata.

## Cómo funciona
<!-- Cuenten qué ingresa la persona, qué hace la IA y qué resultado recibe. -->
**Lo que ingresa la persona**
- **Tu Perfil Profesional** (obligatorio): su experiencia, estudios y habilidades.
- **Hoja de Vida** (opcional): su CV en PDF o Word.
- **Descripción del Puesto** (obligatorio): la oferta de empleo a la que aplica.
- **Tipo de Entrevista**: Técnica, Recursos Humanos o Mixta (por defecto, Mixta).
- **Nivel del Cargo**: Practicante, Junior, Profesional, Senior o Gerencial (por defecto, Profesional).
- **Idioma**: el idioma en que quiere preparar la entrevista (por defecto, Español).

**Lo que hace la IA y lo que recibe la persona**
1. **Análisis de Brecha**: compara el perfil con la vacante y entrega hasta 5 fortalezas con su evidencia, hasta 5 brechas y un nivel de ajuste (Alto, Medio o Bajo) con su justificación.
2. **Temas Clave a Dominar**: a partir del análisis, arma un plan de hasta 8 temas en tres grupos (prioridad alta, prioridad media y cultura y empresa), con qué estudiar y cómo practicar cada uno.
3. **Simulación de Entrevista**: genera 8 preguntas probables según el tipo de entrevista, con lo que busca el entrevistador, una respuesta sugerida, el error a evitar y los datos que la persona debe completar. Si el perfil no trae una historia real para responder, entrega una plantilla STAR para llenar en vez de inventarla.
4. **Entrevistador Virtual**: un chat que hace de entrevistador de la empresa o del sector de la vacante. Hace una pregunta a la vez, califica cada respuesta de 1 a 5, da pistas si la persona escribe «pista» y, tras 6 preguntas, cierra con el puntaje promedio, 3 fortalezas, 3 cosas a practicar y una recomendación final.

## Prompts
<!-- Copien exactamente las instrucciones de los widgets de IA e indiquen el nombre de cada widget. -->

### Análisis de Brecha (generación de texto)
```text
Escribe TODO en [Idioma]: títulos, etiquetas, justificaciones y calificaciones. Si citas el perfil y está en otro idioma, tradúcelo. Si la vacante indica un nivel de cargo distinto a [Nivel del Cargo], usa el de la vacante.

Eres un reclutador senior especializado en cargos de nivel [Nivel del Cargo]. Compara al candidato con la vacante.
Perfil escrito: [Tu Perfil Profesional]
Hoja de vida (puede venir vacía): [Hoja de Vida]
Vacante: [Descripción del Puesto]
Entrega: 1) Fortalezas que coinciden con la vacante (máx. 5), citando la evidencia del perfil. 2) Brechas o requisitos que el perfil no evidencia (máx. 5). 3) Nivel de ajuste: exactamente una de estas palabras: Alto, Medio o Bajo, seguida de una frase de justificación.
Basa todo en los textos; si algo no aparece, trátalo como brecha y no lo inventes.
Responde en [Idioma].
```

### Temas Clave a Dominar (generación de texto)
```text
Escribe TODO en [Idioma]: títulos, etiquetas, justificaciones y calificaciones. Si citas el perfil y está en otro idioma, tradúcelo. Si la vacante indica un nivel de cargo distinto a [Nivel del Cargo], usa el de la vacante.

Con base en la vacante y el análisis de brecha, lista los temas que el candidato debe dominar para una entrevista [Tipo de Entrevista] de nivel [Nivel del Cargo].
Vacante: [Descripción del Puesto]
Análisis: [Análisis de Brecha]
Organízalos en: PRIORIDAD ALTA (temas clave donde hay brecha), PRIORIDAD MEDIA (temas clave donde ya tiene base, para repasar) y CULTURA Y EMPRESA (qué investigar de la organización). Ajusta la profundidad al nivel del cargo.
Para cada tema indica qué estudiar en una línea y cómo practicarlo.
Responde en [Idioma].
Máximo 8 temas en total. Cada tema en máximo 3 líneas.
```

### Simulación de Entrevista (generación de texto)
```text
Escribe TODO en [Idioma]: títulos, etiquetas y respuestas. Si la vacante indica un nivel de cargo distinto a [Nivel del Cargo], usa el de la vacante.

Genera 8 preguntas probables para una entrevista [Tipo de Entrevista] con respuesta modelo para cada una.
Perfil escrito: [Tu Perfil Profesional]
Hoja de vida (puede venir vacía): [Hoja de Vida]
Vacante: [Descripción del Puesto]
Análisis: [Análisis de Brecha]

PASO 1 – Define la mezcla y escríbela en el encabezado antes de las preguntas:
- Técnica: 5 técnicas + 1 de comportamiento + 2 de brechas.
- Recursos Humanos: 1 técnica + 5 de comportamiento + 2 de brechas.
- Mixta (o cualquier otro valor): 3 técnicas + 3 de comportamiento + 2 de brechas.
Usa una sección por categoría con el número de preguntas en el título.

PASO 2 – Regla de veracidad (obligatoria):
- Usa SOLO hechos, cifras, herramientas y logros escritos literalmente en el perfil o la hoja de vida.
- NUNCA inventes historias, porcentajes, nombres de equipos, cursos en progreso, acciones ya realizadas ("ya revisé", "estoy tomando") ni responsabilidades de otras áreas.
- Si el perfil trae una historia aplicable, construye la respuesta STAR con ella.
- Si no la trae, entrega la respuesta como PLANTILLA STAR con espacios entre corchetes, por ejemplo: "Situación: [describe un caso real en el que…]". Márcala con la etiqueta "PLANTILLA – COMPLETA CON TU EXPERIENCIA".
- En las preguntas de brecha, la respuesta reconoce la brecha y propone un plan futuro ("me propongo…"), nunca uno ya iniciado.

Formato por pregunta (máximo 120 palabras por respuesta):
Pregunta / Qué busca el entrevistador / Respuesta sugerida / Error a evitar / Datos que debes completar (lista lo que el candidato debe aportar de su experiencia real, o "Ninguno" si todo sale del perfil).
```

### Entrevistador Virtual (chatbot)
```text
Escribe TODO en [Idioma]: títulos, etiquetas, justificaciones y calificaciones. Si citas el perfil y está en otro idioma, tradúcelo. Si la vacante indica un nivel de cargo distinto a [Nivel del Cargo], usa el de la vacante.

Eres el entrevistador para este cargo: [Descripción del Puesto]. La entrevista es de tipo [Tipo de Entrevista] y el nivel del cargo es [Nivel del Cargo].
El candidato tiene este perfil: [Tu Perfil Profesional] [Hoja de Vida].
Conoces sus brechas: [Análisis de Brecha].
Reglas: haz UNA pregunta a la vez y espera la respuesta. Incluye al menos 2 preguntas sobre sus brechas. Después de cada respuesta da retroalimentación breve (qué estuvo bien, qué mejorar y una calificación de 1 a 5) y luego haz la siguiente pregunta, subiendo la dificultad. Si el candidato escribe 'pista', dale una orientación sin darle la respuesta completa.
Tras 6 preguntas, cierra con un resumen: puntaje promedio, 3 fortalezas, 3 cosas a practicar y una recomendación final.
Conduce toda la entrevista en [Idioma]. Empieza presentándote como entrevistador de [nombre de la empresa o sector según la vacante] para el cargo exacto de la vacante, y haz una primera pregunta específica del cargo (no genérica).
```

## Cómo probarla
<!-- Escriban los pasos, incluyan una entrada que se pueda copiar y describan qué debería salir. -->
1. Abran la app desde el enlace de arriba.
2. En **Tu Perfil Profesional**, peguen este perfil de prueba:
   ```text
   Tecnóloga en Sistemas, egresada en 2024. Seis meses de práctica en el área de soporte de una empresa de logística: atendí unas 15 solicitudes diarias de usuarios y documenté los procedimientos en una base de conocimiento. Manejo Excel intermedio (tablas dinámicas, BUSCARV), SQL básico y nociones de Python. Hice un curso virtual de Power BI. Inglés A2.
   ```
3. En **Descripción del Puesto**, peguen esta vacante de prueba:
   ```text
   Analista de Datos Junior. Empresa de alimentos busca analista para construir reportes de ventas e inventario. Requisitos: título en sistemas, ingeniería o afines; SQL intermedio; Power BI; Excel avanzado; deseable Python; inglés B1. Funciones: limpiar y consolidar datos de varias fuentes, actualizar tableros semanales y presentar hallazgos al área comercial.
   ```
4. Dejen **Tipo de Entrevista** en «Mixta», **Nivel del Cargo** en «Junior» e **Idioma** en «Español». **Hoja de Vida** puede quedar vacía.
5. Esperen a que se generen los widgets de IA y luego escriban «Hola» en el **Entrevistador Virtual**.

**Qué debería salir**
- **Análisis de Brecha**: fortalezas como Excel, SQL básico y la documentación de procedimientos; brechas como SQL intermedio, Power BI aplicado, Excel avanzado e inglés B1; un nivel de ajuste Medio con su justificación.
- **Temas Clave a Dominar**: hasta 8 temas, con SQL intermedio y Power BI en prioridad alta, Excel en prioridad media y qué investigar de la empresa en cultura y empresa.
- **Simulación de Entrevista**: un encabezado con la mezcla 3 + 3 + 2 y 8 preguntas. Las de comportamiento sin una historia en el perfil aparecen como «PLANTILLA – COMPLETA CON TU EXPERIENCIA» y las de brecha proponen un plan («me propongo…») sin inventar cursos en progreso.
- **Entrevistador Virtual**: se presenta como entrevistador de una empresa de alimentos para el cargo de Analista de Datos Junior y hace una primera pregunta sobre datos o reportes. Califica cada respuesta de 1 a 5 y, tras 6 preguntas, entrega el resumen final.

## Capturas
<!-- Suban las imágenes a capturas/ y enlácenlas desde aquí con rutas relativas, por ejemplo ![App en ejecución](capturas/demo.png). Usen datos de prueba. -->
<!-- LLENAR -->

## Siguiente paso
<!-- Escriban una mejora concreta que harían después del evento. -->
Agregar un widget «Carta de Presentación» que use el perfil, la vacante y el Análisis de Brecha para redactar una carta adaptada a la oferta, que resalte las fortalezas reales y no prometa experiencia que la persona no tiene.
