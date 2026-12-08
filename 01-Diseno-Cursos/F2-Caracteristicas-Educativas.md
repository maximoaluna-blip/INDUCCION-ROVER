# F2 · Características Educativas del Movimiento Scout

> **Diseño reconstruido desde el JSON** el 27-09-2026 (ADR-086). Hasta ese día Rover no versionaba el diseño de sus cursos y el JSON `05-Generador-Cursos/borradores/caracteristicas-educativas.json` era el único original. Desde ahora este `.md` es el diseño y el JSON su traducción: un cambio de contenido se hace aquí primero.

## Ficha

| Campo | Valor |
|---|---|
| `courseId` | `caracteristicas-educativas` |
| Ruta / nivel | Ruta 1 «Servir en el Grupo» · Nivel 1 «Conocer» (`route: grupo`, `level: 1`, `branch: null`) |
| Público | Rovers de 18 a 20 años de la Regional Valle del Cauca que van a servir en otra rama de su Grupo |
| Duración declarada | 2 horas (se recorta a ~40 min en la entrega E6, ver spec §4) |
| `contentVersion` | 2026-12-08 |
| Certificado | «CARACTERÍSTICAS EDUCATIVAS DEL MOVIMIENTO SCOUT» — ha completado exitosamente el curso de Características Educativas del Movimiento Scout, demostrando conocimiento sobre el propósito, método, valores y principios que definen al escultismo mundial |
| Compromiso (`commitmentPrompt`) | «Escribe una cosa que vas a cuidar del Método cuando sirvas en otra rama, y cómo te vas a dar cuenta de que la estás cuidando.» |
| Recomendado antes | «El servicio Rover» y «Fundamentos del Movimiento Scout»; no son requisito (la bienvenida lo dice) |

## Propósito

Curso sobre las características educativas que definen al Movimiento Scout: su propósito, el Método Scout con sus 8 elementos, el sistema de valores y los principios que lo hacen único como movimiento juvenil mundial.

## Qué cambió el 27-09-2026 (ADR-086)

- Fuera «sinodal/ayudante»: en las fuentes el sinodal es el experto que asesora al joven (Guía para el Dirigente de Clan 2018 p. 43), no el Rover en servicio.
- El alcance deja de ser «Manada y Tropa»: el servicio es en cualquier otra rama del Grupo, de Familia de Cachorros a Comunidad.
- Las reflexiones se revisaron con la regla de la plataforma: ninguna pide el nombre de una persona ni algo contado en confianza.

## Qué cambió el 06-12-2026 (auditoría doctrinal)

Correcciones con fuente aplicadas igual en el JSON:
- **L5, Clan:** fuera «formación como dirigentes»; ahora «afianzamiento y servicio a la comunidad, experiencias de liderazgo e incidencia, y construcción de tu propio proyecto de vida» (*Modelo* 2026 p. 21; *Guía de Clan* 2026 p. 10).
- **L2, Misión:** «jueguen» (no «asumen») y atribuida a la Misión adoptada por la ASC (*Estatuto Nacional* 2025 art. 6), no a la Constitución de la OMMS.
- **L3:** educación informal como aprendizaje intencional sin institución (*Características Esenciales* p. 11); principios 3, 5, 6 y 7 alineados con la p. 11; el escultismo como «un ejemplo» de educación no formal (pp. 11 y 27).
- **L6:** voluntariedad = no hay obligación de unirse ni de seguir (p. 30); la protección de la juventud es el primer deber del Movimiento (p. 33); la apertura «sin distinción de origen, raza, género o credo» se atribuye a *Características Esenciales* (p. 26).
- **L5, etapas:** las cinco de la ASC con edades (*Modelo* 2026 pp. 17–19): primera infancia (5–6), infancia media (7–10), preadolescencia (11–14), adolescencia (15–17), juventud temprana (18–20). Comunidad: proyectos colectivos, pensamiento crítico, servicio y exploración vocacional (pp. 18–19).
- **L2, Aprender a Hacer:** «capacidad», no «competencia» (p. 10; ADR-034). **L4:** Apoyo Adulto en el respeto mutuo, la confianza y la aceptación mutua (p. 19); Comunidad «de lo local a lo global» (p. 20).
- Logro «Educador Consciente» pasa a «Conocedor del Propósito». Tildes de interrogativos corregidas.
- Pendiente: crear en `GLOSARIO-ASC.md` la entrada «Etapas de desarrollo por sección», anclada en el *Modelo* 2026 pp. 17–19.

