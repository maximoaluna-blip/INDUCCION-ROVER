# R1 · Servir en el Grupo

> Diseño del curso (27-09-2026, ADR-091). JSON: `05-Generador-Cursos/borradores/servir-en-el-grupo.json`. Spec §3.

## Ficha

| Campo | Valor |
|---|---|
| `courseId` | `servir-en-el-grupo` |
| Ruta / nivel | Ruta 1 «Servir en el Grupo» · Nivel 1 (`route: grupo`, `level: 1`, `branch: null`): es el curso común de la ruta, antes del de la rama |
| Público | Rovers de 18 a 20 años que van a servir en otra rama de su Grupo |
| Duración | ~35 min: bienvenida y 5 lecciones |
| Recomendado antes | S1 «El servicio Rover». No es requisito |
| Recomendado después | El curso de la rama donde va a servir (R1-familia, manada, tropa o comunidad) |

## Gancho

> **«En otra rama no llegas a mandar: llegas a sumar. Y sumar bien se prepara.»**

Frase del curso, no cita. Se enuncia en la bienvenida, se retoma en la lección 3 («apoyar no es dirigir») y cierra el curso.

## Objetivos

1. **Ubicar** la rama donde va a servir dentro del Grupo: sus edades, su unidad y quiénes la conducen.
2. **Distinguir** lo que hace un Rover que apoya de lo que le corresponde al dirigente.
3. **Acordar** su servicio con el Jefe de Grupo, el jefe de la rama y su propio Clan.
4. **Aplicar** lo básico de A Salvo del Peligro: la regla 2+1, qué hacer si alguien le revela algo, y cómo se reporta.
5. **Planear** su primera semana de servicio.

## Decisiones de diseño

- **No hay figura oficial vigente.** La *Guía de Clan* 2026 no regula el servicio del Rover en otra rama. La de 2018 sí (p. 49–50) y se usa **solo como antecedente**, diciendo que fue reemplazada. Por eso el curso habla de un **servicio acordado**, no de un cargo.
- **A Salvo del Peligro se enseña aquí mismo, escrito para un Rover**, porque el backend de Rover no puede verificar los cursos de Transversales. Los tres cursos de esa línea (`entornos-seguros-politica-asp`, `adulto-garante-entorno-seguro`, `mi-compromiso-entornos-seguros`) se **recomiendan** como profundización. La trazabilidad sigue las filas que Transversales ya auditó.
- **La regla 2+1 aplicada a un Rover** es una lectura prudente del curso, y así se presenta. La política habla de «personas adultas responsables», y el Rover es mayor de edad, pero en la rama donde sirve no es el responsable. De ahí la regla práctica: **nunca a solas con un niño, niña o joven, tampoco por chat.**
- **Reflexiones:** sin nombres, solo roles.

## Qué cambió el 08-12-2026 (piloto del voluntario novato)

Decisiones sobre el informe `docs/piloto-novato/2026-12-06-rover/informe.md` (registro en `decisiones.md` de esa carpeta). Aplicadas igual en el JSON; `contentVersion` 2026-12-08.
- **Descripción y objetivo 4 (H-10):** «A Salvo del Peligro» se glosa como «la política de la Asociación que protege a niños, niñas y jóvenes» (*Política Nacional A Salvo del Peligro*, dic-2025).
- **L2 (H-11):** el Equipo de Jefatura se resume como «el Jefe de Grupo con su Subjefe y los dirigentes de todas las ramas» (Reglamento de Grupos 6.2); la lista completa de cargos sale de la prosa.
- **L5 (H-03):** la aclaración de la otra «2+1» ya no la da por conocida: «la coevaluación de dos fortalezas y una mejora… Es otra cosa: la 2+1 de esta lección cuenta cuántas personas están presentes» (*Recursos Educativos para Dirigentes 2.0*, p. 6; GLOSARIO, «2+1 (dos acepciones)»).
- **L6, P1 (H-13):** los dos distractores dejan de ser promesas fáciles de descartar («tiene solución») y pasan a errores que la propia lección nombra: averiguar qué pasó («Tú no investigas», Política p. 29) y pedir consejo en el Clan («Ni tu Clan»). La correcta no cambia.

## Lecciones

### 1 · Bienvenida (intro)
El gancho, qué vas a lograr y qué **no** es este curso: no forma dirigentes ni habilita un cargo.

### 2 · El Grupo por dentro (~6 min)
- **Fuentes:**
  - las unidades y sus edades: Familia de Cachorros 5–6, Manada 7–10, Tropa 11–14, Comunidad 15–17 (*Modelo*, p. 19–21);
  - la unidad como «comunidad educativa básica» (p. 20);
  - el **Equipo de Jefatura de Grupo**: el Jefe de Grupo lo arma con el Subjefe, los Jefes y Subjefes de Rama y los Ayudantes (Reglamento de Grupos 6.2; GLOSARIO §A); el Jefe de Grupo nombra a los dirigentes de las ramas (Reglamento de Grupos 6.6.22);
  - **la proporción de adultos por unidad** (*Modelo*, p. 22). La cumplen los dirigentes, y el curso lo usa para mostrar que el apoyo del Rover **no reemplaza** a un dirigente.
