# F1 · Fundamentos del Movimiento Scout

> **Diseño reconstruido desde el JSON** el 27-09-2026 (ADR-086). Hasta ese día Rover no versionaba el diseño de sus cursos y el JSON `05-Generador-Cursos/borradores/fundamentos-scout.json` era el único original. Desde ahora este `.md` es el diseño y el JSON su traducción: un cambio de contenido se hace aquí primero.

## Ficha

| Campo | Valor |
|---|---|
| `courseId` | `fundamentos-scout` |
| Ruta / nivel | Ruta 1 «Servir en el Grupo» · Nivel 1 «Conocer» (`route: grupo`, `level: 1`, `branch: null`) |
| Público | Rovers de 18 a 20 años de la Regional Valle del Cauca que van a servir en otra rama de su Grupo |
| Duración declarada | 30 minutos (medida el 06-12-2026: 1.612 palabras, 12 preguntas y 6 reflexiones; antes decía «2 horas»). Partir el curso queda a decisión del dueño |
| `contentVersion` | 2026-12-08 |
| Certificado | «FUNDAMENTOS DEL MOVIMIENTO SCOUT» — ha completado exitosamente el curso Fundamentos del Movimiento Scout, demostrando comprensión de su historia, su misión y su Método, base para servir en su Grupo Scout. |
| Compromiso (`commitmentPrompt`) | «Escribe tu compromiso para tus primeras cuatro reuniones, completando la frase: «En la ___ voy a ayudar a que se note ___ (un elemento del Método o un artículo de la Ley), y nunca voy a hacer por ellos ___».» |
| Recomendado antes | S1 «El servicio Rover» (cuando exista); no es requisito |

## Propósito

En unos 30 minutos vas a recorrer de dónde viene el Movimiento Scout (Mafeking, Brownsea, su expansión), qué busca y cómo funciona su Método, para mirar con ojos de servicio lo que ya viviste como scout. Es la base de la ruta Servir en el Grupo.

## Qué cambió el 27-09-2026 (ADR-086)

- Fuera «sinodal/ayudante»: en las fuentes el sinodal es el experto que asesora al joven (Guía para el Dirigente de Clan 2018 p. 43), no el Rover en servicio.
- El alcance deja de ser «Manada y Tropa»: el servicio es en cualquier otra rama del Grupo, de Familia de Cachorros a Comunidad.
- Las reflexiones se revisaron con la regla de la plataforma: ninguna pide el nombre de una persona ni algo contado en confianza.

## Qué cambió el 06-12-2026 (auditoría pedagógica)

