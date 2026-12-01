# Guía Completa de GitHub Actions (CI/CD)

> Documento explicativo sobre qué son las **GitHub Actions**, para qué sirven todas sus piezas, cómo funcionan paso a paso y ejemplos reales de dónde se utilizan.

---

## 1. ¿Qué es GitHub Actions y para qué sirve?

**GitHub Actions** es la plataforma de automatización e integración/entrega continua (**CI/CD**) integrada directamente dentro de GitHub.

En palabras simples: te permite decirle a GitHub **"cada vez que pase X cosa en mi repositorio, enciende una computadora temporal en la nube y ejecuta automáticamente estos pasos por mí"**.

### ¿Para qué sirve en la práctica?
1. **Integración Continua (CI — *Continuous Integration*):**
   * Verificar automáticamente que el código nuevo no rompa el proyecto cuando tú o alguien de tu equipo hace `git push` o abre un *Pull Request*.
   * Correr pruebas unitarias (`pytest`, `npm test`, `flutter test`), linters y revisiones de estilo o seguridad.
2. **Entrega y Despliegue Continuo (CD — *Continuous Deployment*):**
   * Compilar tu aplicación (React, Flutter, etc.), construir imágenes Docker y publicarlas en Docker Hub o en la nube (Azure, AWS, Vercel, GitHub Pages) automáticamente al fusionar cambios a `main`.
3. **Automatización del repositorio:**
   * Programar tareas periódicas (ej. todos los lunes generar un reporte o revisar dependencias desactualizadas).
   * Crear *Releases* automáticos con archivos compilados cuando creas una etiqueta de versión (`v1.0.0`).
   * Etiquetar o dar la bienvenida en *Issues* y *Pull Requests*.

---

## 2. ¿Cómo funciona por dentro?

Todo en GitHub Actions funciona mediante archivos de texto en formato **YAML** (`.yml` o `.yaml`) guardados obligatoriamente dentro de esta carpeta en tu repositorio:

```text
tu-repositorio/
└── .github/
    └── workflows/
        ├── ci-pruebas.yml
        └── deploy-produccion.yml
```

Cuando ocurre un evento en GitHub, la plataforma lee esos archivos `.yml` y sigue esta jerarquía:

```text
Evento (Trigger: ej. push a main)
  └── Dispara un Workflow (archivo .yml)
        └── Ejecuta 1 o más Jobs (en Runners / VMs independientes)
              └── Ejecuta Steps en orden secuencial
                    ├── Action reutilizable (uses: ...)
                    └── Comando de terminal (run: ...)
```

---

## 3. Explicación de TODAS las piezas y conceptos clave de GitHub Actions

Aquí está cada componente que forma un flujo de trabajo y para qué sirve exactamente:

### A. `name` (Nombre del Workflow)
Es el título visible que aparece en la pestaña **Actions** de tu repositorio en GitHub.
```yaml
name: CI y Despliegue del Proyecto
```

### B. `on` — Eventos / Disparadores (*Triggers*)
Define **qué** tiene que pasar para que el flujo arranque automáticamente:

| Disparador (`on`) | Para qué sirve |
| :--- | :--- |
| `push` | Se ejecuta cada vez que alguien sube commits (`git push`), normalmente filtrado por rama (`branches: [main]`). |
| `pull_request` | Se ejecuta al abrir o actualizar un PR antes de mezclarlo a `main`. Ideal para validar código de compañeros. |
| `workflow_dispatch` | Agrega un botón manual **"Run workflow"** en la interfaz web de GitHub para lanzarlo cuando tú quieras. |
| `schedule` | Ejecuta tareas por horario usando formato `cron` (ej. `0 8 * * 1` todos los lunes a las 8:00 UTC). |
| `release` | Se activa cuando publicas una nueva versión oficial (*Release*) del proyecto. |
| `paths` / `paths-ignore` | Filtra por carpetas (ej. correr el flujo solo si cambió algo dentro de `backend/`). |

### C. `runs-on` — Runners (Las máquinas donde corre)
Un **Runner** es el servidor virtual limpio donde GitHub ejecuta tus tareas y luego lo destruye al terminar.
* **Runners alojados por GitHub (*GitHub-hosted*):**
  * `ubuntu-latest` (Linux — el más rápido, común y económico).
  * `windows-latest` (Windows Server).
  * `macos-latest` (macOS — necesario si compilas apps iOS).
