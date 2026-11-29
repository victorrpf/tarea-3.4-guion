# Tarea 3.4: tu proyecto en GitHub

En esta tarea montas un proyecto completo en GitHub **sin salir del navegador**, con lo visto en las UD3.1, UD3.2 y UD3.3: una organización con su tablero de Projects, un repositorio con README y licencia, el GitHub flow con pull requests y sugerencias, una rama protegida, un debate, integración continua con GitHub Actions, un release que publica un paquete y las funciones de seguridad de GitHub.

Es una práctica individual con 10 partes y hay que hacerlas todas. Sigue el guion en orden, sin saltarte ningún paso. Puedes repartirla en varios días: al terminar una parte, sigue otro día por la siguiente.

## ⚠️ Antes de empezar

- 🌐 **Todo se hace en github.com, con tu cuenta.** No abras VS Code, no uses Git Bash y no clones nada: vas a crear, editar y fusionar código solo con la web de GitHub.
- 🔤 GitHub está en inglés: el guion escribe los botones tal como salen.
- 🔢 Cada paso es **una acción**. Debajo tienes 👀 lo que verás y 💡 la idea importante, cuando la hay.
- ✍️ Copia tal cual los nombres, los textos y los mensajes de commit. Donde pone `TU_USUARIO`, escribe tu usuario de GitHub **en minúsculas**.
- 🤖 **Mensajes de commit.** Al pulsar **Commit changes...**, GitHub (Copilot) rellena solo un mensaje en inglés y una descripción (**Extended description**). Borra los dos y escribe el mensaje del guion. Si en un pull request aparece una revisión de Copilot o el botón **Watch and fix**, no le hagas caso.
- 🔐 Si GitHub te pide **Confirm access**, confirma tu identidad (con GitHub Mobile, tu passkey o tu contraseña). Lo pide en acciones delicadas, como invitar a alguien o crear reglas.
- 🗂️ El tablero de la Parte 2 es el plan de la tarea: al empezar cada parte, mueve su tarjeta a **In Progress**; al terminarla, pasará sola a **Done**.
- 📸 Hay **12 evidencias**. Cuando un paso diga **📸 Evidencia**, haz en ese momento una captura de la **pantalla completa**: pulsa **Windows + Impr Pant** y se guarda sola en **Imágenes > Capturas de pantalla**. Tienen que verse la barra de direcciones del navegador y la barra de tareas de Windows con la fecha y la hora. Cambia el nombre del archivo por el que dice el paso (por ejemplo, `01-invitacion.png`): las subirás a la carpeta `evidencias` del repositorio.
- 🔒 El repositorio es **público**: lo que salga en las capturas lo puede ver cualquiera. Antes de cada captura, cierra lo que no quieras enseñar.

---

## 1️⃣ Parte 1. Tu organización (10 min)

**1.** Arriba a la derecha, pulsa tu foto de perfil > **Settings**. En la barra lateral, sección **Access**, pulsa **Organizations** > **New organization**.

**2.** Elige el plan gratuito: **Create a free organization**.

**3.** Rellena el formulario:
- **Organization name**: `edd-TU_USUARIO` (por ejemplo, `edd-anaruiz`).
- **Contact email**: tu correo.
- **This organization belongs to**: **My personal account**.

Acepta las condiciones de GitHub y pulsa **Next**.

