# S1 · El servicio Rover

> Diseño del curso (27-09-2026, ADR-091). El JSON `05-Generador-Cursos/borradores/servicio-rover.json` es su traducción. Spec: `docs/superpowers/specs/2026-09-27-rover-ruta-servicio-design.md` §3.

## Ficha

| Campo | Valor |
|---|---|
| `courseId` | `servicio-rover` |
| Ruta / nivel | **Tronco común** · Nivel 1 (`route: tronco`, `level: 1`, `branch: null`): es el primero de la plataforma y lo comparten las dos rutas |
| Público | Rovers de 18 a 20 años de la Regional Valle del Cauca |
| Duración | ~35 min: bienvenida y 5 lecciones de 5 a 7 min |
| Certificado | «EL SERVICIO ROVER». Acredita haber cursado; no nombra ningún cargo |
| Recomendado antes | Nada. Es la puerta de entrada |

## Gancho (patrón 6.1)

> **«Servir no es algo que el Rover hace cuando le sobra tiempo: es una actitud permanente de vida.»**

La segunda mitad es cita literal de la *Guía de Dirigente de Clan* 2026, §6.4, p. 33, fila «Servir». Se enuncia en la bienvenida, se retoma en la lección 4 («el servicio no es un extra de tu progresión») y cierra el curso.

## Objetivos (verbos medibles)

1. **Explicar** por qué «Servir» es el lema de la rama y cómo se conecta con la ciudadanía activa, que es su marco simbólico.
2. **Distinguir** una acción espontánea, un servicio social y un servicio como proyecto, y reconocer qué es un servicio prolongado.
3. **Elegir** el escenario de su servicio (el Grupo o la comunidad) sabiendo qué ruta de la plataforma le corresponde.
4. **Ubicar** su servicio dentro de su PARCE, con sus Vivencias Rovers y sus competencias terminales.
5. **Formular** un compromiso de servicio que respete sus compromisos con el Clan.

## Decisiones de diseño

- **Honestidad sobre el servicio en el Grupo.** La *Guía de Clan* 2026 **no describe** una figura para el Rover que sirve en otra rama (se buscaron las 118 menciones de «servicio» en la política 2026). El curso lo dice así y **no inventa un cargo**: el servicio se acuerda con el Grupo. La guía de 2018 se cita **como antecedente**, diciendo que fue reemplazada.
- **Las dos rutas son organización de esta plataforma, no doctrina.** Se dice explícitamente.
- **Patrón 6.2:** variante B (apertura narrativa y luego la cita). Las citas son cortas y van en `blockquote`, porque Rover no tiene `policy-quote`.
- **Reflexiones:** ninguna pide nombres. Hablan de roles («tu dirigente de Clan») y de situaciones.

## Qué cambió el 08-12-2026 (piloto del voluntario novato)

Decisiones sobre el informe `docs/piloto-novato/2026-12-06-rover/informe.md` (registro en `decisiones.md` de esa carpeta). Aplicadas igual en el JSON; `contentVersion` 2026-12-08.
- **Descripción y objetivo 4 (H-07):** «PARCE» se glosa la primera vez: «tu progresión personal como Rover / en el Clan» (*Guía de Clan* 2026, §4.2).
- **L1 y L2 (H-09):** la *Guía de Dirigente de Clan* se presenta como «la guía oficial de la Asociación para quienes acompañan a los Clanes», y el *Modelo de Aplicación* como «el documento oficial que explica cómo se vive el Programa de Jóvenes en cada rama» (*Modelo* DNPJ-2026-024, portada).
- **L2 (H-02):** la carta constitutiva se define al aparecer: «el documento donde el Clan escribe sus acuerdos, deberes y derechos» (*Guía de Clan* 2026, §6.4, tabla de elementos de identidad, p. 31 del PDF).
- **L4 (H-20):** se mantiene la aclaración del ADR-141 (la Guía anuncia seis y describe cuatro), pero dicha para el lector: «No te falta nada… Esta plataforma trabaja con esas cuatro». La caja «Hoy, en esta plataforma» deja de decir que los cursos de herramientas «se están preparando»: los tres están activos en `cursos.json`.

## Lecciones

### 1 · Bienvenida (intro, sin quiz)
- El gancho, qué es esta plataforma (regional, del Valle, solo para Rovers) y las dos rutas.
- Objetivos del curso.
- Una aclaración: el curso **no forma dirigentes** ni da un cargo, y sirve para cualquier servicio.

### 2 · «Servir» es el lema (~6 min)
- **Idea central:** el servicio no es una actividad más del Clan, es la forma en que el Rover vive su ciudadanía.
- **Fuentes:**
  - lema «Servir»: *actitud permanente de vida* (*Guía de Clan* 2026, p. 33);
  - marco simbólico, la **Ciudadanía Activa** (p. 31, §6.1);
  - *«La materialización de la Ciudadanía Global es a través del servicio»* (p. 31, §6.2);
  - el Clan como *«comunidad de afianzamiento y servicio»* (*Modelo de Aplicación*, p. 21);
  - la Rama Rover y su *«compromiso con el servicio a la sociedad»* (*Modelo*, p. 19).
- **Reflexión:** una vez en que tu Clan hizo algo por otros. ¿Fue actividad o fue servicio? ¿Qué lo hizo una cosa u otra?
- **Quiz (2):** una de aplicación (el mismo hecho, visto como actividad o como actitud) y una de comprensión (la relación entre servicio y ciudadanía activa). Distractor con la idea vieja: «el servicio es lo que se hace en el día de la buena acción».