* **Self-hosted runners:** Tu propio servidor o PC conectada a GitHub si necesitas hardware especial o acceso a una red privada.

### D. `jobs` — Trabajos
Un workflow puede tener uno o varios `jobs`.
* **Por defecto corren en paralelo** (cada job en una máquina distinta y limpia).
* Si quieres que un job espere a que otro termine bien (por ejemplo, *no desplegar si fallaron las pruebas*), usas `needs`:
```yaml
jobs:
  pruebas:
    runs-on: ubuntu-latest
    steps: ...

  despliegue:
    needs: pruebas   # Solo corre si "pruebas" terminó con éxito
    runs-on: ubuntu-latest
    steps: ...
```

### E. `steps` — Pasos (`uses` vs `run`)
Cada `job` tiene una lista de `steps` que sí corren **en orden secuencial**, compartiendo el mismo sistema de archivos de ese runner:
* **`uses:`** Llama a una **Action** ya programada por GitHub o la comunidad (del *GitHub Marketplace*).
  * Ejemplo: `uses: actions/checkout@v4` descarga tu código dentro del runner (sin esto, el runner estaría vacío).
* **`run:`** Ejecuta cualquier comando normal de consola/bash/PowerShell.
  * Ejemplo: `run: pip install -r requirements.txt && pytest`.

### F. Acciones oficiales más importantes (*Core Actions*)
Casi todos los flujos de trabajo utilizan estas acciones base:
1. **`actions/checkout@v4`**: Descarga el código del repositorio dentro del runner.
2. **`actions/setup-python@v5` / `actions/setup-node@v4` / `subosito/flutter-action@v2`**: Instala la versión exacta del lenguaje o SDK que necesita tu proyecto.
3. **`actions/cache@v4`**: Guarda en caché librerías descargadas (`node_modules`, paquetes de `pip`, `.pub-cache`) para que las siguientes ejecuciones tarden segundos en vez de minutos.
4. **`actions/upload-artifact@v4` y `download-artifact@v4`**: Sirven para guardar archivos generados (ej. un `.zip`, un `build/`, un PDF de reporte de pruebas o un APK) y pasarlos a otro job o descargarlos desde la web de GitHub.

### G. `env` y `secrets` — Variables y Seguridad
* **`env`:** Variables de entorno normales (ej. `DJANGO_SETTINGS_MODULE: config.settings`, `PORT: 8000`).
* **`secrets`:** Sirven para guardar contraseñas, tokens de API o llaves de nube (Azure, AWS, Docker Hub) de forma cifrada en **Settings > Secrets and variables > Actions** del repositorio.
  * Se invocan así: `${{ secrets.MI_API_KEY }}`.
  * GitHub los oculta automáticamente en los logs (`***`) para que nadie los vea aunque el repositorio sea público.

### H. `strategy.matrix` — Pruebas en Matriz
Permite ejecutar el mismo job múltiples veces combinando versiones o sistemas operativos automáticamente:
```yaml
strategy:
  matrix:
    python-version: ["3.11", "3.12"]
    os: [ubuntu-latest, windows-latest]
```
Eso lanzará 4 trabajos en paralelo probando todas las combinaciones.

### I. `if` y `environment` — Condicionales y Entornos de Despliegue
* **`if:`** Ejecuta un paso o job solo bajo cierta condición (ej. `if: github.ref == 'refs/heads/main'` o `if: failure()` para enviar una alerta si algo falló).
* **`environment:`** Permite definir entornos como `staging` o `production` y configurar reglas (por ejemplo, exigir que un líder de equipo dé clic en **"Approve"** antes de desplegar a producción).

### J. `permissions` — Permisos del Token (`GITHUB_TOKEN`)
Cada ejecución recibe un token temporal automático llamado `GITHUB_TOKEN`. Con `permissions:` aplicas el principio de mínimo privilegio (por ejemplo, darle solo permiso de lectura al código: `contents: read`).

---

## 4. ¿Dónde se utilizan en el mundo real?