- **Bienvenida:** gancho («un niño te va a preguntar "¿y esto para qué?"») en vez del info-box del «legado»; objetivos con verbos observables (Explicar, Relacionar, Distinguir, Reconocer) en un `course-objectives`; caja «Cómo avanzas».
- **«Para tu servicio»:** una caja breve en las lecciones 2 (Mafeking), 3 (Brownsea) y 6 (Impacto); en la lección 6 la caja usa la cifra que ya traía la lección (2 mil millones de horas). La lección 5 (Método) abre retomando lo que ya trajo Brownsea, suma Familia de Cachorros y Comunidad a la caja del Rover en servicio y cierra con un puente a *Características Educativas*.
- **Cierre:** eco del gancho («¿Y esto para qué?») y «Tu siguiente paso» al final de la lección 6.
- **Reflexiones:** las seis piden ahora un caso concreto (ver abajo).
- **Quizzes** (numeración del JSON, módulo.pregunta): 3.2, 5.2 y 7.1 son nuevas, con escenario en vez de dato suelto; 6.1 y 6.2 se reescribieron (escenario en vez de copia de la definición; el error real «en cada actividad» queda en un distractor creíble); en 3.1, 4.2, 5.1 y 7.2 se cambió un distractor para romper la cadena de opciones. Cada pregunta trae `evidencia` literal (ADR-162).
- **Logros:** numerados en el orden en que se desbloquean.
- **No se tocó:** cifras ni doctrina; los nombres de los 8 elementos siguen como estaban hasta que la auditoría doctrinal fije los vigentes.
- **Tras la re-auditoría doctrinal (mismo día):**
  - Lección 1, «¿Cómo logramos esta misión?»: ahora va con la redacción del *Estatuto Nacional* 2024, Art. 6, pp. 6-7: educación no formal, cada joven como principal agente de su propio desarrollo y valores que se expresan en la Promesa y la Ley. Sale «proyecto de vida basado en el servicio», que no tenía fuente.
  - Lección 6: la caja «Para tu servicio» dice «no salen **solo** de grandes campañas: **también** se suman…» (*World Triennial Plan 2021-2024* p. 24). En la línea de tiempo sale «anualmente» de las horas de servicio, porque no hay fuente para una cifra anual. «¿Y esto para qué?» responde primero con la misión (Estatuto Art. 6) y después con por qué funciona.
  - Lecciones 3 y 5: «aire libre» pasa a «vida en la naturaleza» (GLOSARIO §E). En la lección 5, «ya viste cinco… se suman tres más» pasa a «ya asomaban varios… aquí los ves completos».
  - Quizzes:
    - 2.1 evalúa la persona que busca el método (Estatuto Art. 6).
    - 4.1 es nueva: evalúa cuándo armó B-P las patrullas en Brownsea (*Guía para Dirigentes de Tropa* Interamericana 2005, p. 52 del impreso, p. 54 del PDF: «antes que nada organiza…»). Reemplaza la del programa día a día.
    - 5.1 evalúa a la vez la fundación (1931) y el reconocimiento (1933).
    - 6.2 compara el énfasis de la Tropa con el de la Manada, sin la progresión ni el marco simbólico como énfasis de la Tropa.
    - 7.1: los distractores ya no son otra acción válida de patrulla.
    - Se cambiaron los distractores no del todo falsos de la 3.2, 6.1 y 7.2.
    - Los enunciados 2.2 y 6.1 dejan de poner al Rover a planear el ciclo o a acordar lo que hará el dirigente.
  - **Pendiente (sin fuente en el corpus):** el programa día a día de Brownsea. La fuente secundaria (ScoutWiki) corre un día los días 2 a 4, y la lección dice «9 días» pero muestra 8. Ninguna pregunta lo evalúa ya. Corregirlo o quitar el detalle por día queda para cuando haya fuente oficial o lo decida el dueño. La cifra de 2 mil millones de horas tampoco está en el corpus.

## Qué cambió el 08-12-2026 (piloto del voluntario novato)

Decisiones sobre el informe `docs/piloto-novato/2026-12-06-rover/informe.md` (registro en `decisiones.md` de esa carpeta). Aplicadas igual en el JSON; `contentVersion` 2026-12-08.
- **H-01 (falso positivo):** la lista de condiciones de Mafeking está en el JSON como `subitems`; la vista del piloto no la copiaba. Sin cambio.
- **Bienvenida y descripción (H-04):** el gancho ya no da por hecho un pasado scout: «Quizá te sabes la historia… o quizá llegaste al Clan sin pasar por las otras ramas».
- **Objetivo 2 (H-14):** «una patrulla o una seisena» pasa a «un pequeño equipo de niños o jóvenes: la patrulla en la Tropa, la seisena en la Manada».
- **L1 (H-09):** el Estatuto se presenta como «la norma principal de la Asociación» (*Estatuto* 2025, Art. 6, p. 6).
- **L3, Brownsea (H-08):** «9 días de actividades» pasa a «Un tema de actividades para cada día»: la lista muestra ocho y no hay fuente oficial para el programa día a día. El pendiente de abajo (fuente del programa) sigue abierto.
- **L5 (H-05):** «La Fantasía, que envuelve toda la vida de la Manada, con las historias de El Libro de las Tierras Vírgenes como fondo motivador» (*Guía de Dirigente de Manada* 2026, §6.9, p. 30).
- Duración y partición: sin tocar (decisión del dueño).

## Lecciones

