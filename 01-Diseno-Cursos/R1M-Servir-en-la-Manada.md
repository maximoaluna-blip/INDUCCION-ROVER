# R1-manada · Servir en la Manada

> Diseño del curso (27-09-2026, ADR-094). JSON: `05-Generador-Cursos/borradores/servir-en-manada.json`. Spec §3 (molde común de los R1-rama). Construido **con lo que dejaron las auditorías de la E1** (ADR-091):
> - escenarios en vez de preguntas de memoria;
> - distractores que son errores reales, no imprudencias obvias;
> - anclaje en cada lección;
> - reflexiones sin nombres;
> - compromiso con fórmula;
> - la estrategia 2+1 vale para todos;
> - el Rover no cuenta como adulto.

## Ficha

| Campo | Valor |
|---|---|
| `courseId` | `servir-en-manada` |
| Ruta / nivel | Ruta 1 · Nivel 1 · **unidad Manada (rama Lobatos)** (`route: grupo`, `level: 1`, `branch: manada`) |
| Público | Rovers de 18 a 20 años que van a servir en la Manada de su Grupo |
| Duración | ~35 min: bienvenida y 5 lecciones |
| Fuente principal | ***Guía para el Dirigente de Manada*** (ASC, 2026, 69 pp.). Se citan **las páginas del PDF**, porque el índice impreso tiene otra numeración. Complementos: *Modelo de Aplicación* (proporción de adultos, p. 22) y *Política A Salvo del Peligro* (estrategia 2+1). |
| Recomendado antes | S1 y R1 |

## Gancho

> **«En la Manada, moverse no es desorden: es aprendizaje en acción.»**

Es cita literal de la Guía, p. 9. Al Rover que llega queriendo «poner orden» le cambia la mirada. Aparece en la bienvenida, en la idea central de la lección 2, en la lección 4 y en el cierre.

## Objetivos

1. **Describir** cómo son los niños y niñas de 7 a 10 años y qué implica eso para quien sirve con ellos.
2. **Distinguir** el marco simbólico (la Fantasía), el fondo motivador (*El Libro de las Tierras Vírgenes*) y los elementos propios de la Manada, sin mezclarlos con los de la Familia.
3. **Reformular** una indicación en lenguaje positivo, poniendo límites con firmeza y sin gritos.
4. **Apoyar** la vida de las seisenas y el Consejo de Roca sin quitarles la palabra a los lobatos.
5. **Aplicar** la estrategia 2+1 y la gestión del riesgo en las actividades de la Manada.

## Decisiones de diseño

- **Marco y fondo no se confunden.** Según la Guía (p. 30) y el GLOSARIO, el marco simbólico es la **Fantasía**, el fondo motivador es **El Libro de las Tierras Vírgenes** y el ambiente de referencia son los **relatos fantásticos**.
- **Los personajes de la Familia son de la Familia.** La Manada comparte el libro, pero Raksha, Papá Lobo, Chikai y los demás **se reservan para la Familia de Cachorros** (p. 31). Un Rover que viene de servir en Familia no debe mezclarlos.
- **Akela no se define como cargo.** La Guía lo nombra como personaje del libro (p. 30) y en la ceremonia de paso («es presentado a Akela por el Jefe de Grupo», p. 32), pero no dice qué dirigente lo encarna. El curso dice «los Viejos Lobos» (así llama la Guía a los dirigentes, p. 26 y 58) y no afirma quién es Akela.
- **A Salvo del Peligro:** la Guía de Manada no trae reglas propias de baño ni de contacto como la de Familia. Remite a la política y a la estrategia 2+1 (p. 64). El curso no inventa reglas: aplica la 2+1 y la gestión del riesgo (p. 64–65), y remite a *Servir en el Grupo*.

## Qué cambió el 08-12-2026 (piloto del voluntario novato)

Decisiones sobre el informe `docs/piloto-novato/2026-12-06-rover/informe.md` (registro en `decisiones.md` de esa carpeta). Aplicadas igual en el JSON; `contentVersion` 2026-12-08.
- **Descripción y objetivo 4 (H-14):** seisenas («sus pequeños grupos») y Consejo de Roca («donde los lobatos opinan y deciden», Guía p. 54) se glosan al aparecer.
- **L3 (H-15):** Gran Clamor e investidura se definen: «un elemento ceremonial que refuerza la unidad de la Manada y cobra especial fuerza en momentos como la investidura, cuando un niño o una niña ingresa oficialmente al Movimiento y a la Manada (p. 32)».
- **L5, P2 (H-06):** deja de evaluar una palabra suelta (aportar / convivir / escuchar) y pasa a una decisión: con los mismos tres lobatos hablando, darles la palabra a los demás porque la Guía busca que experimenten su capacidad de aportar (p. 54); distractores: «aprendan a dirigir la Manada» (lo que la cita niega) y cerrar con los tres para decidir a tiempo.
- **L6 (H-31):** sin cambio doctrinal; la lección dice expresamente lo que sorprende: «una adulta con dos menores también cumple la 2+1; lo que nunca la cumple es una persona adulta a solas con un solo menor» (Política p. 26; Guía p. 64).

## Lecciones

### 1 · Bienvenida (intro)
El gancho. La Manada tiene niños y niñas de 7 a 10 años, y sus dirigentes son los Viejos Lobos. Qué vas a lograr, y el recordatorio de hacer R1.