- **Reflexión:** ¿qué sabes hoy de la rama donde quieres servir, y qué no sabes?
- **Quiz (2):** qué unidad corresponde a una edad, y si un Rover cuenta para la proporción de adultos.

### 3 · Apoyar no es dirigir (~7 min)
- **Fuentes:**
  - el antecedente de 2018 (p. 50): el servicio en otra rama **no implica** asumir la responsabilidad de la rama ni la calidad de dirigente;
  - los *Ayudantes y Auxiliares de Jefatura* son adultos del Equipo de Jefatura (Reglamento de Grupos 6.16). El Rover que sirve no es uno de ellos;
  - acompañar la progresión es función del dirigente (*Guía de Clan* 2026, p. 43; ADR-087).
- **Qué sí:** apoyar actividades que planean los dirigentes, aportar lo que sabes, animar, cuidar, observar y comentar con el dirigente.
- **Qué no:** quedar a cargo de la unidad, sancionar, llevar la progresión de alguien, o comunicarte a solas con un niño, niña o joven.
- **Reflexión:** una situación en que un apoyo bien intencionado pudo quitarle protagonismo a los niños o al dirigente.
- **Quiz (2):** un caso de límite (un lobato pide que el Rover le firme una etapa) y la diferencia entre aportar y decidir.

### 4 · Cómo se acuerda tu servicio (~6 min)
- **Fuentes:**
  - el Jefe de Grupo conduce el Equipo de Jefatura y nombra a los dirigentes (Reglamento de Grupos 6.2 y 6.6.22), así que tu servicio empieza por él;
  - la responsabilidad voluntaria se hace pública en la **carta constitutiva** del Clan (*Guía de Clan* 2026, p. 28);
  - antecedente de 2018 (p. 50): las condiciones las establece claramente el Jefe de Grupo, en concertación con el Jefe de Clan y los jefes de las ramas.
- **El acuerdo, en cinco preguntas:** qué vas a hacer, con qué rama, qué días y por cuánto tiempo, a quién le reportas, y cuándo lo revisan. Las cinco preguntas son una **herramienta del curso**, no una norma, y así se dice.
- **Reflexión:** ¿cuál de las cinco preguntas te costaría más responder hoy, y por qué?
- **Quiz (2):** con quién se empieza el acuerdo y qué pasa cuando el acuerdo no dice cuándo se revisa.

### 5 · A Salvo del Peligro: lo que no se negocia (~8 min)
- **Fuentes (Política Nacional A Salvo del Peligro, dic-2025, Acuerdo C.S.N. 657):**
  - la corresponsabilidad de **todos los adultos y jóvenes**, la obligación de informar, derivar o reportar, y que **no cabe guardar secretos** (p. 21);
  - la **estrategia 2+1**: al menos tres personas presentes, dos adultos responsables y un menor, o un adulto y dos menores, también en las comunicaciones (p. 26);
  - los entornos en línea: contacto en plataformas digitales y publicación de imágenes (p. 26);
  - la función del adulto **no es investigativa** (p. 29);
  - el botón **«Me Pongo A Salvo del Peligro»** en la página de Scouts de Colombia es la ruta oficial de reporte (p. 44);
  - en los eventos se exige el curso o módulo oficial de A Salvo del Peligro a los adultos voluntarios y equipos de servicio (p. 33).
- ***Guía de Prevención y Atención del Daño* (2021), p. 22, ante una revelación:** no presionar, no interrumpir, no juzgar, no inventar lo que no sabes, respetar la privacidad salvo cuando hay que activar la ruta.
- **Regla práctica del curso:** nunca a solas con un niño, niña o joven, tampoco por chat. Ante cualquier señal, al dirigente de la rama de inmediato, y el reporte por la ruta oficial.
- **Reflexión:** ¿qué canales usas hoy para hablar con los niños o jóvenes de la rama, o con sus familias? ¿Cuál tendrías que cambiar?
- **Quiz (2):** un niño le cuenta algo al Rover y le pide que no le diga a nadie; y un caso de chat privado.

### 6 · Tu primera semana, y tu compromiso (~5 min)
- **Recomendaciones del curso (se presentan como tales):**
  - antes de la primera reunión, conversar con el jefe de la rama;
  - la primera vez, observar más que hablar;
  - conocer el marco simbólico de la rama (el curso de la rama);
  - acordar una señal de revisión a las cuatro semanas.
- **Compromiso (certificado):** *«Voy a servir en __________. Antes de __________ voy a conversar con __________ (el Jefe de Grupo / el jefe de la rama) para acordar __________.»*
- **Quiz (2):** qué conviene hacer en la primera reunión y para qué sirve la revisión a las cuatro semanas.

## Logros
1. Mapa del Grupo · 2. Sumar sin mandar · 3. Servicio acordado · 4. Guardián del entorno · 5. Listo para servir.
