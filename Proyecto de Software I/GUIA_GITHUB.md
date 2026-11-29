# Guía de GitHub para Proyecto de Software I

## Dónde trabajar

Carpeta local: `C:\Users\FIGUEROA\Desktop\Proyecto de Software I`.

Repositorio: https://github.com/ElMachoProgramador/Proyecto-de-Software-1

La carpeta está conectada con ese repositorio mediante el remoto `origin`. `main` es la rama principal. `practica/configuracion-y-guia` es la rama preparada para esta primera solicitud de cambios.

En GitHub se muestra el contenido versionado de la carpeta; no aparece la ruta completa de Windows. GitHub no sincroniza cada cambio de forma automática. Guardar un archivo, registrar un commit y subirlo son pasos distintos.

`login.html` es el archivo vacío que ya existía en la carpeta. Todavía no hay un formulario de login ni una lista de tareas JavaScript. Esta práctica prepara el flujo de trabajo; no implementa esas funciones.

## Las palabras del docente

- **Repositorio:** proyecto con archivos e historial de cambios.
- **Rama o branch:** espacio para trabajar sobre un cambio sin modificar directamente `main`.
- **Commit:** una versión guardada con una descripción, por ejemplo «Agregar formulario de login».
- **Push:** enviar tus commits de la carpeta a GitHub.
- **Pull:** traer a la carpeta los cambios que ya están en GitHub.
- **Issue:** ficha para anotar una tarea, una mejora o un error. Ejemplo: «Crear formulario de login».
- **PR o pull request:** solicitud para revisar e integrar los cambios de una rama en otra, normalmente en `main`.
- **Merge:** integrar una PR. Crear la PR no significa que ya esté integrada.

Un issue describe qué hay que hacer; la PR presenta los archivos modificados para hacerlo. Un issue no sube archivos ni conecta la carpeta con GitHub.

## Trabajar sin usar la consola

Puedes usar GitHub Desktop, que está instalado en este computador.

1. Abre GitHub Desktop. Si la carpeta no aparece, usa **File > Add local repository**, selecciona esta carpeta y pulsa **Add repository**.
2. Revisa **Current repository** para confirmar que estás en el proyecto correcto.
3. Antes de empezar una nueva tarea, cambia a `main` en **Current branch** y pulsa **Fetch origin**. Si aparece **Pull origin**, úsalo para traer los cambios.
4. Crea una rama con **Current branch > New branch**. Ejemplos: `funcion/login` o `funcion/lista-tareas`.
5. Edita los archivos de esta carpeta con tu editor y guárdalos.
6. Regresa a GitHub Desktop. En **Changes**, revisa qué archivos cambiaron. Escribe un resumen y pulsa **Commit to...** con el nombre de tu rama.
7. Pulsa **Publish branch** si la rama es nueva, o **Push origin** si ya está publicada.
8. Usa **Preview Pull Request** y **Create Pull Request**. Se abrirá GitHub para revisar y enviar la solicitud. Elige `main` como destino y tu rama como origen.
9. Revisa **Files changed** en la PR. Cuando el cambio esté listo y corresponda integrarlo, utiliza **Merge pull request** en GitHub.
10. Regresa a `main` en GitHub Desktop y trae los cambios con **Fetch origin** y **Pull origin**. Así la carpeta tendrá la versión integrada.

Si una PR ya fue creada, los nuevos commits que subas a esa misma rama se agregan a esa PR mientras siga abierta.

## Si editas desde la página de GitHub

Usa el botón del lápiz para editar un archivo. Para practicar con PR, guarda el cambio en una rama nueva y crea la solicitud. Después de integrarla, descarga el cambio en tu computador con GitHub Desktop. No edites el mismo archivo simultáneamente en la web y en el computador sin sincronizar primero.

## Ejemplo con el login y la lista de tareas

1. Anota la tarea «Crear formulario de login» en un issue si necesitas planificarla.
2. Crea la rama `funcion/login` desde `main` actualizado.
3. Desarrolla y comprueba `login.html` y los archivos que necesite.
4. Guarda un commit y súbelo.
5. Crea la PR «Agregar formulario de login» y relaciona el issue, si existe.
6. Revisa e integra la PR. Luego actualiza tu `main` local.
7. Para la lista de tareas, repite el proceso en otra rama, por ejemplo `funcion/lista-tareas`.

Un formulario HTML por sí solo no autentica usuarios: el funcionamiento del acceso debe desarrollarse y comprobarse aparte.

## Importante para este proyecto

El código y los documentos anteriores de EmpleaPutumayo siguen en la unidad H:. Esta conexión no los copia automáticamente a esta carpeta ni los publica. Solo se suben los archivos que se hayan agregado y confirmado en este repositorio.

Los archivos ignorados por `.gitignore`, como bases de datos locales o configuraciones `.env`, no se agregan en los commits nuevos por defecto.

## Referencias

- Añadir una carpeta existente a GitHub Desktop: https://docs.github.com/en/desktop/adding-and-cloning-repositories/adding-a-repository-from-your-local-computer-to-github-desktop
- Issues: https://docs.github.com/es/issues/tracking-your-work-with-issues/learning-about-issues/about-issues
- Crear una PR desde una rama: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request