💡 Una organización es una cuenta compartida: nadie inicia sesión en ella; cada miembro entra con su cuenta y lo que hace queda a su nombre ([Acerca de las organizaciones](https://docs.github.com/es/organizations/collaborating-with-groups-in-organizations/about-organizations)).

**4.** Si GitHub te ofrece invitar a miembros, pulsa **Skip this step**. Si te sale una encuesta, sáltala.

👀 La página de tu organización, `github.com/edd-TU_USUARIO`, todavía sin repositorios.

**5.** Invita al profesor. Pestaña **People** > **Invite member** > escribe `victorrpf` y elígelo en la lista > **Invite**. En el rol, deja **Member** y pulsa **Send invitation**.

💡 Una organización tiene dos roles: **Owner** (administra todo: eres tú) y **Member**. Lo que puede hacer un miembro en los repositorios lo decide el **permiso base**.

**6.** Comprueba el permiso base. Pestaña **Settings** de la organización > en la barra lateral, **Member privileges**. En **Base permissions** tiene que poner **Read**. Si pone otra cosa, elige **Read**.

💡 Con **Read**, el profesor puede ver tus repositorios, pero no cambiar nada.

**7.** 📸 **Evidencia 1** (`01-invitacion.png`): pestaña **People** > **Invitations**, con la invitación a `victorrpf`.

**8.** 📸 **Evidencia 2** (`02-permiso-base.png`): **Settings** > **Member privileges**, con **Base permissions: Read**.

---

## 2️⃣ Parte 2. El tablero de la tarea (15 min)

**9.** En la página de tu organización, pestaña **Projects** > **New project**. En la ventana **Create project**, elige **Board** (en **Start from scratch**).

**10.** **Project name**: `Tarea 3.4`. **Desmarca** **Import items from repository** (todavía no tienes repositorio) y pulsa **Create project**.

👀 Un tablero con tres columnas: **Todo**, **In Progress** y **Done**.

**11.** Haz público el tablero. Menú **⋯** de arriba a la derecha > **Settings**. Abajo, en **Danger zone** > **Visibility**, elige **Public**.

**12.** Deja al profesor solo con lectura. En la barra lateral de los ajustes, **Manage access** > **Base role**: **Read**.

💡 Por defecto, todos los miembros de la organización pueden cambiar el tablero (**Write**). Con **Read** solo pueden verlo.

**13.** Vuelve al tablero (flecha de arriba a la izquierda). Crea las tarjetas: al final de la columna **Todo**, pulsa **+ Add item**, escribe el título y pulsa **Ctrl + Intro**. Repite con las diez, en este orden:

```
Parte 1. Organización
Parte 2. Tablero
Parte 3. Repositorio
Parte 4. Hola mundo y pull request
Parte 5. Rama protegida
Parte 6. Debate
Parte 7. Integración continua
Parte 8. Release y paquete
Parte 9. Seguridad
Parte 10. Entrega
```

⚠️ Con **Intro** a secas, GitHub intenta crear una issue y te pide un repositorio: pulsa **Esc** y usa **Ctrl + Intro**.

💡 Son borradores (*draft issues*): ideas apuntadas en el proyecto que todavía no pertenecen a ningún repositorio.

**14.** Arrastra **Parte 1** y **Parte 2** a **Done**, y **Parte 3** a **In Progress**.

---

## 3️⃣ Parte 3. El repositorio (15 min)

**15.** En la página de tu organización, pestaña **Repositories** > **New repository**. Rellena:
- **Owner**: `edd-TU_USUARIO`.
- **Repository name**: `hello-world`.
- **Description**: `Tarea 3.4 de Entornos de Desarrollo`.
- **Visibility**: cámbiala a **Public** (sale **Private**).
- Activa **Add README**.
- **Add .gitignore**: escribe `Python` y elígelo.
- **Add license**: **MIT License**.

Deja vacío el cuadro de Copilot y pulsa **Create repository**.

💡 Tiene que ser público: con GitHub Free, las reglas de protección de ramas y las funciones de seguridad solo funcionan en repositorios públicos. La licencia MIT deja a otros usar, cambiar y distribuir tu código; sin licencia nadie podría hacerlo, aunque el repositorio sea público ([Generar licencia para un repositorio](https://docs.github.com/es/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)).

👀 La página del repositorio, con `.gitignore`, `LICENSE` y `README.md` en la rama `main`.

**16.** Enlaza el tablero. Pestaña **Projects** del repositorio > **Link a project** > marca **Tarea 3.4** > **Save**.

**17.** Convierte las tarjetas de las partes 3 a 10 en issues. En el tablero, pulsa la tarjeta **Parte 3. Repositorio**; en el panel que se abre, **Convert to issue** > `hello-world`. Repite con las partes 4 a 10, en orden.

👀 Cada tarjeta lleva ahora un número (`#1`, `#2`…) y aparece en la pestaña **Issues** del repositorio.

💡 Una issue sirve para planificar y seguir el trabajo. Al fusionar un pull request que diga `Closes #N`, GitHub cierra la issue `#N` y el tablero la pasa sola a **Done**.

**18.** Busca repositorios. En el buscador de arriba, escribe `language:python stars:>50000` y pulsa **Intro**: salen los repositorios de Python con más de 50 000 estrellas. Entra en uno que te interese y pulsa **Star**.

**19.** Marca con estrella otros dos: uno de una herramienta que uses en clase (por ejemplo, `microsoft/vscode` o `git/git`) y otro que encuentres tú con el buscador.

**20.** 📸 **Evidencia 3** (`03-estrellas.png`): tu foto de perfil > **Stars**, con los tres repositorios.

💡 Las estrellas guardan los repositorios que te interesan para encontrarlos después, y son un agradecimiento a quien los mantiene ([Guardar repositorios marcados con estrellas](https://docs.github.com/es/get-started/exploring-projects-on-github/saving-repositories-with-stars)).

---

## 4️⃣ Parte 4. Hola mundo y pull request (25 min)

Recorres el GitHub flow del tutorial [Hola mundo](https://docs.github.com/es/get-started/using-github/hello-world): rama, commits, pull request, revisión, fusión y borrado de la rama.

**21.** En el tablero, mueve **Parte 4** a **In Progress**.

**22.** Crea la rama. En la página del repositorio, pulsa el selector de ramas (pone `main`), escribe `readme-edits` y pulsa **Create branch readme-edits from main**.

👀 El selector pone ahora `readme-edits`.

**23.** Edita el README en la rama. Abre `README.md`, pulsa el lápiz (**Edit this file**) y sustituye todo el contenido por este, con tu nombre y tus tres repositorios:

```markdown
# hello-world

Repositorio de la Tarea 3.4 de Entornos de Desarrollo (1º DAW).

Hecho por TU_NOMBRE

## Repositorios con estrella

- [propietario/repositorio](https://github.com/propietario/repositorio): por qué lo has elegido, en una frase.
- [propietario/repositorio](https://github.com/propietario/repositorio): por qué lo has elegido, en una frase.
- [propietario/repositorio](https://github.com/propietario/repositorio): por qué lo has elegido, en una frase.
```

Escribe solo tu nombre, sin apellidos. Pulsa **Preview** para ver cómo queda el Markdown.

**24.** **Commit changes...** > mensaje `Añade mis repositorios con estrella` (borra la descripción) > deja marcado **Commit directly to the readme-edits branch** > **Commit changes**.

**25.** Crea la carpeta de evidencias. Pestaña **Code**, con la rama `readme-edits` > **Add file > Create new file**. Nombre: `evidencias/README.md` (al escribir la barra, GitHub crea la carpeta). Contenido:

```markdown
# Evidencias de la Tarea 3.4
```

Commit: `Crea la carpeta de evidencias`, en la rama `readme-edits`.

**26.** Sube tus tres primeras evidencias. Entra en la carpeta `evidencias` (rama `readme-edits`) > **Add file > Upload files** > arrastra `01-invitacion.png`, `02-permiso-base.png` y `03-estrellas.png`. Mensaje: `Evidencias de las partes 1 a 3`, en la rama `readme-edits` > **Commit changes**.

👀 GitHub vuelve a la página del repositorio, con el aviso **readme-edits had recent pushes** y el botón **Compare & pull request**.

**27.** Abre el pull request: **Compare & pull request** (o pestaña **Pull requests** > **New pull request** > **compare**: `readme-edits`). Título: `Hola mundo: README y estrellas`. En la descripción, escribe `Closes #` y elige en la lista **Parte 3. Repositorio**. En otra línea, lo mismo con **Parte 4. Hola mundo y pull request**. Pulsa **Create pull request**.

💡 `Closes #N` enlaza el pull request con la issue: al fusionarlo, GitHub cierra las dos.

**28.** Revisa tu propio pull request. Pestaña **Files changed**. En `README.md`, pasa el ratón por la línea `Hecho por TU_NOMBRE` y pulsa el **+** azul que sale a la izquierda.

**29.** En el cuadro de comentario, pulsa **Add a suggestion** (el icono ± con un documento). Sale un bloque `suggestion` con la línea. Déjalo así:

````
```suggestion
Hecho por TU_NOMBRE, en 1º DAW del IES La Asunción
```
````

Encima del bloque escribe `Añade el curso y el instituto` y pulsa **Comment**.

👀 Tu comentario con **Suggested change**: la línea antigua en rojo y la nueva en verde.

💡 Así revisa el código un compañero: en lugar de explicar el cambio, lo propone escrito y el autor lo aplica con un clic. En tu propio pull request puedes comentar y sugerir, pero no aprobarlo (*Approve*) ([Inicio rápido para revisar las solicitudes de incorporación de cambios](https://docs.github.com/es/pull-requests/get-started/reviewing-pull-requests-quickstart)).

**30.** Aplica la sugerencia: **Commit suggestion** (o **Commit suggestions**) > deja el mensaje `Apply suggestion from @TU_USUARIO` > **Commit changes**.

👀 En la pestaña **Commits** hay un tercer commit, `Apply suggestion from @TU_USUARIO`, hecho al aplicar la sugerencia.

**31.** Fusiona. Pestaña **Conversation** (si tu GitHub muestra **Overview**, el botón está en **Merge status**) > **Merge pull request** > **Confirm merge**.

**32.** Pulsa **Delete branch**.

👀 El pull request pone **Merged**. Las issues de las partes 3 y 4 están cerradas y, en el tablero, en **Done**.

---

## 5️⃣ Parte 5. Una rama protegida (15 min)

**33.** En el tablero, mueve **Parte 5** a **In Progress**.

**34.** Crea un conjunto de reglas (*ruleset*). En el repositorio: **Settings** > en la barra lateral, **Rulesets** > **New ruleset** > **New branch ruleset**.

**35.** Rellena:
- **Ruleset Name**: `Proteger main`.
- **Enforcement status**: cámbialo a **Active** (sale **Disabled**).
- **Target branches** > **Add target** > **Include default branch**.
- Deja marcadas **Restrict deletions** y **Block force pushes**.
- Marca **Require a pull request before merging** y deja **Required approvals** en `0`.

Pulsa **Create** (y confirma tu identidad si te lo pide).

👀 Arriba sale **Ruleset created** y, junto al nombre, **Active**.

💡 Desde ahora, ningún cambio llega a `main` sin un pull request, tampoco los tuyos: el ruleset se aplica a todos, salvo a quien añadas a **Bypass list**. Las aprobaciones se quedan en 0 porque trabajas solo y no puedes aprobar tus propios pull requests ([Acerca de las ramas protegidas](https://docs.github.com/es/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)).

**36.** Intenta cambiar `main` directamente. Pestaña **Code**, rama `main` > `README.md` > lápiz. Añade al final:

```markdown

## Normas

Todos los cambios llegan a `main` con un pull request.
```

Pulsa **Commit changes...**.

👀 El cuadro se llama ahora **Propose changes** y avisa: *You can't commit to main because it is a protected branch*. Solo deja **Create a new branch for this commit and start a pull request**.

**37.** 📸 **Evidencia 4** (`04-rama-protegida.png`): el cuadro **Propose changes** con ese aviso.

**38.** Haz el commit en una rama nueva. Mensaje `Añade las normas del repositorio` (borra la descripción). En el nombre de la rama, cambia `TU_USUARIO-patch-1` por `normas` > **Propose changes**. En la página siguiente, título `Normas del repositorio`, descripción `Closes #` > **Parte 5. Rama protegida** > **Create pull request**.

**39.** Sube la evidencia 4 a esta rama: selector de ramas > `normas` > carpeta `evidencias` > **Add file > Upload files** > `04-rama-protegida.png`. Mensaje `Evidencia de la parte 5`, en la rama `normas`.

**40.** En el pull request: **Merge pull request** > **Confirm merge** > **Delete branch**.

---

## 6️⃣ Parte 6. Un debate (10 min)

Como trabajas solo, haces de dos personas con tu misma cuenta: una pregunta y otra responde.

**41.** En el tablero, mueve **Parte 6** a **In Progress**.

**42.** Activa los debates. **Settings** > **General** > sección **Features** > marca **Discussions** > **Set up discussions**.

👀 GitHub propone un primer debate de bienvenida (**Welcome to hello-world Discussions!**). Pulsa **Start discussion**.

💡 Los debates (*Discussions*) son para conversaciones abiertas: preguntas, ideas y anuncios. Las issues son para trabajo concreto que hay que hacer ([Acerca de los debates](https://docs.github.com/es/discussions/collaborating-with-your-community-using-discussions/about-discussions)).

**43.** Haz una pregunta. Pestaña **Discussions** > **New discussion** > categoría **Q&A** > **Get started**. Título: `¿Por qué main está protegida?`. Texto:

```
He intentado editar el README directamente en main y GitHub no me ha dejado. ¿Por qué?
```

Pulsa **Start discussion**.

**44.** Responde a tu pregunta. Abajo, en **Suggest an answer**, escribe y pulsa **Comment**:

```
Porque el ruleset «Proteger main» exige un pull request antes de fusionar. Así cada cambio se puede revisar antes de llegar a main.
```

**45.** En tu respuesta, pulsa **Mark as answer**.

👀 La pregunta pasa de **Unanswered** a **Answered by TU_USUARIO** y la respuesta sale arriba, en verde.

**46.** Cierra la issue de la Parte 6. Pestaña **Issues** > **Parte 6. Debate**. Escribe `Hecho en el debate «¿Por qué main está protegida?».` y pulsa **Close with comment**.

---

## 7️⃣ Parte 7. Integración continua (25 min)

Añades el código de la calculadora y un workflow que ejecuta sus pruebas con pytest en cada push y en cada pull request ([Integración continua](https://docs.github.com/es/actions/get-started/continuous-integration)).

**47.** En el tablero, mueve **Parte 7** a **In Progress**.

**48.** Crea la rama `ci-python` desde `main` con el selector de ramas.

**49.** Con la rama `ci-python`: **Add file > Create new file**. Nombre: `calculadora.py`. Contenido:

```python
def sumar(a, b):
    return a + b


if __name__ == "__main__":
    print("2 + 3 =", sumar(2, 3))
```

Commit: `Añade la calculadora`, en la rama `ci-python`.

**50.** Otro archivo en `ci-python`: `test_calculadora.py`.

```python
from calculadora import sumar


def test_sumar():
    assert sumar(2, 3) == 5
```

Commit: `Añade la prueba de sumar`.

**51.** Otro archivo en `ci-python`: `requirements.txt`.

```
pytest==9.2.0
```

Commit: `Añade las dependencias`.

**52.** El workflow, en `ci-python`: `.github/workflows/python-app.yml`. Cópialo tal cual: en YAML, los espacios del principio de cada línea cuentan.

```yaml
name: Python application
# Se lanza con cada push y cada pull request
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # Copia el repositorio en el runner
      - uses: actions/checkout@v6
      # Instala Python 3.13 en el runner
      - name: Set up Python 3.13
        uses: actions/setup-python@v6
        with:
          python-version: "3.13"
      # Instala las dependencias de requirements.txt (pytest)
      - name: Install dependencies
        run: pip install -r requirements.txt
      # Ejecuta las pruebas: los archivos test_*.py
      - name: Test with pytest
        run: pytest
```

Commit: `Añade el workflow de CI`.

**53.** Abre el pull request de `ci-python` a `main`. Título: `Integración continua con pytest`. Descripción: `Closes #` > **Parte 7. Integración continua**. **Create pull request**.

👀 En el cuadro de fusión, dos comprobaciones (*checks*): **Python application / build (push)** y **Python application / build (pull_request)**. Primero en amarillo y, en un minuto, en verde: **All checks have passed**.

**54.** Rompe el código a propósito, en `ci-python`: edita `calculadora.py` y cambia `a + b` por `a - b`. Commit: `Rompe sumar a propósito`.

**55.** Vuelve al pull request y espera.

👀 En rojo: **All checks have failed**. Pulsa **Details** en una de ellas: en el step **Test with pytest** verás `FAILED test_calculadora.py::test_sumar - assert -1 == 5`.

**56.** 📸 **Evidencia 5** (`05-check-rojo.png`): el log del step **Test with pytest** con la prueba fallida.

💡 Esto es la integración continua: cada push ejecuta las pruebas, y el pull request avisa de que un cambio rompe algo antes de que llegue a `main`.

**57.** Arregla el código en `ci-python`: vuelve a poner `a + b`. Commit: `Arregla sumar`.

**58.** Sube la evidencia 5 a la carpeta `evidencias` de la rama `ci-python`. Mensaje: `Evidencia de la parte 7`.

**59.** Cuando esté en verde: **Merge pull request** > **Confirm merge** > **Delete branch**.

---

## 8️⃣ Parte 8. Release y paquete (25 min)

Exiges que pasen las pruebas antes de fusionar y publicas la primera versión: un release que lanza un workflow y publica la calculadora como imagen de Docker en GitHub Packages (despliegue continuo).

**60.** En el tablero, mueve **Parte 8** a **In Progress**.

**61.** Exige la comprobación de CI. **Settings** > **Rulesets** > `Proteger main`. Marca **Require status checks to pass** > **Add checks** > escribe `build` y marca **build** (*GitHub Actions*). Abajo del todo, pulsa **Save changes**.

👀 Arriba sale **Ruleset updated**.

💡 Desde ahora, un pull request con las pruebas en rojo no se puede fusionar.

**62.** Crea la rama `docker` desde `main`.

**63.** En `docker`, crea el archivo `Dockerfile`:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY calculadora.py .
CMD ["python", "calculadora.py"]
```

Commit: `Añade el Dockerfile`.

💡 Una imagen de Docker empaqueta la aplicación con todo lo que necesita para ejecutarse: parte de una imagen con Python (`FROM`), copia la calculadora (`COPY`) y la ejecuta al arrancar (`CMD`).

**64.** En `docker`: `.github/workflows/publicar-imagen.yml` (es el ejemplo de la documentación de GitHub para publicar en GitHub Packages).

```yaml
name: Publicar la imagen de Docker
# Se lanza cada vez que se publica un release
on:
  release:
    types: [published]
env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
jobs:
  build-and-push-image:
    runs-on: ubuntu-latest
    # Permisos del GITHUB_TOKEN: leer el código y escribir paquetes
    permissions:
      contents: read
      packages: write
    steps:
      - name: Checkout repository
        uses: actions/checkout@v6
      # Inicia sesión en el Container registry con el GITHUB_TOKEN
      - name: Log in to the Container registry
        uses: docker/login-action@65b78e6e13532edd9afa3aa52ac7964289d1a9c1
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      # Calcula las etiquetas de la imagen a partir del tag del release
      - name: Extract metadata (tags, labels) for Docker
        id: meta
        uses: docker/metadata-action@9ec57ed1fcdbf14dcef7dfbe97b2010124a938b7
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      # Construye la imagen con el Dockerfile y la sube a GitHub Packages
      - name: Build and push Docker image
        uses: docker/build-push-action@f2a1d5e99d037542a71f64918e516c093c6f3fc4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

Commit: `Añade el workflow que publica la imagen`.

**65.** Abre el pull request de `docker` a `main`. Título: `Publicar la imagen de Docker`. Sin `Closes`.

👀 En el cuadro de fusión, despliega la lista de comprobaciones (la flecha **∨** junto a **All checks have passed**): las dos **Python application / build** llevan la marca **Required**.

**66.** 📸 **Evidencia 6** (`06-check-obligatorio.png`): el cuadro de fusión con la lista desplegada y las dos **build** como **Required**.

**67.** Cuando esté en verde: **Merge pull request** > **Confirm merge** > **Delete branch**.

**68.** Publica el release. Pestaña **Code** > a la derecha, **Releases** > **Create a new release**.
- **Tag** > **Select tag**: escribe `v1.0.0` > **Create new tag** > **Create**.
- **Release title**: `Versión 1.0.0`.
- Pulsa **Generate release notes**.

Pulsa **Publish release**.

👀 El release **Versión 1.0.0**, marcado **Latest**, con la lista de pull requests fusionados (**What's Changed**).

💡 Un release empaqueta una versión a partir de un tag de Git. GitHub le añade el código en un ZIP y un tarball ([Acerca de los lanzamientos](https://docs.github.com/es/repositories/releasing-projects-on-github/about-releases)).

**69.** Pestaña **Actions**: el workflow **Publicar la imagen de Docker** se está ejecutando. Espera a que salga en verde (menos de un minuto).

**70.** Permite paquetes públicos en tu organización. Página de la organización > **Settings** > en la barra lateral, **Packages** > en **Package creation**, marca **Public** > **Save**.

**71.** Página de la organización > pestaña **Packages** > `hello-world` (pone **Private**) > abajo a la derecha, **Package settings** > **Danger Zone** > **Change visibility** > **Public**. Escribe `hello-world` para confirmarlo y pulsa **I understand the consequences, change package visibility**.

**72.** 📸 **Evidencia 7** (`07-paquete.png`): la página del paquete (pulsa `hello-world` arriba a la izquierda), con la orden `docker pull ghcr.io/edd-tu_usuario/hello-world:latest` y las versiones `latest` y `v1.0.0`.

**73.** Rama `evidencias-parte8` desde `main` > sube `06-check-obligatorio.png` y `07-paquete.png` a `evidencias` > pull request `Evidencias de la parte 8` con `Closes #` > **Parte 8. Release y paquete** > fusiona y borra la rama.

---

## 9️⃣ Parte 9. Seguridad (40 min)

**74.** En el tablero, mueve **Parte 9** a **In Progress**.

### Política de seguridad

**75.** Pestaña **Security and quality** > en la barra lateral, **Security policy** > **Start setup**. GitHub abre un `SECURITY.md` de ejemplo. **Commit changes...** > mensaje `Añade la política de seguridad` > rama nueva `seguridad` > **Propose changes** > **Create pull request**. Fusiónalo y borra la rama.

👀 Desde ahora, los pull requests muestran abajo: *Remember, contributions to this repository should follow its security policy*.

### Activar las funciones de seguridad

**76.** **Settings** > en la barra lateral, sección **Security and quality**, **Advanced Security**. Deja así cada interruptor:
- **Dependency graph**: **On**.
- **Dependabot alerts**: **On**.
- **Dependabot security updates**: **On**.

Cada cambio se guarda solo (**Repository settings saved**).

**77.** Más abajo, en **Secret Protection**, pulsa **Enable** > **Enable Secret Protection**. Después, pon **Push protection** en **On**.

**78.** En **CodeQL analysis**, pulsa **Set up** > **Default**. En la ventana verás los lenguajes **GitHub Actions** y **Python**. Pulsa **Enable CodeQL**.

💡 CodeQL analiza el código de tu repositorio en busca de vulnerabilidades. La primera vez tarda unos minutos.

### Dependabot

**79.** Rama `dependencias` desde `main` > edita `requirements.txt` y deja:

```
pytest==9.2.0
requests==2.31.0
```

Commit: `Añade requests`. Pull request `Añade requests` > fusiónalo cuando esté en verde > borra la rama.

💡 `requests` es una librería muy usada para hacer peticiones web. La versión 2.31.0 es antigua a propósito: tiene vulnerabilidades conocidas, publicadas en la GitHub Advisory Database ([Alertas de Dependabot](https://docs.github.com/es/code-security/concepts/supply-chain-security/dependabot-alerts)).

**80.** Espera un par de minutos y abre **Security and quality** > **Dependabot** > **Vulnerabilities**.

👀 Tres alertas de `requests` (**Moderate**), en `requirements.txt`.

**81.** 📸 **Evidencia 8** (`08-dependabot.png`): la lista de alertas de Dependabot.

**82.** Pestaña **Pull requests**: Dependabot ha abierto `Bump requests from 2.31.0 to …`, con las etiquetas `dependencies` y `python`. Ábrelo, espera a que esté en verde, fusiónalo y borra la rama.

💡 Dependabot no solo avisa: propone el pull request que sube la dependencia a una versión sin esas vulnerabilidades.

### Secret scanning

**83.** Crea un token de prueba sin permisos. Foto de perfil > **Settings** > **Developer settings** > **Personal access tokens** > **Fine-grained tokens** > **Generate new token**. Nombre: `prueba-push-protection`. **Expiration**: **1 day**. **Repository access**: **Public repositories**. No añadas permisos. Pulsa **Generate token** y copia el token.

**84.** En el repositorio, rama `main` > **Add file > Create new file**. Nombre: `config.py`. Contenido, con tu token entre las comillas:

```python
TOKEN = "pega_aquí_tu_token"
```

**Commit changes...** > rama nueva `secreto` > **Propose changes**.

👀 GitHub bloquea el commit con el cuadro **Secret scanning**: *Secret scanning found a GitHub Personal Access Token secret on line 1.* Debajo salen tres motivos para saltarse el bloqueo y los botones **Cancel** y **Allow Secret**.

**85.** 📸 **Evidencia 9** (`09-secreto-bloqueado.png`): el cuadro **Secret scanning**. **No marques ningún motivo ni pulses Allow Secret.**

**86.** Pulsa **Cancel** y sal sin guardar: **Cancel changes**.

**87.** Borra el token: **Settings** > **Developer settings** > **Personal access tokens** > **Fine-grained tokens** > `prueba-push-protection` > **Delete**.

💡 La push protection examina el código en busca de secretos *hardcoded* (escritos tal cual) y bloquea el push. Si un secreto llega a publicarse, borrarlo con un commit no basta: sigue en el historial; hay que revocarlo y sustituirlo (rotarlo) ([Escaneo de datos confidenciales](https://docs.github.com/es/code-security/concepts/secret-security/secret-scanning)).

### Code scanning

**88.** **Security and quality** > **Code scanning**.

👀 Una alerta: **Workflow does not contain permissions** (**Medium**), en `.github/workflows/python-app.yml`. Si no sale, espera a que termine **CodeQL** en la pestaña **Actions**.

**89.** 📸 **Evidencia 10** (`10-codeql.png`): la lista de alertas de code scanning.

**90.** Abre la alerta y léela: el workflow de CI no limita los permisos del `GITHUB_TOKEN`, y propone empezar por `{contents: read}`. Corrígelo a mano (no uses **Generate fix**): rama `permisos` desde `main` > edita `.github/workflows/python-app.yml` y añade debajo de `on: [push, pull_request]`, sin espacios al principio:

```yaml
# El GITHUB_TOKEN solo puede leer el código
permissions:
  contents: read
```

Commit: `Limita los permisos del workflow`. Pull request `Limita los permisos del workflow` > fusiona cuando esté en verde > borra la rama.

👀 Desde que activaste CodeQL, cada pull request tiene más comprobaciones: **Code scanning results / CodeQL**, **CodeQL / Analyze (python)** y **CodeQL / Analyze (actions)**, además de las dos **build**.

💡 Al corregir el código que desencadenó la alerta, GitHub la cierra sola ([Análisis de código](https://docs.github.com/es/code-security/concepts/code-scanning/code-scanning)).

**91.** Espera a que termine **CodeQL** en `main` (pestaña **Actions**) y vuelve a **Code scanning** > **Closed**.

**92.** 📸 **Evidencia 11** (`11-codeql-cerrada.png`): la alerta cerrada (**Fixed**).

**93.** 📸 **Evidencia 12** (`12-dependabot-cerradas.png`): **Dependabot** > **Vulnerabilities** > **Closed**, con las alertas de `requests` cerradas.

**94.** Rama `evidencias-parte9` > sube las evidencias 8 a 12 > pull request `Evidencias de la parte 9` con `Closes #` > **Parte 9. Seguridad** > fusiona y borra la rama.

---

## 🔟 Parte 10. Entrega (10 min)

**95.** En el tablero, mueve **Parte 10** a **In Progress**.

**96.** Rama `entrega` > edita `README.md` y añade al final (cambia `TU_USUARIO`, en minúsculas):

```markdown
## Entrega

![Python application](https://github.com/edd-TU_USUARIO/hello-world/actions/workflows/python-app.yml/badge.svg)

- Tablero: [Tarea 3.4](https://github.com/orgs/edd-TU_USUARIO/projects/1)
- Evidencias: [carpeta evidencias](evidencias)
- Paquete: [hello-world](https://github.com/edd-TU_USUARIO/hello-world/pkgs/container/hello-world)
```

Commit: `Añade la entrega al README`.

**97.** Pull request `Entrega` con `Closes #` > **Parte 10. Entrega** > fusiona > borra la rama.

**98.** Comprueba, antes de entregar:
- En el tablero, las diez tarjetas están en **Done**.
- La pestaña **Issues** no tiene ninguna abierta.
- La carpeta `evidencias` tiene las 12 capturas.
- La insignia del README pone **passing** y los tres enlaces funcionan.

---

## 📤 Entrega

En Aules, el enlace de tu repositorio: `https://github.com/edd-TU_USUARIO/hello-world`.

No cambies nada del repositorio, del tablero ni de la organización hasta tener la nota.

## 🆘 Si algo no sale

| Síntoma | Solución |
|---|---|
| Al crear una tarjeta, GitHub pide un repositorio | Has pulsado **Intro**. Pulsa **Esc** y crea la tarjeta con **Ctrl + Intro**. |
| *You can't commit to main because it is a protected branch* | Es la rama protegida (Parte 5): haz el commit en una rama nueva y abre un pull request. |
| GitHub pide **Confirm access** | Confirma tu identidad con GitHub Mobile, tu passkey o tu contraseña. |
| He subido una evidencia a la rama equivocada | Súbela otra vez a la rama del pull request que toca. La copia de más no molesta. |
| No sale ninguna comprobación en el pull request | El workflow tiene que estar en `.github/workflows/` y el YAML, con los espacios exactos. Compáralo línea a línea con el guion. |
| **Merge pull request** sale en gris | Espera a que las comprobaciones estén en verde. Si alguna está en rojo, abre **Details** y corrige el error en la rama. |
| No sale **Public** al cambiar la visibilidad del paquete | Te falta el paso 70: permitir paquetes públicos en la organización. |
| No salen alertas de Dependabot | Comprueba el paso 76, que el pull request de `requests` esté fusionado en `main` y espera unos minutos. |
| No sale la alerta de code scanning | Espera a que termine **CodeQL** en **Actions**. Si no aparece, revisa el paso 78. |
| Una issue no se ha cerrado sola | El pull request no tenía `Closes #N`. Ciérrala a mano con un comentario que enlace el pull request (`#número`). |
| GitHub no bloquea el token | Comprueba que **Push protection** está en **On** (paso 77). |
