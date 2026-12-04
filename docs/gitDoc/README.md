# Manual rápido de Git y GitHub

Guía de consulta rápida para crear ramas, configurar repositorios remotos, corregir problemas de seguimiento, integrar cambios, resolver rechazos de `push`, administrar varias cuentas de GitHub y recuperar cambios.

> [!IMPORTANT]
> Antes de ejecutar comandos como `reset`, `rebase`, `push --force-with-lease` o eliminar ramas, crea un respaldo y verifica que no existan cambios importantes sin guardar.

---

## Contenido

1. [Diagnóstico inicial](#1-diagnóstico-inicial)
2. [Crear una rama de respaldo](#2-crear-una-rama-de-respaldo)
3. [Crear y publicar ramas](#3-crear-y-publicar-ramas)
4. [Configurar el upstream](#4-configurar-el-upstream)
5. [Resolver un push rechazado](#5-resolver-un-push-rechazado)
6. [Cuando git pull dice Already up to date](#6-cuando-git-pull-dice-already-up-to-date)
7. [Integrar cambios mediante rebase](#7-integrar-cambios-mediante-rebase)
8. [Resolver conflictos durante un rebase](#8-resolver-conflictos-durante-un-rebase)
9. [Inspeccionar commits y diferencias](#9-inspeccionar-commits-y-diferencias)
10. [Reconstruir un commit local](#10-reconstruir-un-commit-local)
11. [Uso seguro de force push](#11-uso-seguro-de-force-push)
12. [Renombrar ramas](#12-renombrar-ramas)
13. [Configurar repositorios remotos](#13-configurar-repositorios-remotos)
14. [Autenticación y permisos de GitHub](#14-autenticación-y-permisos-de-github)
15. [Administrar varias cuentas](#15-administrar-varias-cuentas)
16. [Identidad del commit y autenticación](#16-identidad-del-commit-y-autenticación)
17. [Renombrar master a main](#17-renombrar-master-a-main)
18. [Trabajar con origin y upstream](#18-trabajar-con-origin-y-upstream)
19. [Inicializar un proyecto local](#19-inicializar-un-proyecto-local)
20. [Flujo de trabajo recomendado](#20-flujo-de-trabajo-recomendado)
21. [Recuperar o descartar cambios](#21-recuperar-o-descartar-cambios)
22. [Tabla rápida de problemas](#22-tabla-rápida-de-problemas)
23. [Secuencia universal de diagnóstico](#23-secuencia-universal-de-diagnóstico)

---

## 1. Diagnóstico inicial

Antes de modificar el historial o intentar corregir un problema, ejecuta:

```bash
git status
git status -sb
git branch --show-current
git branch -vv
git remote -v
git log --oneline --graph --decorate --all -15
```

Estos comandos permiten conocer:

- La rama actual.
- Los archivos modificados.
- Los archivos preparados mediante `git add`.
- La rama remota asociada.
- Si la rama está adelantada o atrasada.
- Los repositorios remotos configurados.
- Los commits recientes.

### Interpretación de `ahead` y `behind`

Ejemplo:

```text
feature/CHG0105716 [origin/feature/CHG0105716: ahead 2, behind 3]
```

Significa:

- `ahead 2`: existen dos commits locales que todavía no están en el remoto.
- `behind 3`: existen tres commits remotos que todavía no están en la rama local.

En este escenario se deben integrar los commits remotos antes de ejecutar `git push`.

---

## 2. Crear una rama de respaldo

Antes de ejecutar un `rebase`, `reset` o cualquier operación que modifique el historial:

```bash
git branch backup/CHG0105716-before-fix
git status
git fetch origin
```

Comprueba que el respaldo existe:

```bash
git branch
```

La rama de respaldo conserva una referencia al commit actual.

### Recuperar el respaldo

Si necesitas regresar al estado guardado:

```bash
git reset --hard backup/CHG0105716-before-fix
```

> [!CAUTION]
> `git reset --hard` elimina los cambios locales que no estén guardados en un commit o `stash`.

---

## 3. Crear y publicar ramas

### Crear una rama sin cambiarte a ella

```bash
git branch feature/CHG0105716
```

### Crear una rama y cambiarte a ella

Método moderno:

```bash
git switch -c feature/CHG0105716
```

Método clásico:

```bash
git checkout -b feature/CHG0105716
```

### Crear una rama desde una base específica

Desde `main`:

```bash
git switch main
git pull --ff-only
git switch -c feature/CHG0105716
```

Desde una referencia remota:

```bash
git switch -c feature/CHG0105716 origin/main
```

### Publicar la nueva rama

```bash
git push -u origin feature/CHG0105716
```

La opción `-u` configura el seguimiento de la rama remota. Después será suficiente ejecutar:

```bash
git pull
git push
```

---

## 4. Configurar el upstream

El `upstream` es la rama remota asociada a una rama local.

### Revisar la configuración

```bash
git branch -vv
```

Ejemplo correcto:

```text
feature/CHG0105716 [origin/feature/CHG0105716]
```

Ejemplo incorrecto:

```text
feature/CHG0105716 [origin/master]
```

### Asociar una rama remota existente

```bash
git branch --set-upstream-to=origin/feature/CHG0105716 feature/CHG0105716
```

Si ya estás en la rama local:

```bash
git branch -u origin/feature/CHG0105716
```

### Crear la rama remota y asociarla

```bash
git push -u origin feature/CHG0105716
```

### Verificar el resultado

```bash
git status -sb
git branch -vv
```

---

## 5. Resolver un `push` rechazado

### Mensaje típico

```text
! [rejected] feature/... -> feature/... (fetch first)
error: failed to push some refs
Updates were rejected because the remote contains work that you do not have locally.
```

También puede aparecer como:

```text
non-fast-forward
```

El rechazo significa que la rama remota contiene commits que todavía no están integrados en la rama local.

Ejecutar nuevos `git add` y `git commit` no resuelve el problema.

### Procedimiento recomendado

Crea un respaldo:

```bash
git branch backup/before-rebase
```

Descarga las referencias remotas:

```bash
git fetch origin
```

Revisa el estado:

```bash
git status -sb
git branch -vv
```

Compara los historiales:

```bash
git log --oneline --graph --decorate --left-right HEAD...origin/feature/CHG0105716
```

Interpretación:

- `<`: commit que solamente existe en la rama local.
- `>`: commit que solamente existe en la rama remota.

Integra los cambios remotos:

```bash
git pull --rebase origin feature/CHG0105716
```

Finalmente:

```bash
git push
```

---

## 6. Cuando `git pull` dice `Already up to date`

Puede ocurrir que `git pull` indique:

```text
Already up to date.
```

pero `git push` sea rechazado.

La causa habitual es que la rama local sigue una rama remota incorrecta.

Ejemplo:

```text
feature/CGH0112664 [origin/master: ahead 11]
```

Aunque la rama local es `feature/CGH0112664`, está siguiendo `origin/master`.

### Solución

Configura el upstream correcto:

```bash
git branch -u origin/feature/CGH0112664
```

Verifica:

```bash
git status -sb
git branch -vv
```

Resultado esperado:

```text
feature/CGH0112664 [origin/feature/CGH0112664: ahead 1, behind 1]
```

Compara los commits:

```bash
git log --oneline --graph --decorate --left-right HEAD...origin/feature/CGH0112664
```

Integra y publica:

```bash
git pull --rebase
git push
```

---

## 7. Integrar cambios mediante `rebase`

El `rebase` coloca los commits locales después de los commits remotos y mantiene un historial lineal.

```bash
git pull --rebase origin feature/CHG0105716
```

Si el upstream está configurado correctamente:

```bash
git pull --rebase
```

### Si existen cambios locales sin commit

Guárdalos temporalmente:

```bash
git stash push -u -m "Cambios temporales antes del rebase"
```

Ejecuta el rebase:

```bash
git pull --rebase origin feature/CHG0105716
```

Recupera los cambios:

```bash
git stash pop
```

La opción `-u` incluye archivos nuevos sin seguimiento.

### Alternativa con `autostash`

```bash
git pull --rebase --autostash
```

Git guardará temporalmente los cambios e intentará recuperarlos al finalizar.

---

## 8. Resolver conflictos durante un `rebase`

Si Git informa un conflicto:

```text
CONFLICT (content): Merge conflict in archivo.txt
```

Consulta los archivos afectados:

```bash
git status
```

Los archivos pueden contener marcas como:

```text
<<<<<<< HEAD
Contenido remoto
=======
Contenido local
>>>>>>> identificador-del-commit
```

Edita el archivo, conserva el contenido correcto y elimina las marcas.

Después:

```bash
git add ruta/al/archivo
git rebase --continue
```

Repite el procedimiento hasta finalizar.

### Cancelar el rebase

```bash
git rebase --abort
```

### Omitir un commit conflictivo

```bash
git rebase --skip
```

> [!WARNING]
> `git rebase --skip` descarta el commit actual del proceso. Utilízalo solamente si confirmas que ese cambio no se necesita.

---

## 9. Inspeccionar commits y diferencias

### Ver un commit

```bash
git show 352d280
```

### Ver el resumen del commit

```bash
git show --stat 352d280
```

### Ver los archivos modificados

```bash
git diff-tree --no-commit-id --name-status -r 352d280
```

Códigos frecuentes:

- `A`: archivo agregado.
- `M`: archivo modificado.
- `D`: archivo eliminado.
- `R`: archivo renombrado.

### Comparar la rama remota con la local

```bash
git diff --name-status origin/feature/CHG0094465..HEAD
```

Para ver el contenido completo:

```bash
git diff origin/feature/CHG0094465..HEAD
```

### Ver cambios sin preparar

```bash
git diff
```

### Ver cambios preparados con `git add`

```bash
git diff --staged
```

### Ver el historial gráfico

```bash
git log --oneline --graph --decorate --all
```

### Ver el historial de un archivo

```bash
git log --oneline -- ruta/al/archivo.java
```

---

## 10. Reconstruir un commit local

Este procedimiento sirve cuando un commit local contiene archivos que no deben formar parte del cambio.

Crea un respaldo:

```bash
git branch backup/CHG0094465-before-fix
```

Compara la rama local con la remota:

```bash
git diff --name-status origin/feature/CHG0094465..HEAD
```

Mueve la rama al estado remoto, conservando los cambios en el directorio de trabajo:

```bash
git reset --mixed origin/feature/CHG0094465
```

Restaura un archivo que no debe modificarse:

```bash
git restore --source=origin/feature/CHG0094465 -- .github/workflows/buildDeploy.yml
```

Revisa los cambios:

```bash
git status
git diff
```

Prepara solamente los archivos correctos:

```bash
git add .
git diff --cached --name-status
```

Crea nuevamente el commit:

```bash
git commit -m "Changes for CHG0094465"
```

Publica:

```bash
git push
```

Si el commit anterior ya estaba publicado, consulta la siguiente sección.

---

## 11. Uso seguro de `force push`

Evita utilizar:

```bash
git push --force
```

Este comando puede sobrescribir cambios publicados por otras personas.

La opción más segura es:

```bash
git push --force-with-lease
```

Antes de ejecutarla:

```bash
git fetch origin
git status -sb
git log --oneline --graph --decorate --left-right HEAD...origin/feature/CHG0094465
```

Si confirmas que la reescritura es correcta:

```bash
git push --force-with-lease
```

Utilízalo solamente cuando:

- Ejecutaste un `rebase` sobre commits ya publicados.
- Reconstruiste un commit remoto.
- Tienes autorización para modificar el historial.
- La rama no está protegida.
- Verificaste que no eliminarás trabajo de otras personas.

---

## 12. Renombrar ramas

> [!IMPORTANT]
> Revisa nombres similares como `CGH0112664` y `CHG0112664`. Git los considera ramas diferentes.

### Renombrar la rama actual

```bash
git branch -m feature/CHG0112664
```

### Renombrar indicando ambos nombres

```bash
git branch -m feature/CGH0112664 feature/CHG0112664
```

### Publicar el nuevo nombre

```bash
git push -u origin feature/CHG0112664
```

### Eliminar el nombre anterior del remoto

Después de comprobar que la nueva rama funciona:

```bash
git push origin --delete feature/CGH0112664
```

### Verificar

```bash
git branch -vv
git branch -r
```

---

## 13. Configurar repositorios remotos

### Consultar los remotos

```bash
git remote -v
```

### Cambiar la URL de `origin`

```bash
git remote set-url origin https://github.com/PROPIETARIO/REPOSITORIO.git
```

Ejemplo:

```bash
git remote set-url origin https://github.com/jamcer/curso-github-actions.git
```

### Agregar `origin` cuando no existe

```bash
git remote add origin https://github.com/PROPIETARIO/REPOSITORIO.git
```

### Verificar

```bash
git remote -v
```

---

## 14. Autenticación y permisos de GitHub

### Error de permisos

Si aparece un mensaje similar a:

```text
Permission denied
```

o:

```text
La cuenta actual no tiene permiso para escribir en el repositorio.
```

GitHub autenticó una cuenta que no tiene permiso de escritura.

### Opción 1: utilizar la cuenta correcta

Con GitHub CLI:

```bash
gh auth status
gh auth switch --hostname github.com --user USUARIO
gh auth setup-git
git push
```

### Opción 2: conceder acceso al usuario

Desde la cuenta propietaria:

1. Abre el repositorio en GitHub.
2. Entra en **Settings**.
3. Abre **Collaborators** o **Collaborators and teams**.
4. Agrega al usuario.
5. Asigna permiso de escritura.
6. Acepta la invitación desde la cuenta agregada.

### Autenticación mediante navegador

Comprueba GitHub CLI:

```bash
gh --version
```

Instálalo en Windows si no está disponible:

```powershell
winget install --id GitHub.cli
```

Inicia sesión:

```bash
gh auth login --hostname github.com --git-protocol https --web
```

Configura Git:

```bash
gh auth setup-git
```

Comprueba la sesión:

```bash
gh auth status
```

> GitHub no acepta la contraseña normal de la cuenta para operaciones Git mediante HTTPS. Usa autenticación web, un token personal o SSH.

---

## 15. Administrar varias cuentas

GitHub CLI permite conservar varias cuentas y cambiar la cuenta activa.

### Consultar sesiones

```bash
gh auth status
```

### Cambiar de cuenta

```bash
gh auth switch --hostname github.com --user jamcer
```

O:

```bash
gh auth switch --hostname github.com --user jm155a_attmx
```

### Configurar Git después de cambiar

```bash
gh auth setup-git
```

### Configuración por repositorio mediante HTTPS

Permite distinguir credenciales según la ruta del repositorio:

```bash
git config --global credential.https://github.com.useHttpPath true
```

Dentro del repositorio:

```bash
git config --local credential.username jamcer
git remote set-url origin https://jamcer@github.com/jamcer/curso-github-actions.git
```

Comprueba:

```bash
git config --local credential.username
git remote -v
```

Para otro repositorio:

```bash
git config --local credential.username jm155a_attmx
git remote set-url origin https://jm155a_attmx@github.com/PROPIETARIO/REPOSITORIO.git
```

Para administrar varias cuentas de forma más estable también puede utilizarse SSH con una clave y un alias diferentes por cuenta.

---

## 16. Identidad del commit y autenticación

Son configuraciones diferentes:

- **Autenticación:** cuenta que realiza el `push`.
- **Identidad del commit:** nombre y correo almacenados en cada commit.

Configura la identidad solamente para el repositorio actual:

```bash
git config --local user.name "Nombre del usuario"
git config --local user.email "correo@ejemplo.com"
```

Comprueba:

```bash
git config --local user.name
git config --local user.email
git config --local --list
```

Cambiar `user.name` no cambia la cuenta utilizada para autenticarse en GitHub.

---

## 17. Renombrar `master` a `main`

Consulta la rama actual:

```bash
git branch --show-current
```

Renombra la rama:

```bash
git branch -M main
```

Publícala:

```bash
git push -u origin main
```

### Conservar `master`

```bash
git push -u origin master
```

### Publicar `master` local como `main` remoto

```bash
git push -u origin master:main
```

En este caso, la rama local seguirá llamándose `master`.

---

## 18. Trabajar con `origin` y `upstream`

Cuando trabajas con una copia o un fork:

- `origin`: tu repositorio.
- `upstream`: repositorio original.

Configura ambos:

```bash
git remote set-url origin https://github.com/USUARIO/REPOSITORIO.git
git remote add upstream https://github.com/PROPIETARIO-ORIGINAL/REPOSITORIO.git
```

Comprueba:

```bash
git remote -v
```

Resultado esperado:

```text
origin    https://github.com/USUARIO/REPOSITORIO.git
upstream  https://github.com/PROPIETARIO-ORIGINAL/REPOSITORIO.git
```

### Actualizar desde el repositorio original

Identifica primero la rama principal:

```bash
git remote show upstream
```

Si utiliza `main`:

```bash
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

Si utiliza `master`:

```bash
git fetch upstream
git switch main
git merge upstream/master
git push origin main
```

Alternativa mediante `rebase`:

```bash
git fetch upstream
git switch main
git rebase upstream/main
git push origin main
```

---

## 19. Inicializar un proyecto local

### Comprobar Git

```bash
git --version
```

### Configurar la identidad global

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu.correo@ejemplo.com"
```

### Inicializar el proyecto

```bash
cd RUTA_DEL_PROYECTO
git init
```

### Crear el primer commit

Crea primero un archivo `.gitignore` adecuado para el proyecto.

Después:

```bash
git add .gitignore
git add .
git status
git commit -m "chore: registrar version base del proyecto"
```

Consulta el historial:

```bash
git log --oneline --decorate
```

### Conectar el repositorio remoto

```bash
git remote add origin URL_DEL_REPOSITORIO
git branch -M main
git push -u origin main
```

> Si el proyecto fue creado mediante `git clone`, no es necesario ejecutar nuevamente `git init`.

---

## 20. Flujo de trabajo recomendado

### Crear una rama desde la versión actualizada de `main`

```bash
git switch main
git pull --ff-only
git switch -c feature/CHG0000000
```

### Revisar y probar los cambios

```bash
git status
git diff
```

Ejemplo de ejecución de pruebas:

```bash
ant-project.bat clean test
```

### Crear un commit pequeño

```bash
git add ruta/al/archivo
git diff --staged
git commit -m "feat: describir claramente el cambio"
```

### Actualizar la rama antes de publicarla

```bash
git fetch origin
git rebase origin/main
```

### Publicar la rama

```bash
git push -u origin feature/CHG0000000
```

En los siguientes envíos:

```bash
git push
```

### Convenciones recomendadas para ramas

```text
main
feature/CHG0000000
fix/nombre-del-error
test/ampliar-cobertura
refactor/orquestador
```

### Ejemplos de mensajes de commit

```text
feat: agregar validacion de fecha
fix: corregir manejo del resultado de conversion
test: cubrir flujo exitoso del orquestador
refactor: reducir complejidad del metodo principal
docs: actualizar manual de despliegue
chore: registrar configuracion base del proyecto
```

Evita mensajes poco descriptivos:

```text
cambios
prueba
actualizacion
varios
```

---

## 21. Recuperar o descartar cambios

### Descartar cambios de un archivo

```bash
git restore ruta/al/archivo.java
```

Este comando elimina las modificaciones locales no confirmadas del archivo.

### Retirar un archivo del área de preparación

```bash
git restore --staged ruta/al/archivo.java
```

No elimina las modificaciones. Solamente deshace el `git add`.

### Guardar temporalmente el trabajo

```bash
git stash push -u -m "Trabajo incompleto"
```

Consultar:

```bash
git stash list
```

Recuperar y retirar de la lista:

```bash
git stash pop
```

Recuperar sin eliminarlo:

```bash
git stash apply stash@{0}
```

### Revertir un commit sin borrar el historial

```bash
git revert ID_DEL_COMMIT
```

Para commits publicados, `git revert` suele ser más seguro que `git reset`.

### Integrar una rama terminada

```bash
git switch main
git pull --ff-only
git merge feature/CHG0000000
```

Ejecuta las pruebas y publica:

```bash
ant-project.bat clean test
git push origin main
```

### Crear una etiqueta

```bash
git tag -a v1.0.0 -m "Version estable"
git push origin v1.0.0
```

---

## 22. Tabla rápida de problemas

| Problema                                | Causa probable                              | Solución habitual                            |
| --------------------------------------- | ------------------------------------------- | -------------------------------------------- |
| `push rejected (fetch first)`           | El remoto tiene commits ausentes localmente | `git pull --rebase`                          |
| `non-fast-forward`                      | La rama local y remota divergen             | Revisar historial e integrar cambios         |
| `Already up to date`, pero `push` falla | Upstream incorrecto                         | `git branch -u origin/rama`                  |
| `ahead N, behind M`                     | Hay commits exclusivos en ambos lados       | `git pull --rebase`                          |
| Rebase bloqueado por cambios locales    | Directorio de trabajo sin limpiar           | `git stash push -u`                          |
| Conflicto durante rebase                | Los mismos archivos fueron modificados      | Resolver, `git add`, `git rebase --continue` |
| Cuenta incorrecta                       | Credencial equivocada                       | `gh auth switch`                             |
| Sin permiso de escritura                | El usuario no es colaborador                | Cambiar cuenta o solicitar acceso            |
| Rama sin upstream                       | No está asociada al remoto                  | `git push -u origin rama`                    |
| Nombre incorrecto de rama               | Error como `CGH` en lugar de `CHG`          | `git branch -m`                              |
| Archivo agregado por error              | Archivo incorrecto en staging               | `git restore --staged archivo`               |
| Commit publicado incorrecto             | Se debe deshacer conservando historial      | `git revert ID`                              |
| Rebase de commits publicados            | Se reescribió el historial                  | `git push --force-with-lease`                |

---

## 23. Secuencia universal de diagnóstico

Cuando no esté claro qué ocurre, ejecuta:

```bash
git status
git status -sb
git branch --show-current
git branch -vv
git remote -v
git fetch --all --prune
git log --oneline --graph --decorate --all -20
```

Compara la rama actual con su upstream:

```bash
git log --oneline --graph --decorate --left-right HEAD...@{upstream}
```

Si `@{upstream}` genera un error, la rama no tiene seguimiento configurado.

Si la rama remota ya existe:

```bash
git branch -u origin/NOMBRE_DE_LA_RAMA
```

Si todavía no existe:

```bash
git push -u origin NOMBRE_DE_LA_RAMA
```

### Regla de seguridad

Antes de ejecutar `reset`, `rebase` o `force push`:

```bash
git branch backup/before-operation
git fetch origin
git status
git branch -vv
```

No utilices `git push --force` como primera solución. Revisa primero la diferencia entre los historiales y utiliza `--force-with-lease` solamente cuando sea necesario y autorizado.

---

## Respaldo del repositorio

El historial local de Git no protege frente a pérdida o daño del disco.

Cuando sea posible, publica el repositorio en un remoto autorizado:

```bash
git remote add origin URL_DEL_REPOSITORIO
git push -u origin main
```

No almacenes código, credenciales o información sensible en servicios personales o no autorizados.

---

## Referencias rápidas

```bash
# Estado
git status -sb

# Rama actual
git branch --show-current

# Seguimiento
git branch -vv

# Actualizar referencias remotas
git fetch --all --prune

# Crear rama
git switch -c feature/CHG0000000

# Publicar rama
git push -u origin feature/CHG0000000

# Integrar cambios remotos
git pull --rebase

# Guardar cambios temporalmente
git stash push -u -m "Trabajo temporal"

# Continuar un rebase
git rebase --continue

# Cancelar un rebase
git rebase --abort

# Revisar historial
git log --oneline --graph --decorate --all

# Cambiar cuenta de GitHub
gh auth switch --hostname github.com --user USUARIO

# Configurar autenticación de GitHub CLI
gh auth setup-git
```
