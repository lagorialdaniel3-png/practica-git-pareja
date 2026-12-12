# Entrega: Git en pareja

## Pareja y repositorio

- **Integrante A:** Daniel Lago Rial
- **Usuario de GitHub de A:** `@lagorialdaniel3-png`
- **Integrante B:** Celia Sanmartín Chapela 
- **Usuario de GitHub de B:** `@cecesc`
- **Repositorio compartido:** https://github.com/lagorialdaniel3-png/practica-git-pareja.git


## Pull requests

| Propuesta | Enlace | Autoría | Revisión | Resultado |
| --- | --- | --- | --- | --- |
| Saludo B (primera en integrarse) | https://github.com/lagorialdaniel3-png/practica-git-pareja/pull/2 | B | A |Integrada mediante merge commit (`bd0992d`) |
| Saludo A y resolución | https://github.com/lagorialdaniel3-png/practica-git-pareja/pull/1 | A | B |Conflicto resuelto en la rama de A, revisada e integrada (`3dc264a`)|
| Mejora propia del reto final | https://github.com/lagorialdaniel3-png/practica-git-pareja/pull/3 | B | A |Cambio a color verde ciano (#93C6B7) revisado e integrado mediante merge commit (`b5ee87f`) |


## Evidencias explicadas

### 1. Push de A rechazado sin conflicto posterior

![Push de A rechazado](evidencias/01-push-rechazado.png)

- **Explicación:** Daniel (A) intentó subir su cambio en `index.html` con `git push origin main`, pero Git rechazó la subida con el aviso `fetch first`. Esto pasó porque Celia (B) ya había subido antes su cambio de fondo en `style.css` y nuestro historial local estaba desactualizado respecto al de GitHub.


### 2. Conflicto de color antes de resolver

![Marcas del conflicto y estado](evidencias/02-conflicto-color.png)

![Estado del conflicto](evidencias/02-conflicto-color-status.png)

- **Explicación:** Celia (B) intentó subir su cambio pero Git lo rechazó. Al ejecutar `git pull --no-rebase origin main` para traer los cambios de Daniel, nos saltó un conflicto en `style.css` porque ambos cambiamos el mismo color. En las capturas se ve cómo `git status` avisa de que el archivo está modificado por los dos y al abrirlo en nano aparecen las marcas comparando nuestro código (`#059669`) con el suyo (`#7c3aed`).



### 3. Integración de las ramas del nivel 2

![Gráfico de ramas](evidencias/03-grafico-ramas.png)

- **Explicación:** En el gráfico del historial (`git log --oneline --graph --decorate --all`) sacado desde el terminal de Celia (B), se ve cómo integramos en `main` primero la rama `mejora/movil` y después `mejora/pie`, quedando registrados los dos commits de merge (`--no-ff`) en orden.



### 4. Conflicto de la PR de A y revisión de la resolución

![Conflicto del saludo](evidencias/04-conflicto-saludo.png)

![Revisión posterior a la resolución](evidencias/05-revision.png)

**Enlace al comentario o revisión:** https://github.com/lagorialdaniel3-png/practica-git-pareja/pull/1


- **Explicación:** Al intentar traer `origin/main` a la rama `propuesta/saludo-a`, a Daniel (A) le saltó un conflicto en `script.js` porque ya se había integrado la PR de Celia. Tras acordar juntos el saludo final y subir la corrección, Celia revisó el cambio en GitHub, dejó un comentario aprobándolo e integró la PR.



### 5. Resultado final y sincronización

![Web final](evidencias/06-web-final.png)

![Comprobación de A](evidencias/07-estado-a.png)

![Comprobación de B](evidencias/08-estado-b.png)

- **Explicación:** En el navegador comprobamos que la web funciona y mantiene todos los cambios que fuimos sumando (descripción, colores, pie de página, vista móvil y saludo conjunto). En las capturas de los dos terminales se ve con `git status` que no quedan cambios pendientes y que tanto Daniel como Celia tenemos exactamente el mismo hash en `git rev-parse HEAD`.