Auditoría pedagógica del mismo día (sin cambio de doctrina; textos del informe del auditor). Las lecciones se numeran por su `id` del JSON, como arriba (la bienvenida es L1):
- **Hook y eco:** la bienvenida abre con la tensión del Rover en su primera reunión en otra rama y la tesis «Un juego no educa solo; educa el Método detrás»; eco en L4 (tras la definición del Método) y al cierre de L7 (antes del resumen).
- **Bienvenida:** objetivos medibles (explicar, distinguir, reconocer, aplicar); orden sugerido de la ruta y «Este curso no te hace dirigente ni te da un cargo»; «Cómo avanzas» dice la regla real del motor (en tres preguntas, todas; en cuatro, tres) y quién lee la reflexión. La duración no se tocó: espera la decisión abierta del dueño.
- **Puente al servicio:** caja «Cuando sirvas en otra rama» al final de L2, L4, L5 y L6. Las de L3 y L7 quedan pendientes (ver abajo).
- **Quizzes:** L2 P1 (opciones que aplican el alcance, no lo calcan); L3 P1 (distractores sin la idea retirada de «espontánea y cotidiana»); L3 P2 (autoeducación progresiva aplicada a la meta de progresión, en vez del dato «desde temprana edad»); L4 P3 (el caso ahora es la diversidad de la patrulla); L4 P4 (el plan de trabajar solo dos elementos, en vez del número 8); L5 P3 (qué hace el Rover con el caminante que duda de la Ley; sale el distractor «progresiva y acompañada»); L6 P3 (apertura del Movimiento con el caso del uniforme, en vez de la madurez del candidato a cargo); L7 P3 (convenio con la alcaldía como aplicación de la independencia).
- **Reflexiones** de L2, L3 y L7 con un caso concreto, sin nombres.
- `nextLabel` de L6 igual al título de L7; logros «Maestro del Aprendizaje» → «Explorador del Aprendizaje» y «Diplomático Scout» → «Cuidador de la Independencia»; compromiso propio en el certificado.
- **Pendientes de decisión humana:** recortar los siete principios de L3 (M6) y mover «Adaptación a los rangos de edad» de L5 a L6 (M7), ambos estructurales; caja de L3 «Si la actividad la eligieron ellos… ya estás en educación no formal» (simplifica la definición: la confirma el auditor doctrinal); caja de L7 sobre llevar un pedido externo al jefe de la rama (procedimiento sin fuente, ADR-096); L4 P2 (Apoyo Adulto) y L7 P4 (parroquia) siguen siendo de recuerdo; anclaje «Ya conociste los ocho elementos en Fundamentos» (presume un curso que no es requisito); la frase del deber de proteger del Rover en L6 (doctrinal).

Re-auditoría doctrinal y regla ciega (mismo día):
- **Re-auditoría** (0 críticos, 4 mayores, 6 menores): L7 P3 y P4 tenían distractores que *Características Esenciales* p. 36 hace verdaderos (se reescribieron); «caminante» → «nómada» en L5 P2, L5 P3 y L6 P2; caja de L2 «como parte de su comunidad» (p. 8); caja de L5 «también fuera de la reunión» (estrategia 2+1); L3 P2 nombra al dirigente (*Modelo* p. 57); L6 P3 cita el Estatuto Nacional, no la Constitución; principio 6 «Evaluación formativa» (glosario). Hecha la entrada del glosario «Etapas de desarrollo por sección».
- **Regla ciega** (lectores Sonnet, ADR-162): vuelta 1, 14/20 a ciegas; vuelta 2 (4.3 y 7.3), 12/20; vuelta 3 (tras la re-auditoría), 15/20 y 2 de 6 quizzes; vuelta 4 (L6 P2 y L7 P1–P4 reescritas con dos datos), **13/20 y 1 de 6**; con la lección, 20/20 sin dudas. Verificación doctrinal final: L7 P3 distractor ajustado a «deciden juntos las actividades del Grupo».
- El build avisa «oveja negra» en 1 de 20 preguntas (solo aviso; estructura de dos datos).

## Qué cambió el 08-12-2026 (piloto del voluntario novato)