### 3 · Formas de servir (~7 min)
- **Idea central:** no todo servicio es igual. Hay acciones espontáneas, servicios que se planean y servicios que buscan un cambio duradero con la comunidad.
- **Fuentes:**
  - la buena acción (acción aislada, sin planificación), el servicio social (planeado, para beneficio de un grupo, sin involucrar activamente a los beneficiarios) y el servicio como proyecto (cambios planificados **con** la comunidad, para que continúe cuando los Rovers se retiren): *Guía para el Dirigente de Clan* 2018, p. 48–49, citada **como antecedente**;
  - «no es asistencia social, sino aprendizaje mediante proyectos de promoción humana» (2018, p. 48);
  - el servicio empieza por los núcleos sociales más cercanos (2018, p. 48);
  - la política vigente habla de **«servicios prolongados»** (*Modelo*, p. 21) y pone las **«experiencias de servicio prolongado»** en el nivel de profundización (*Modelo*, p. 49).
- **Reflexión:** un servicio que conozcas, de tu Clan o de tu Grupo. ¿Era para la comunidad o con la comunidad? ¿Qué habría hecho falta para que siguiera sin ustedes?
- **Quiz (2):** un caso para clasificar y la diferencia entre «para» y «con». Distractor con la idea vieja: «servir es ayudar a quien lo necesita, sin preguntarle».

### 4 · ¿Dónde vas a servir? (~6 min)
- **Idea central:** esta plataforma organiza el servicio en dos escenarios. **Servir en el Grupo** es apoyar en otra rama, de la Familia de Cachorros a la Comunidad. **Servir en la comunidad** es hacerlo con las iniciativas de Mundo Mejor.
- **Fuentes:**
  - edades de las secciones: Cachorros 5–6, Lobatos 7–10, Scouts 11–14, Nómadas 15–17, Rovers 18–20 (*Modelo*, p. 19);
  - «el servicio desde lo pequeño» como inspiración (*Guía de Clan* 2026, p. 31);
  - Scouts por los ODS, **seis iniciativas** con sus desafíos (*Guía de Clan* 2026, p. 61);
  - Mundo Mejor y sus áreas (*Manual de Implementación Marco de Mundo Mejor*, p. 9).
- **Honestidad:** la *Guía de Clan* 2026 no regula el servicio del Rover en otra rama. Por eso **no es un cargo**: es un servicio que se acuerda con el Grupo. Se aclara también que las dos rutas son la forma en que esta plataforma organiza sus cursos.
- **Reflexión:** ¿dónde te imaginas sirviendo: con qué edad y en qué escenario? ¿Por qué ahí?
- **Quiz (2):** qué ruta corresponde a cada caso, y que servir en el Grupo no convierte al Rover en dirigente.

### 5 · El servicio en tu PARCE (~6 min)
- **Idea central:** tu servicio no es un extra de tu progresión. Puede ser una de tus Vivencias Rovers y desarrollar tus competencias terminales.
- **Fuentes:**
  - el PARCE (*Proceso Autónomo del Rover en Competencias para su Evolución*): el Rover lo co-construye como dueño «de la canoa que rema» (*Guía de Clan* 2026, p. 24);
  - las oportunidades de aprendizaje, que en el PARCE se llaman **Vivencias Rovers** (p. 43), incluyen *«proyectos de servicio comunitario»* (p. 42);
  - la competencia terminal **Trascendencia**: *«realizando actos de servicio desinteresado para el beneficio de la comunidad»* (p. 42);
  - los niveles de exploración, aplicación y profundización (p. 44) y las fases RC, RP, RT y BP (p. 45–46);
  - en el nivel de profundización, el dirigente **enlaza** con redes y oportunidades (*Modelo*, p. 49).
- **Reflexión:** una competencia de tu PARCE que tu servicio podría ayudarte a desarrollar. ¿Cómo lo verías tú mismo?
- **Quiz (2):** qué nombre toman las oportunidades de aprendizaje en el PARCE, y qué papel tiene el Rover en su progresión (dueño, no ejecutor).

### 6 · El Clan va primero, y tu compromiso (~6 min)
- **Idea central:** el servicio es voluntario, se acuerda y no reemplaza la vida del Clan.
- **Fuentes:**
  - la responsabilidad «voluntariamente adquirida» se establece públicamente en la **carta constitutiva** del Clan (*Guía de Clan* 2026, p. 28);
  - antecedente de 2018 (p. 50): la prioridad es de las acciones del Rover con su equipo o su Clan, y nadie puede obligarlo a servir;
  - el liderazgo como servicio al bien común (*Guía de Clan* 2026, p. 28).
- **Reflexión:** qué compromisos tiene hoy tu Clan contigo, y cuánto tiempo real tienes para servir sin descuidarlos.
- **Quiz (2):** dónde se hace público un compromiso de servicio (la carta constitutiva) y qué hacer si el servicio choca con el Clan.
- **Compromiso (certificado):** *«Mi servicio va a ser __________, en __________. Lo voy a conversar primero con __________ (mi dirigente de Clan, mi Jefe de Grupo…) antes de __________.»*

## Logros
1. Lema vivo · 2. Sabe servir · 3. Escenario elegido · 4. Dueño de su canoa · 5. Compromiso de servicio.

## Validación contra el marco
Andragogía (Knowles), adaptada a un joven de 18 a 20 años: cada lección dice **para qué** sirve y parte de la experiencia de Clan del Rover. Las lecciones duran de 5 a 7 minutos. Los quizzes son de aplicación y comprensión, y cada uno tiene un distractor con la idea vieja. El curso cierra con un compromiso que se puede conversar con el Clan.
