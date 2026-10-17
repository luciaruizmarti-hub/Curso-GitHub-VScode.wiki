## Instalación
Descargué Git desde `https://git-scm.com`. Mi versión es la 2.53.0.windows.1, esto lo comprobé con `git --version` con la consola de Git Bash. 
Dejé las opciones por defecto, salvo el editor que viene por defecto que lo cambié al de Visual Studio Code.

## Configuración
- `git config --global user.name "luciaruizmarti-hub"` → indica quién eres en los commits.
- `git config --global user.email "lucia.ruiz.marti@ces-vegamedia.es"` → el email asociado a tus commits.

## Uso
| Comando | Qué hace |
|---|---|
| `git init` | Crea un repositorio nuevo en la carpeta del proyecto (la carpeta oculta `.git`) para que Git empiece a rastrear los cambios. |
| `git status -s` | Muestra de forma resumida el estado de los archivos: `??` sin seguimiento, `A` añadido, `M` modificado. |
| `git add <archivo>` | Pasa un archivo concreto al área de ensayo (staging area), preparado para el commit. |
| `git add .` | Pasa todos los archivos nuevos y modificados del proyecto al área de ensayo. |
| `git commit -m "mensaje"` | Guarda en el repositorio local una instantánea de lo que hay en el área de ensayo, con una descripción. |
| `git commit -am "mensaje"` | Hace `add` y `commit` a la vez, pero solo de archivos que Git ya rastrea (no incluye archivos nuevos). |
| `git log --oneline` | Lista el historial de commits en una línea cada uno, con su código y descripción. |
| `git reset --hard <código>` | Vuelve el proyecto al estado de un commit anterior. Ojo: se pierden los commits posteriores. |
| `git push -u origin main` | Sube los commits locales a GitHub. |
| `git pull` | Trae a local los cambios hechos en GitHub. |


## Mi flujo de trabajo
1. Modifico el archivo de las funciones y añado la función `sumaLucia` desde Visual Studio Code.
2. En la raíz del proyecto creo las carpetas `.github/workflows/` y dentro el archivo `ci.yml` con su respectivo código
3. Añado los cambios (equivalente a `git add` en la consola de Git) y hago un `commit and push`.
(equivalente a `git commit -m "mensaje"` y `git push` en Git) con el titulo de `CI añadidas por Lucia`.
6. Compruebo en GitHub que se ha subido y también que el flujo de trabajo está bien.
7. Rompo la función `sumaLucia()`y repito el procedimiento anterior.
8. Lo soluciono y hago los mismo.


## Un problema que tuve
El único problema que tuve fue que me equivoqué al nombrar la carpeta `.github` y no me salía el `Actions` correctamente. 
Simplemente volví a hacer el trabajo pero ahora con el nombre de la carpeta correcto