1. **Equipos de desarrollo web y móvil:** Para evitar el clásico *"en mi computadora sí funcionaba"*. Si alguien sube código que rompe un endpoint o una pantalla, GitHub Actions bloquea el *merge* del Pull Request al instante.
2. **Despliegue de APIs y Microservicios (Django, Node.js, Spring, Docker):** Cada cambio aprobado en `main` genera automáticamente la nueva imagen de contenedor y actualiza el servidor en la nube (Azure App Service, ECS, Kubernetes, VPS) sin entrar manualmente por SSH.
3. **Apps Móviles (Flutter / Android / iOS):** Compilan el `.apk` / `.aab` automáticamente cada vez que hay cambios y lo dejan listo como *Artifact* o lo envían a Firebase App Distribution / Play Store.
4. **Auditoría de Seguridad y Calidad:** Escanean si alguien subió accidentalmente una API Key en el código, revisan vulnerabilidades en dependencias (*Dependabot* / *CodeQL*) y miden cobertura de pruebas.

---

## 5. Ejemplo Completo y Práctico

Imagina un proyecto web con **Backend en Python/Django** (con pruebas y Docker) que al aprobar cambios en `main` primero ejecuta las pruebas y, solo si pasan, construye y sube el despliegue.

Archivo: `.github/workflows/ci-cd-backend.yml`

```yaml
name: CI/CD Backend Django

# 1. CUÁNDO SE EJECUTA
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch: # Permite correrlo manualmente desde GitHub

# Permisos mínimos de seguridad
permissions:
  contents: read

jobs:
  # ==========================================
  # JOB 1: Pruebas Automáticas (Integración Continua)
  # ==========================================
  test:
    name: Ejecutar Pruebas Unitarias
    runs-on: ubuntu-latest

    steps:
      # Paso 1: Descargar el código del repo
      - name: Descargar repositorio
        uses: actions/checkout@v4

      # Paso 2: Instalar Python con caché de pip
      - name: Configurar Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      # Paso 3: Instalar dependencias
      - name: Instalar dependencias
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      # Paso 4: Correr pruebas (ejemplo con Django)
      - name: Correr tests de Django
        env:
          DEBUG: "True"
          SECRET_KEY: "clave-temporal-solo-para-tests"
        run: python manage.py test

  # ==========================================
  # JOB 2: Construir y Desplegar (Entrega Continua)
  # ==========================================
  deploy:
    name: Construir imagen Docker y Desplegar
    needs: test # Solo corre si el job "test" pasó sin errores
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Descargar repositorio
        uses: actions/checkout@v4

      # Iniciar sesión usando Secretos (nunca contraseñas en texto plano)
      - name: Iniciar sesión en Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USER }}
          password: ${{ secrets.DOCKER_TOKEN }}

      # Construir y subir la imagen lista para producción
      - name: Build & Push de imagen Docker
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ secrets.DOCKER_USER }}/mi-backend-api:latest
```

### ¿Qué logra este ejemplo en la práctica?
* Si un compañero abre un **Pull Request**, solo corre el job `test` para confirmar que su código no rompe nada (no despliega a producción todavía porque el `if` lo impide).
* Si todo pasa y se hace **merge a `main`**, corren los tests otra vez y, al terminar en verde, GitHub Actions construye la imagen Docker actualizada y la publica automáticamente sin que tengas que ejecutar comandos manuales desde tu laptop.

---

## 6. Resumen rápido (Cheat Sheet)

| Palabra clave | Significado rápido |
| :--- | :--- |
| `name` | Nombre del flujo en la pestaña Actions. |
| `on` | Qué evento lo dispara (`push`, `pull_request`, `schedule`, `workflow_dispatch`). |
| `jobs` | Bloques de trabajo independientes (corren en paralelo por defecto). |
| `needs` | Obliga a un job a esperar a que otro termine con éxito. |
| `runs-on` | Sistema operativo de la máquina virtual (`ubuntu-latest`, `windows-latest`, `macos-latest`). |
| `steps` | Lista de pasos en secuencia dentro de un job. |
| `uses` | Usa una Action prefabricada del Marketplace. |
| `run` | Ejecuta comandos de terminal propios. |
| `with` | Parámetros de entrada para una Action (`uses`). |
| `env` | Variables de entorno públicas o de configuración. |
| `secrets` | Credenciales cifradas guardadas en la configuración de GitHub. |
| `strategy.matrix` | Repite el job probando varias versiones/sistemas a la vez. |
| `if` | Condición lógica para decidir si un job o step se ejecuta o se salta. |