**Incidencia resuelta antes del reto:** Al sincronizar los repositorios antes de la PR final detectamos una diferencia entre nuestro `main` local y el remoto, por lo que realizamos una integración creando el commit de mezcla `d30508c` para dejar ambas ramas alineadas.



## Respuestas razonadas

### Pregunta 1. Rechazo sin conflicto

¿Por qué se rechazó el push de A si no habíais editado el mismo archivo? ¿Qué hicieron `fetch`, `merge` y `push`? ¿Qué permitió observar `log`?

- **Redacta:** Daniel
- **Revisa:** Celia
- **Respuesta:** Git rechazó mi subida porque Celia ya había subido su commit antes y el repositorio de GitHub tenía cambios nuevos que yo aún no había descargado. Aunque hubiéramos tocado archivos distintos (`index.html` y `style.css`), Git bloquea el `push` por seguridad para no pisar el historial remoto. Con `git fetch origin` actualicé la información de lo que había en GitHub sin tocar mis archivos; con `git merge origin/main` junté su cambio con el mío automáticamente (sin conflicto al ser archivos diferentes); y con `git push` ya pude subir el resultado combinado. El comando git log me permitió ver gráficamente cómo las dos líneas de commits se bifurcaban y volvían a unirse en un commit de mezcla.

### Pregunta 2. Conflicto de contenido

¿En qué se diferencia este caso del anterior? ¿En qué momento apareció el conflicto: al hacer push o al integrar? ¿Qué papel tuvieron `add` y `commit` al resolverlo?

- **Redacta:** Celia
- **Revisa:** Daniel
- **Respuesta:** La diferencia respecto al caso anterior es que aquí los dos editamos exactamente la misma línea de `style.css` (la variable `--color-principal`), por lo que Git no podía saber qué color elegir. El conflicto no apareció al hacer `push` (ahí solo me rechazó la subida por estar desactualizada), sino al intentar integrar con `git pull --no-rebase origin main`. Una vez que borramos las marcas y dejamos el color acordado (`#b45309`), `git add` sirvió para avisar a Git de que el conflicto ya estaba solucionado, y `git commit` cerró la fusión pendiente guardando la decisión en el historial.



### Pregunta 3. Trabajo en ramas

¿Por qué subir una rama no cambió `main`? ¿A qué rama afectó cada merge? ¿Para qué sincronizó A su `main` antes de integrar el pie?

- **Redacta:** Daniel
- **Revisa:** Celia
- **Respuesta:** Subir una rama con `git push -u origin ...` no modifica `main` porque una rama es simplemente un puntero independiente hacia una línea de trabajo distinta; en GitHub se crea esa rama nueva pero `main` sigue apuntando al commit anterior. Cada `git merge` afecta únicamente a la rama en la que estábamos situados en ese momento (`main`), incorporando dentro de ella los commits de `mejora/movil` y `mejora/pie`. Tuve que sincronizar mi `main` antes de integrar el pie para traer primero la mejora móvil que ya había subido Celia y evitar que mi `main` estuviera por detrás del remoto.


### Pregunta 4. Pull requests y revisión

¿Qué diferencia hay entre hacer push de una rama, abrir una PR, aprobarla e integrarla? ¿Por qué fue necesario probar y revisar el resultado de la resolución antes de integrar la PR de A?

- **Redacta:** Celia
- **Revisa:** Daniel
- **Respuesta:** Hacer `push` de una rama solo sube tus commits a GitHub; abrir una PR crea un espacio para proponer esos cambios y revisarlos; aprobarla (`Approve`) significa que la otra persona da el visto bueno tras revisar el código, pero sin tocar aún la rama principal; e integrarla (`Merge`) es el paso final que incorpora de verdad esos cambios a `main`. Fue necesario volver a probar la web y revisar el código después de que Daniel resolviera el conflicto en `propuesta/saludo-a` porque editar marcas de conflicto a mano puede romper el código o dejar errores, y así nos aseguramos de que el saludo conjunto funcionaba antes de meterlo en `main`.


### Pregunta 5. Comparar formas de colaborar

