# Tarea 3.4: tu proyecto en GitHub

Montas en GitHub, **solo con el navegador**, un proyecto con lo visto en las UD3.1, UD3.2 y UD3.3.

Es una práctica individual con 10 partes y hay que hacerlas todas, en orden. Puedes repartirla en varios días: al terminar una parte, sigue otro día por la siguiente.

## ⚠️ Antes de empezar

- **Todo se hace en github.com**, con tu cuenta: sin VS Code, sin Git Bash y sin clonar nada.
- Copia tal cual nombres, textos y mensajes de commit. `TU_USUARIO` es tu usuario de GitHub, en minúsculas.
- Al hacer commit, borra el mensaje y la descripción que propone Copilot y escribe el mensaje del guion. Ignora las revisiones de Copilot y el botón **Watch and fix**.
- Si GitHub te pide **Confirm access**, confirma tu identidad.
- Al empezar cada parte, mueve su tarjeta del tablero a **In Progress**; al terminarla, pasa sola a **Done**.
- Hay **12 evidencias** (📸): capturas de pantalla completa, con la barra de direcciones y la fecha y hora de Windows. Ponles el nombre que indica el paso; las subirás a la carpeta `evidencias`.
- El repositorio es **público**: antes de cada captura, cierra lo que no quieras enseñar.
- Se corrige el historial de GitHub (commits, pull requests, issues, Actions y fechas), no solo el resultado: cada paso deja rastro.
- No borres ni vuelvas a crear el repositorio, la organización, issues ni pull requests, y fusiona siempre con **Merge pull request**. Si te atascas o te equivocas, escribe al profesor con el número de paso y el enlace de tu repositorio.

---

## Parte 1. Tu organización

**1.** Arriba a la derecha, pulsa tu foto de perfil > **Settings**. En la barra lateral, sección **Access**, pulsa **Organizations** > **New organization**.

**2.** Elige el plan gratuito: **Create a free organization**.

**3.** Rellena el formulario:
- **Organization name**: `edd-TU_USUARIO` (por ejemplo, `edd-anaruiz`).
- **Contact email**: tu correo.
- **This organization belongs to**: **My personal account**.

Acepta las condiciones de GitHub y pulsa **Next**.

**4.** Si GitHub te ofrece invitar a miembros, pulsa **Skip this step**. Si te sale una encuesta, sáltala.

**5.** Invita al profesor. Pestaña **People** > **Invite member** > escribe `victorrpf` y elígelo en la lista > **Invite**. En el rol, deja **Member** y pulsa **Send invitation**.

**6.** Comprueba el permiso base. Pestaña **Settings** de la organización > en la barra lateral, **Member privileges**. En **Base permissions** tiene que poner **Read**. Si pone otra cosa, elige **Read**.

Con **Read**, el profesor puede ver tus repositorios, pero no cambiar nada.

**7.** 📸 **Evidencia 1** (`01-invitacion.png`): pestaña **People** > **Invitations**, con la invitación a `victorrpf`.

**8.** 📸 **Evidencia 2** (`02-permiso-base.png`): **Settings** > **Member privileges**, con **Base permissions: Read**.

---

## Parte 2. El tablero de la tarea

**9.** En la página de tu organización, pestaña **Projects** > **New project**. En la ventana **Create project**, elige **Board** (en **Start from scratch**).

**10.** **Project name**: `Tarea 3.4`. **Desmarca** **Import items from repository** y pulsa **Create project**.

**11.** Haz público el tablero. Menú **⋯** de arriba a la derecha > **Settings**. Abajo, en **Danger zone** > **Visibility**, elige **Public**.

**12.** Deja al profesor solo con lectura. En la barra lateral de los ajustes, **Manage access** > **Base role**: **Read**.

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

Ojo: con **Intro** a secas, GitHub pide un repositorio. Pulsa **Esc** y usa **Ctrl + Intro**.

**14.** Asígnate cada tarjeta: púlsala y, en el panel de la derecha, **Assignees** > **Add assignees...** > tu usuario.