### 2 · Cómo son de 7 a 10 años (~6 min)
- **Anclaje:** la primera reunión, cuando nadie se queda quieto.
- **Fuentes (p. 9–11):**
  - un cuerpo que quiere moverse todo el tiempo;
  - una mente curiosa: «las explicaciones largas suelen perderlos»;
  - un corazón sensible que necesita seguridad;
  - una sola hermandad: los conflictos son normales, y el papel del adulto es no resolverlo todo sino mediar;
  - fantasía y juego;
  - «Tu ejemplo educa mucho más que cualquier explicación».
- **Reflexión:** cómo eras tú de lobato, o qué recuerdas de esa edad, y qué necesitabas de los adultos.
- **Quiz (2):** una explicación larga que pierde al grupo, y dos lobatos peleando por un turno.

### 3 · La Selva y sus símbolos (~7 min)
- **Fuentes:**
  - marco, fondo y ambiente (p. 30);
  - Mowgli, Baloo, Bagheera y Akela, que enseñan con sus acciones (p. 30);
  - los personajes reservados a la Familia (p. 31);
  - los elementos: el lema **«Siempre Mejor»**, el color amarillo, el lobo, la Flor Roja, el Cubil de la Manada, el Libro de Oro y el Gran Clamor (p. 29–32);
  - la **Ley de la Manada** (siete puntos) y la **Promesa** (p. 16);
  - el símbolo educa sin explicarse en exceso (p. 29);
  - el Viejo Lobo como «narrador que da vida al marco simbólico» (p. 58).
- **Qué sí le toca al Rover:** vivir la historia, usar los nombres de la Manada, no mezclar personajes de la Familia y preguntar antes de dar vida a un personaje.
- **Reflexión:** un personaje o un momento de la Selva que recuerdes de tu Manada, y por qué se te quedó.
- **Quiz (2):** un Rover que viene de Familia y llama «Raksha» a una dirigente de la Manada; y un Rover que confunde marco simbólico con fondo motivador.

### 4 · Aprenden moviéndose y jugando (~7 min)
- **Anclaje:** el «¡no corran!» que nadie escucha.
- **Fuentes:**
  - aprenden «viendo, tocando, probando y repitiendo»; equivocarse es parte del proceso (p. 9);
  - comunicación con los lobatos: lenguaje sencillo y positivo («Caminemos juntos para estar seguros»), apoyo visual y gestual, escucha emocional, momentos de expresión con tres preguntas, el juego como lenguaje (p. 59–60);
  - **firmeza con ternura**: voz tranquila, normas claras, consecuencias coherentes, trato respetuoso, «sin gritos, sin humillaciones y sin comparaciones» (p. 58–59).
- **Reflexión:** una frase en negativo que sueles usar, y cómo la dirías en positivo.
- **Quiz (2):** los lobatos que corren y chocan en el pasillo (qué frase en positivo), y un lobato que se burla de otro que perdió.

### 5 · Seisenas y Consejo de Roca (~6 min)
- **Anclaje:** en tu Clan, los equipos se arman por proyectos.
- **Fuentes:**
  - la seisena, unos seis lobatos, es una herramienta para acompañar mejor, y «la pertenencia real no está en la seisena: está en la Manada» (p. 26);
  - no hay líderes fijos y las funciones rotan (p. 26–27);
  - cambiar de seisena no debe ser una forma de huir de un conflicto (p. 26);
  - el **Consejo de Roca** es el principal espacio donde los lobatos opinan y deciden, y el adulto facilita, cuida el respeto y se asegura de que todos hablen (p. 54);
  - «El objetivo no es que dirijan la Manada, sino que experimenten su capacidad de aportar» (p. 54).
- **Reflexión:** una vez en que alguien de tu Clan tardó en hablar o fue ignorado. ¿Qué habrías hecho en un Consejo de Roca?
- **Quiz (2):** un lobato que quiere cambiarse de seisena porque pelea con otro, y un Consejo de Roca donde hablan siempre los mismos.

### 6 · Tu apoyo, paso a paso (~7 min)
- **Fuentes:**
  - la estrategia 2+1: al menos tres personas, también en las comunicaciones (Guía de Manada p. 64, que cita la política);
  - el botón «Me Pongo A Salvo del Peligro», en la web y en los QR de los sitios de reunión (p. 64);
  - gestión del riesgo en salidas y campamentos: identificar, evaluar, prevenir, responder y aprender, y «La gestión del riesgo no limita la aventura: la hace responsable» (p. 65);
  - proporción de adultos: no se enseña aquí; el curso remite a R1 (el Rover no cuenta).
- **Caso completo:** una salida al parque, de principio a fin.
- **Compromiso:** *«En la Manada voy a ___, y nunca voy a ___».*
- **Quiz (3):** evalúa la gestión del riesgo, no repite los casos de R1: un rastreo en un parque con lago (prevenir); una lobata que escribe al privado desde el celular de su mamá (2+1 en comunicaciones); un lobato que se perdió diez minutos (aprender, en la evaluación).

## Logros
1. Ojos de Lobato · 2. Voz de la Selva · 3. Firmeza con Ternura · 4. Todos en el Consejo · 5. Siempre Mejor.