Comparad el trabajo directo en `main`, las ramas con merge local y las PR. ¿Qué errores ayuda a detectar cada forma de trabajo? ¿Cuál elegiríais para un proyecto con más personas y por qué?

- **Redacta:** Daniel
- **Revisa:** Celia
- **Respuesta:** Trabajar directo en `main` es rápido para cambios mínimos, pero te bloquea con rechazos constantes y mete código sin que nadie lo revise. Usar ramas con merge local permite separar tareas sin molestarse, pero sigue faltando un filtro previo antes de publicar en `main`. Las Pull Requests suman un espacio de revisión donde la otra persona lee el código y lo prueba antes de integrarlo, lo que ayuda a detectar fallos de lógica, conflictos mal resueltos o código roto. Para un proyecto con más personas elegiríamos siempre trabajar con ramas y Pull Requests, porque ordena el trabajo en paralelo y garantiza que ningún cambio llegue a `main` sin haber sido revisado por otro compañero.





## Reflexiones individuales

### Integrante A

Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:
- **Duda:** Mi mayor duda estuvo en el nivel 3 al revisar la PR de Celia: no entendía cómo probar su código en mi máquina virtual sin mezclar sus cambios con los míos ni ensuciar mi rama propuesta/saludo-a, y tampoco tenía claro si el conflicto del saludo debía resolverlo directamente en main o en mi rama.

- **Cómo lo investigué y resolví:** Ejecuté `git switch --detach origin/propuesta/saludo-b` y comprobé con `git branch` cómo Git me dejaba inspeccionar ese commit aislado sin tocar mis ramas, volviendo luego a lo mío con `git switch propuesta/saludo-a`. Para el conflicto, seguí el flujo de traer `origin/main` a mi rama (`git merge origin/main`), acordar el saludo en `script.js` y subirlo a `propuesta/saludo-a` para que Celia lo revisara.

- **Qué haría para colaborar mejor:** Revisar siempre el diff completo en GitHub y probar los cambios en local antes de aprobar una PR (incluso si parece un cambio pequeño) y coordinarnos antes de hacer merges a `main` para no pisarnos.



### Integrante B

Un error o dificultad real, cómo lo investigué y qué haría para colaborar mejor. Si no hubo errores adicionales, una duda y cómo la resolví:

• **Error o dificultad real / duda:** Tuve varios bloqueos: primero, al hacer mi primer `push` GitHub me lo rechazó con el error `GH007` por tener configurado mi correo personal en lugar del `noreply`; luego al principio me costó entender por qué Git rechazaba subidas si habíamos editado archivos distintos o cómo interpretar las marcas de conflicto (`<<<<<<< HEAD`); y al montar el Markdown de entrega me llevó tiempo filtrar tantas capturas de terminal y cuadrar sus rutas relativas para que se vieran bien en GitHub.

  ![Error GH007](evidencias/Muestra-error-GH007.png)

• **Cómo lo investigué y resolví:** Para entender los conflictos me fijé en que `HEAD` apunta siempre a la rama en la que estoy situada y usé `git log --oneline --graph --decorate --all` para ver el historial completo. Para el Markdown organicé todas las imágenes seleccionadas en `evidencias/` con nombres claros y comprobé la vista previa antes de subir la PR.

• **Qué haría para colaborar mejor:** Comprobar toda la configuración inicial de identidad y permisos antes de empezar a programar en equipo y dejar descripciones bien detalladas en cada Pull Request para que la otra persona sepa exactamente qué probar. Avisarnos siempre antes de integrar cambios a main y acostumbrarnos a revisar con `git status` y `git branch` en qué rama estamos situados antes de empezar a editar o hacer commit.
## Comprobación de la pareja

- [X] Hemos comprobado que todos los enlaces y las imágenes funcionan en GitHub.
- [X] No hay credenciales, contraseñas ni datos personales innecesarios en las capturas.
- [X] Se ven aportaciones y revisión de ambas personas.
- [X] B ha resuelto el conflicto de color y A el del saludo; la pareja ha revisado el resultado.
- [X] La PR del reto final está integrada y contiene descripción, prueba y revisión concreta.
- [X] Hemos probado la web final.