**15.** Arrastra **Parte 1** y **Parte 2** a **Done**, y **Parte 3** a **In Progress**.

---

## Parte 3. El repositorio

**16.** En la página de tu organización, pestaña **Repositories** > **New repository**. Rellena:
- **Owner**: `edd-TU_USUARIO`.
- **Repository name**: `hello-world`.
- **Description**: `Tarea 3.4 de Entornos de Desarrollo`.
- **Visibility**: cámbiala a **Public** (sale **Private**).
- Activa **Add README**.
- **Add .gitignore**: escribe `Python` y elígelo. (El `.gitignore` le dice a Git qué archivos no debe guardar en el repositorio. La plantilla de Python excluye los que se generan al ejecutar Python, como la carpeta `__pycache__` o los entornos virtuales `.venv`. En esta práctica no lo notarás, porque no ejecutas Python en tu ordenador, pero en tus proyectos evita subir archivos que sobran.)
- **Add license**: **MIT License**.

Deja vacío el cuadro de Copilot y pulsa **Create repository**.

Tiene que ser público: con GitHub Free, las ramas protegidas y la seguridad solo funcionan en repositorios públicos.

**17.** Enlaza el tablero. Pestaña **Projects** del repositorio > **Link a project** > marca **Tarea 3.4** > **Save**.

**18.** Convierte las tarjetas de las partes 3 a 10 en issues. En el tablero, pulsa la tarjeta **Parte 3. Repositorio**; en el panel que se abre, **Convert to issue** > `hello-world`. Repite con las partes 4 a 10, en orden.

Al fusionar un pull request que lleve `Closes #N` en la **descripción** (el cuadro grande debajo del título), GitHub cierra la issue `#N` y el tablero la pasa a **Done**.

**19.** Primera estrella. En el buscador de arriba, busca `language:python stars:>50000` (repositorios de Python con más de 50 000 estrellas). Entra en uno que te interese y pulsa **Star**.

**20.** Segunda estrella: una herramienta que uses en clase, sea o no de Python. Escribe su dirección en la barra del navegador (por ejemplo, `github.com/microsoft/vscode` o `github.com/git/git`) y pulsa **Star**.

**21.** Tercera estrella: un repositorio que **no sea de Python**, con una búsqueda tuya. Cambia el lenguaje y el número de estrellas (por ejemplo, `language:javascript stars:>10000`), entra en uno que te interese y pulsa **Star**. Apunta la búsqueda: la pondrás en el README.

**22.** 📸 **Evidencia 3** (`03-estrellas.png`): tu foto de perfil > **Stars**, con los tres repositorios.

---

## Parte 4. Hola mundo y pull request