### 0. Bienvenido/a
- Secciones: 3 · preguntas de quiz: 0
- Subtemas: gancho · 🎯 Objetivos del Curso · Cómo avanzas

### 1. Misión y Propósito del Movimiento Scout
- Secciones: 9 · preguntas de quiz: 2
- Subtemas: ¿Cómo logramos esta misión? (Estatuto Art. 6) · 🎯 Lo que busca el escultismo · 📜 La Promesa Scout · ⚖️ La Ley Scout
- Reflexión: «Elige un artículo de la Ley y piensa en un momento de una reunión de la rama donde vas a servir en que se pueda vivir sin decirlo en voz alta: un juego, la fila para comer, la limpieza. Escribe, tal cual, qué pasaría en ese momento y qué harías tú para que se note.»

### 2. Mafeking - El Origen del Movimiento Scout
- Secciones: 7 · preguntas de quiz: 2
- Subtemas: 📅 El Sitio de Mafeking (1899-1900) · 🎖️ El Héroe Nacional · Para tu servicio
- Reflexión: «Piensa en una tarea de una reunión típica de la rama donde vas a servir que hoy hace un adulto y que los niños, niñas o jóvenes podrían hacer, por ejemplo repartir materiales o avisar el cambio de juego. Escribe cuál es y qué le propondrías al dirigente de la rama para entregársela.»

### 3. Brownsea Island - El Primer Campamento Scout
- Secciones: 9 · preguntas de quiz: 2
- Subtemas: 📅 1-9 de Agosto de 1907 · 📚 El Programa del Campamento · 🎯 Los Elementos Clave del Éxito · Para tu servicio
- Reflexión: «Recuerda la primera vez que tu patrulla, tu seisena o tu equipo resolvió algo sin que un adulto lo hiciera por ustedes. Escribe qué fue y una cosa que, cuando sirvas, no vas a hacer por ellos.»

### 4. La Expansión Mundial del Movimiento Scout
- Secciones: 9 · preguntas de quiz: 2
- Subtemas: 🚀 El Crecimiento Explosivo · 🇨🇴 El Escultismo en Colombia · 🌎 El Movimiento Scout Hoy · 🎯 ¿Por Qué se Expandió Tan Rápido?
- Reflexión: «Escribe, tal cual, cómo le contarías en dos frases a la rama donde vas a servir que miles de jóvenes formaron patrullas sin esperar a los adultos, y qué pregunta les harías después para conectarlo con su propio equipo.»

### 5. Los 8 Elementos del Método Scout
- Secciones: 7 · preguntas de quiz: 2
- Subtemas: retomar Brownsea · 🔗 La Integración es Clave · puente a *Características Educativas*
- Reflexión: «Piensa en una actividad concreta que viste o viviste en la rama donde vas a servir. Escribe qué elementos del Método se notaron más, cuál casi no apareció y en qué podrías apoyar tú la próxima vez, sin cambiar lo que planeó el dirigente.»

### 6. El Impacto Global del Movimiento Scout
- Secciones: 13 · preguntas de quiz: 2
- Subtemas: 🌟 Más de 100 Años Transformando Vidas · 🏆 Scouts Notables en la Historia · 🌍 Contribuciones del Escultismo al Mundo · 📊 El Impacto en Números · 🇨🇴 El Impacto en Colombia · Para tu servicio · ¿Y esto para qué? (eco) · Tu siguiente paso
- Reflexión: «Escribe una acción de servicio concreta que hayas visto o hecho en tu Clan o tu Grupo, y ubícala en una de las cuatro contribuciones de la lección. ¿Qué parte de esa acción podrían vivir los niños, niñas o jóvenes de la rama donde vas a servir, a su medida?»

## Fuentes

Las del contenido original, auditado doctrinalmente el 21-09-2026 (ADR-075/076/077): *Características Esenciales del Movimiento Scout* (OMMS), la *Política Nacional de Programa de Jóvenes* y su *Modelo de Aplicación* 2026. Las correcciones de ese día están en `DECISIONES.md`. **La trazabilidad por afirmación sigue pendiente**: se completa en la entrega E6, al recortar el curso.