Decisiones sobre el informe `docs/piloto-novato/2026-12-06-rover/informe.md` (registro en `decisiones.md` de esa carpeta). Aplicadas igual en el JSON; `contentVersion` 2026-12-08.
- **L2 (H-09):** la misión se atribuye a la Asociación «en su norma principal (Estatuto Nacional 2025, art. 6)».
- **L5 (H-05):** «La Fantasía, que envuelve toda la vida de la Manada y se alimenta de las historias de El Libro de las Tierras Vírgenes» (*Guía de Dirigente de Manada* 2026, §6.9, p. 30).
- Duración («2 horas») y partición: sin tocar (decisión abierta del dueño).

## Lecciones

### 0. Bienvenido/a
- Secciones: 6 · preguntas de quiz: 0
- Subtemas: 🎯 Objetivos del Curso

### 1. El Propósito Educativo del Movimiento Scout
- Secciones: 11 · preguntas de quiz: 3
- Subtemas: Empoderamiento de Individuos y Ciudadanos · 🌐 Nuevos Desafíos Globales · 📚 Los Cuatro Pilares de la Educación
- Reflexión: «Piensa en una actividad concreta del Clan de este año. ¿Qué pilar de la educación trabajó más? ¿Qué cambiarías para que también tocara Aprender a Vivir Juntos? Escribe la actividad por su tipo (salida, servicio, reunión), sin nombres.»

### 2. Cómo Aprendemos: Principios del Aprendizaje
- Secciones: 10 · preguntas de quiz: 3
- Subtemas: 🔬 Siete Principios del Aprendizaje · 🏫 Tipos de Educación · 🎯 El Programa de Jóvenes
- Reflexión: «Piensa en una sola actividad que podrías apoyar en la rama donde vas a servir. ¿Qué harías para que la eligieran ellos y no tú, y para que la hicieran en su equipo?»

### 3. El Método Scout: 8 Elementos Interactivos
- Secciones: 22 · preguntas de quiz: 4
- Subtemas: 1. Ley y Promesa Scout · 2. Aprender Haciendo · 3. Progresión Personal · 4. Sistema de Equipos · 5. Apoyo Adulto · 6. Marco Simbólico · 7. Naturaleza · 8. Participación Comunitaria · 🔗 Un Sistema Integrado
- Reflexión: «Piensa en una actividad reciente que hayas vivido en tu grupo scout. ¿Cuántos de los 8 elementos del Método Scout puedes identificar en esa actividad? ¿Hubo alguno que no estuvo presente? ¿Cómo podrías incluirlo?»

### 4. Sistema de Valores y Principios Scout
- Secciones: 13 · preguntas de quiz: 3
- Subtemas: 📜 Valores Universales del Movimiento Scout · 💡 Valores Inclusivos · 🌈 Espiritualidad, No Religión Específica · 🔄 Adaptación a los Rangos de Edad
- Reflexión: «¿Cómo puedes transmitir los valores scouts a los niños, niñas y jóvenes de la rama donde sirves sin caer en el adoctrinamiento? Describe una estrategia concreta basada en el ejemplo y la experiencia, no en la instrucción directa.»

### 5. Características que Definen al Movimiento
- Secciones: 15 · preguntas de quiz: 3
- Subtemas: 1️⃣ Un Movimiento · 2️⃣ Para Jóvenes · 3️⃣ Voluntario · 4️⃣ Abierto a Todos · Resumen de Características
- Reflexión: «En tu grupo scout, ¿consideras que se cumple la apertura a todos? ¿Hay barreras (económicas, sociales, culturales) que impidan el acceso de algunos jóvenes? ¿Qué podrías hacer como rover para ayudar a superarlas?»

### 6. El Movimiento Scout en la Sociedad
- Secciones: 13 · preguntas de quiz: 4
- Subtemas: 🚫 No Político · 🏛️ Independiente · 🛡️ Protección de la Identidad
- Reflexión: «Piensa en una institución que se relacione con tu Grupo, por su tipo (parroquia, colegio, junta de acción comunal, alcaldía). ¿Qué te pediría que pondría a prueba la independencia del Grupo, y a quién se lo llevarías?»

## Fuentes

Las del contenido original, auditado doctrinalmente el 21-09-2026 (ADR-075/076/077): *Características Esenciales del Movimiento Scout* (OMMS), la *Política Nacional de Programa de Jóvenes* y su *Modelo de Aplicación* 2026. Las correcciones de ese día están en `DECISIONES.md`. **La trazabilidad por afirmación sigue pendiente**: se completa en la entrega E6, al recortar el curso.