(Esta parte sigue el GitHub flow del tutorial [Hola mundo](https://docs.github.com/es/get-started/using-github/hello-world) de GitHub: rama, commits, pull request, revisión y fusión. Aquí no tienes que hacer nada: sigue por el paso 23.)

**23.** En el tablero, mueve **Parte 4** a **In Progress**.

**24.** Crea la rama. En la página del repositorio, pulsa el selector de ramas (pone `main`), escribe `readme-edits` y pulsa **Create branch readme-edits from main**.

**25.** Edita el README en la rama. Abre `README.md`, pulsa el lápiz (**Edit this file**) y sustituye todo el contenido por este, con tu nombre y tus tres repositorios en el mismo orden (Python, herramienta de clase y tu búsqueda):

```markdown
# hello-world

Repositorio de la Tarea 3.4 de Entornos de Desarrollo (1º DAW).

Hecho por TU_NOMBRE

## Repositorios con estrella

- [propietario/repositorio](https://github.com/propietario/repositorio): por qué lo has elegido, en una frase.
- [propietario/repositorio](https://github.com/propietario/repositorio): por qué lo has elegido, en una frase.
- [propietario/repositorio](https://github.com/propietario/repositorio): por qué lo has elegido, en una frase. Búsqueda: `tu búsqueda`.
```

Escribe solo tu nombre, sin apellidos.

**26.** **Commit changes...** > mensaje `Añade mis repositorios con estrella` (borra la descripción) > deja marcado **Commit directly to the readme-edits branch** > **Commit changes**.

**27.** Crea la carpeta de evidencias. Pestaña **Code**, con la rama `readme-edits` > **Add file > Create new file**. Nombre: `evidencias/README.md` (al escribir la barra, GitHub crea la carpeta). Contenido:

```markdown
# Evidencias de la Tarea 3.4
```

Commit: `Crea la carpeta de evidencias`, en la rama `readme-edits`.

**28.** Sube tus tres primeras evidencias. Entra en la carpeta `evidencias` (rama `readme-edits`) > **Add file > Upload files** > arrastra `01-invitacion.png`, `02-permiso-base.png` y `03-estrellas.png`. Mensaje: `Evidencias de las partes 1 a 3`, en la rama `readme-edits` > **Commit changes**. (Si la subes a otra rama, vuelve a subirla a `readme-edits`: la copia de más no molesta.)

**29.** Pulsa **Compare & pull request**, que sale arriba. Título: `Hola mundo: README y estrellas`. En la descripción, escribe `Closes #` y elige en la lista **Parte 3. Repositorio**. En otra línea, lo mismo con **Parte 4. Hola mundo y pull request**. Pulsa **Create pull request**.

**30.** Revisa tu propio pull request. Pestaña **Files changed**. En `README.md`, pasa el ratón por la línea `Hecho por TU_NOMBRE` y pulsa el **+** azul que sale a la izquierda.

**31.** En el cuadro de comentario, pulsa **Add a suggestion**. Sale un bloque `suggestion` con la línea. Déjalo así:

````
```suggestion
Hecho por TU_NOMBRE, en 1º DAW del IES La Asunción
```
````

Encima del bloque escribe `Añade el curso y el instituto` y pulsa **Comment**.

En tu propio pull request puedes sugerir cambios, pero no aprobarlo.

**32.** Aplica la sugerencia: **Commit suggestion** (o **Commit suggestions**) > deja el mensaje `Apply suggestion from @TU_USUARIO` > **Commit changes**.

**33.** Fusiona. Pestaña **Conversation** (en la vista **Overview**, está en **Merge status**) > **Merge pull request** > **Confirm merge**.

**34.** Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `readme-edits`.

Las issues de las partes 3 y 4 se cierran y pasan a **Done**. (Si alguna sigue abierta, al pull request le faltaba `Closes #N` en la descripción: ciérrala a mano con un comentario que enlace el pull request, `#número`.)

---

## Parte 5. Una rama protegida

**35.** En el tablero, mueve **Parte 5** a **In Progress**.

**36.** Crea un conjunto de reglas (*ruleset*). En el repositorio: **Settings** > en la barra lateral, **Rulesets** > **New ruleset** > **New branch ruleset**.

**37.** Rellena:
- **Ruleset Name**: `Proteger main`.
- **Enforcement status**: cámbialo a **Active** (sale **Disabled**).
- **Target branches** > **Add target** > **Include default branch**.
- Deja marcadas **Restrict deletions** y **Block force pushes**.
- Marca **Require a pull request before merging** y deja **Required approvals** en `0`.

Pulsa **Create**.

Desde ahora nada llega a `main` sin pull request, tampoco lo tuyo. Las aprobaciones van en 0 porque no puedes aprobar tus propios pull requests.

**38.** Intenta cambiar `main` directamente. Pestaña **Code**, rama `main` > `README.md` > lápiz. Añade al final:

```markdown

## Normas

Todos los cambios llegan a `main` con un pull request.
```

Pulsa **Commit changes...**.

GitHub avisa: *You can't commit to main because it is a protected branch*.

**39.** 📸 **Evidencia 4** (`04-rama-protegida.png`): el cuadro **Propose changes** con ese aviso.

**40.** Haz el commit en una rama nueva. Mensaje `Añade las normas del repositorio` (borra la descripción). GitHub propone una rama nueva llamada `TU_USUARIO-patch-1`: cambia ese nombre por `normas` > **Propose changes**. En la página siguiente, título `Normas del repositorio`, descripción `Closes #` > **Parte 5. Rama protegida** > **Create pull request**.

**41.** Sube la evidencia 4 a esta rama: selector de ramas > `normas` > carpeta `evidencias` > **Add file > Upload files** > `04-rama-protegida.png`. Mensaje `Evidencia de la parte 5`, en la rama `normas`. (Si la subes a otra rama, vuelve a subirla a `normas`: la copia de más no molesta.)

**42.** En el pull request: **Merge pull request** > **Confirm merge**. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `normas`.

---

## Parte 6. Un debate

Como trabajas solo, haces de dos personas con tu misma cuenta: una pregunta y otra responde.

**43.** En el tablero, mueve **Parte 6** a **In Progress**.

**44.** Activa los debates. **Settings** > **General** > sección **Features** > marca **Discussions** > **Set up discussions** > **Start discussion** (es un debate de bienvenida).

Los debates (*Discussions*) son para conversaciones abiertas; las issues, para trabajo concreto.

**45.** Haz una pregunta. Pestaña **Discussions** > **New discussion** > categoría **Q&A** > **Get started**. Título: `¿Por qué main está protegida?`. Texto:

```
He intentado editar el README directamente en main y GitHub no me ha dejado. ¿Por qué?
```

Pulsa **Start discussion**.

**46.** Responde a tu pregunta. Abajo, en **Suggest an answer**, escribe y pulsa **Comment**:

```
Porque el ruleset «Proteger main» exige un pull request antes de fusionar. Así cada cambio se puede revisar antes de llegar a main.
```

**47.** En tu respuesta, pulsa **Mark as answer**.

**48.** Cierra la issue de la Parte 6. Pestaña **Issues** > **Parte 6. Debate**. Escribe `Hecho en el debate «¿Por qué main está protegida?».` y pulsa **Close with comment**.

---

## Parte 7. Integración continua

Añades una calculadora y un workflow que ejecuta sus pruebas con pytest en cada push y pull request.

**49.** En el tablero, mueve **Parte 7** a **In Progress**.

**50.** Crea la rama `ci-python` desde `main` con el selector de ramas.

**51.** En la rama `ci-python`: **Add file > Create new file**. Nombre: `calculadora.py`. Contenido:

```python
def sumar(a, b):
    return a + b


if __name__ == "__main__":
    print("2 + 3 =", sumar(2, 3))
```

Commit: `Añade la calculadora`, en la rama `ci-python`. (Si sale *You can't commit to main because it is a protected branch*, estás en `main`: cancela, elige `ci-python` en el selector de ramas y vuelve a crear el archivo.)

**52.** En la rama `ci-python`, crea otro archivo en la raíz del repositorio: `test_calculadora.py`.

```python
from calculadora import sumar


def test_sumar():
    assert sumar(2, 3) == 5
```

Commit: `Añade la prueba de sumar`.

**53.** En la rama `ci-python`, crea otro archivo en la raíz del repositorio: `requirements.txt`.

```
pytest==9.2.0
```

Commit: `Añade las dependencias`.

**54.** En la rama `ci-python`, crea el workflow `.github/workflows/python-app.yml`. Cópialo tal cual: en YAML cuentan los espacios.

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

**55.** Abre el pull request de la rama `ci-python` a `main`. Título: `Integración continua con pytest`. Descripción: `Closes #` > **Parte 7. Integración continua**. **Create pull request**.

Salen dos comprobaciones **build**: primero en amarillo y, en un minuto, en verde (**All checks have passed**). (Si no sale ninguna, el workflow no está en `.github/workflows/` o el YAML tiene mal algún espacio: compáralo línea a línea con el del paso 54 y corrígelo en la rama `ci-python`.)

**56.** Rompe el código a propósito, en la rama `ci-python`: edita `calculadora.py` y cambia `a + b` por `a - b`. Commit: `Rompe sumar a propósito`.

**57.** Vuelve al pull request y espera.

Sale en rojo (**All checks have failed**). En **Details**, el step **Test with pytest** muestra `FAILED test_calculadora.py::test_sumar - assert -1 == 5`.

**58.** 📸 **Evidencia 5** (`05-check-rojo.png`): el log del step **Test with pytest** con la prueba fallida.

Esto es la integración continua: el pull request avisa de que algo se rompe antes de llegar a `main`.

**59.** Arregla el código en la rama `ci-python`: vuelve a poner `a + b`. Commit: `Arregla sumar`.

**60.** Sube la evidencia 5 a la carpeta `evidencias` de la rama `ci-python`. Mensaje: `Evidencia de la parte 7`. (Si la subes a otra rama, vuelve a subirla a `ci-python`: la copia de más no molesta.)

**61.** Cuando esté en verde: **Merge pull request** > **Confirm merge**. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `ci-python`.

---

## Parte 8. Release y paquete

Exiges que pasen las pruebas y publicas la calculadora como imagen de Docker con un release.

**62.** En el tablero, mueve **Parte 8** a **In Progress**.

**63.** Exige la comprobación de CI. **Settings** > **Rulesets** > `Proteger main`. Marca **Require status checks to pass** > **Add checks** > escribe `build` y marca **build** (*GitHub Actions*). Abajo del todo, pulsa **Save changes**.

Desde ahora, un pull request con las pruebas en rojo no se puede fusionar.

**64.** Crea la rama `docker` desde `main`.

**65.** En la rama `docker`, crea el archivo `Dockerfile` en la raíz del repositorio (al mismo nivel que `calculadora.py`, no dentro de ninguna carpeta). Se llama `Dockerfile`, sin extensión y con la D mayúscula:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY calculadora.py .
CMD ["python", "calculadora.py"]
```

Commit: `Añade el Dockerfile`.

Cada línea del Dockerfile empieza por una instrucción: `FROM` elige la imagen de partida (con Python), `WORKDIR` crea la carpeta de trabajo, `COPY` copia la calculadora y `CMD` la ejecuta al arrancar.

**66.** En la rama `docker`, crea el workflow `.github/workflows/publicar-imagen.yml` (ejemplo de la documentación de GitHub).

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
      # Calcula las etiquetas de la imagen a partir del tag del release (lo crearás en el paso 70)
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

**67.** Abre el pull request de la rama `docker` a `main`. Título: `Publicar la imagen de Docker`. Sin `Closes`.

Despliega las comprobaciones (flecha **∨**): las dos **build** llevan **Required**.

**68.** 📸 **Evidencia 6** (`06-check-obligatorio.png`): el cuadro de fusión con la lista desplegada y las dos **build** como **Required**.

**69.** Cuando esté en verde: **Merge pull request** > **Confirm merge**. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `docker`. (Mientras no esté en verde, **Merge pull request** sale en gris. Si alguna comprobación sale en rojo, abre **Details** y corrige el error en la rama `docker`.)

**70.** Publica el release. Pestaña **Code** > a la derecha, **Releases** > **Create a new release**.
- **Tag** > **Select tag**: escribe `v1.0.0` > **Create new tag** > **Create**.
- **Release title**: `Versión 1.0.0`.
- Pulsa **Generate release notes**.

Pulsa **Publish release**.

Un release empaqueta una versión a partir de un tag de Git.

**71.** Pestaña **Actions**: el workflow **Publicar la imagen de Docker** se está ejecutando. Espera a que salga en verde (menos de un minuto).

**72.** Permite paquetes públicos en tu organización. Página de la organización > **Settings** > en la barra lateral, **Packages** > en **Package creation**, marca **Public** > **Save**. Sin este paso, en el 73 no te saldrá **Public**.

**73.** Página de la organización > pestaña **Packages** > `hello-world` (pone **Private**) > abajo a la derecha, **Package settings** > **Danger Zone** > **Change visibility** > **Public**. Escribe `hello-world` para confirmarlo y pulsa **I understand the consequences, change package visibility**. (Si no sale **Public**, te falta el paso 72.)

**74.** 📸 **Evidencia 7** (`07-paquete.png`): la página del paquete (pulsa `hello-world` arriba a la izquierda), con la orden `docker pull ghcr.io/edd-tu_usuario/hello-world:latest` y las versiones `latest` y `v1.0.0`.

**75.** Rama `evidencias-parte8` desde `main` > sube `06-check-obligatorio.png` y `07-paquete.png` a `evidencias` > pull request `Evidencias de la parte 8` con `Closes #` en la descripción > **Parte 8. Release y paquete** > fusiona. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `evidencias-parte8`.

---

## Parte 9. Seguridad

**76.** En el tablero, mueve **Parte 9** a **In Progress**.

### Política de seguridad

**77.** Pestaña **Security and quality** > en la barra lateral, **Security policy** > **Start setup**. GitHub abre un `SECURITY.md` de ejemplo. **Commit changes...** > mensaje `Añade la política de seguridad` > rama nueva `seguridad` > **Propose changes** > **Create pull request**. Fusiónalo. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `seguridad`.

### Activar las funciones de seguridad

**78.** **Settings** > en la barra lateral, sección **Security and quality**, **Advanced Security**. Deja así cada interruptor:
- **Dependency graph**: **On**.
- **Dependabot alerts**: **On**.
- **Dependabot security updates**: **On**.

**79.** Más abajo, en **Secret Protection**, pulsa **Enable** > **Enable Secret Protection**. Después, pon **Push protection** en **On**.

**80.** En **CodeQL analysis**, pulsa **Set up** > **Default**. En la ventana verás los lenguajes **GitHub Actions** y **Python**. Pulsa **Enable CodeQL**.

La primera vez, CodeQL tarda unos minutos.

### Dependabot

**81.** Rama `dependencias` desde `main` > edita `requirements.txt` y deja:

```
pytest==9.2.0
requests==2.31.0
```

Commit: `Añade requests`. Pull request `Añade requests` > fusiónalo cuando esté en verde. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `dependencias`.

La versión 2.31.0 de `requests` es antigua a propósito: tiene vulnerabilidades conocidas.

**82.** Espera un par de minutos y abre **Security and quality** > **Dependabot** > **Vulnerabilities**.

Tres alertas de `requests` (**Moderate**), en `requirements.txt`. (Si no sale ninguna, comprueba que en el paso 78 dejaste **Dependabot alerts** en **On** y que el pull request `Añade requests` está fusionado en `main`, y espera unos minutos.)

**83.** 📸 **Evidencia 8** (`08-dependabot.png`): la lista de alertas de Dependabot.

**84.** Pestaña **Pull requests**: Dependabot ha abierto `Bump requests from 2.31.0 to …`, con las etiquetas `dependencies` y `python`. Ábrelo y fusiónalo cuando esté en verde. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `dependabot/pip/requests-…`.

### Secret scanning

**85.** Crea un token de prueba sin permisos. Foto de perfil > **Settings** > **Developer settings** > **Personal access tokens** > **Fine-grained tokens** > **Generate new token**. Nombre: `prueba-push-protection`. **Expiration**: **1 day**. **Repository access**: **Public repositories**. No añadas permisos. Pulsa **Generate token** y copia el token.

**86.** En el repositorio, rama `main` > **Add file > Create new file**. Nombre: `config.py`. Contenido, con tu token entre las comillas:

```python
TOKEN = "pega_aquí_tu_token"
```

**Commit changes...** > rama nueva `secreto` > **Propose changes**.

GitHub bloquea el commit: *Secret scanning found a GitHub Personal Access Token secret on line 1.* (Si no lo bloquea, **Push protection** no estaba en **On**: borra el token como en el paso 89, actívala como en el paso 79 y repite desde el paso 85.)

**87.** 📸 **Evidencia 9** (`09-secreto-bloqueado.png`): el cuadro **Secret scanning**. **No marques ningún motivo ni pulses Allow Secret.**

**88.** Pulsa **Cancel** y sal sin guardar: **Cancel changes**.

**89.** Borra el token: **Settings** > **Developer settings** > **Personal access tokens** > **Fine-grained tokens** > `prueba-push-protection` > **Delete**.

Si un secreto llega a publicarse, borrarlo con un commit no basta: hay que revocarlo.

### Code scanning

**90.** **Security and quality** > **Code scanning**.

Una alerta: **Workflow does not contain permissions** (**Medium**), en `.github/workflows/python-app.yml`. Si no sale, espera a que termine **CodeQL** en la pestaña **Actions**; si sigue sin salir, revisa el paso 80.

**91.** 📸 **Evidencia 10** (`10-codeql.png`): la lista de alertas de code scanning.

**92.** Abre la alerta: el workflow de CI no limita los permisos del `GITHUB_TOKEN`. Corrígelo a mano, sin **Generate fix**: rama `permisos` desde `main` > edita `.github/workflows/python-app.yml` y añade debajo de `on: [push, pull_request]`, sin espacios al principio:

```yaml
# El GITHUB_TOKEN solo puede leer el código
permissions:
  contents: read
```

Commit: `Limita los permisos del workflow`. Pull request `Limita los permisos del workflow` > fusiona cuando esté en verde. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `permisos`.

Al corregir el código, GitHub cierra la alerta sola.

**93.** Espera a que termine **CodeQL** en `main` (pestaña **Actions**) y vuelve a **Code scanning** > **Closed**.

**94.** 📸 **Evidencia 11** (`11-codeql-cerrada.png`): la alerta cerrada (**Fixed**).

**95.** 📸 **Evidencia 12** (`12-dependabot-cerradas.png`): **Dependabot** > **Vulnerabilities** > **Closed**, con las alertas de `requests` cerradas.

**96.** Rama `evidencias-parte9` > sube las evidencias 8 a 12 > pull request `Evidencias de la parte 9` con `Closes #` en la descripción > **Parte 9. Seguridad** > fusiona. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `evidencias-parte9`.

---

## Parte 10. Entrega

**97.** En el tablero, mueve **Parte 10** a **In Progress**.

**98.** Rama `entrega` > edita `README.md` y añade al final (cambia `TU_USUARIO`, en minúsculas):

```markdown
## Entrega

![Python application](https://github.com/edd-TU_USUARIO/hello-world/actions/workflows/python-app.yml/badge.svg)

- Tablero: [Tarea 3.4](https://github.com/orgs/edd-TU_USUARIO/projects/1)
- Evidencias: [carpeta evidencias](evidencias)
- Paquete: [hello-world](https://github.com/edd-TU_USUARIO/hello-world/pkgs/container/hello-world)
```

Commit: `Añade la entrega al README`.

**99.** Pull request `Entrega` con `Closes #` en la descripción > **Parte 10. Entrega** > fusiona. Espera a que termine la fusión (arriba, junto al título, sale **Merged**) y pulsa **Delete branch** para borrar la rama `entrega`.

**100.** Comprueba, antes de entregar:
- En el tablero, las diez tarjetas están en **Done**.
- La pestaña **Issues** no tiene ninguna abierta. (Si queda alguna, a su pull request le faltaba `Closes #N`: ciérrala a mano con un comentario que enlace el pull request, `#número`.)
- La carpeta `evidencias` tiene las 12 capturas.
- La insignia del README pone **passing** y los tres enlaces funcionan.

---

## 📤 Entrega

En Aules, el enlace de tu repositorio: `https://github.com/edd-TU_USUARIO/hello-world`.

No cambies nada del repositorio, del tablero ni de la organización hasta tener la nota.
