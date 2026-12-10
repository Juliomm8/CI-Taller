# CI-Taller | Integración continua con Spring Boot

![GitHub Actions](https://github.com/Juliomm8/CI-Taller/actions/workflows/ci.yml/badge.svg?branch=main)
![Java 17](https://img.shields.io/badge/Java-17-blue)
![Spring Boot 3.3.5](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen)
![Maven](https://img.shields.io/badge/Build-Maven-red)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED)

**Asignatura:** ISWZ2202 — Diseño y Arquitectura de Software<br>
**Actividad:** Taller de Integración Continua (Semana 12)<br>
**Repositorio:** [Juliomm8/CI-Taller](https://github.com/Juliomm8/CI-Taller)<br>
**Workflow:** `.github/workflows/ci.yml`

---

## 1. ¿De qué trata este proyecto?

Este proyecto implementa un proceso de **Integración Continua (CI)** para una aplicación pequeña desarrollada con Spring Boot.

La idea es que cada vez que se publica un cambio en la rama `main`, GitHub Actions ejecute automáticamente una serie de comprobaciones: prepara el entorno, compila el proyecto, ejecuta las pruebas automatizadas y, si todo termina correctamente, construye una imagen Docker.

Así podemos detectar un error antes de continuar con los siguientes pasos. El pipeline no solo comprueba que el código compile: también verifica el comportamiento de la aplicación mediante pruebas y comprueba que se pueda construir su imagen.

## 2. Tecnologías utilizadas

| Tecnología | Uso en el proyecto |
|---|---|
| Java 17 | Lenguaje y entorno de ejecución |
| Spring Boot 3.3.5 | Aplicación web |
| Maven | Compilación y ejecución de pruebas |
| JUnit 5 | Pruebas unitarias |
| Spring Boot Test y MockMvc | Prueba de integración del endpoint |
| Git y GitHub | Control de versiones y repositorio |
| GitHub Actions | Automatización del pipeline |
| Docker | Construcción de la imagen de la aplicación |

## 3. ¿Qué hace la aplicación?

La aplicación contiene un servicio que genera saludos y un controlador que lo expone mediante una petición HTTP.

- `SaludoService`: contiene la lógica para generar el saludo.
- `SaludoController`: recibe la petición y utiliza el servicio.
- `Application`: inicia la aplicación Spring Boot.

**Ejemplo de petición:**

```http
GET /api/saludo?nombre=Ana
```

**Respuesta:**

```text
Hola, Ana
```

Si no se envía un nombre o llega vacío, la respuesta es:

```text
Hola, estudiante
```

## 4. ¿Cómo funciona el pipeline?

El workflow está definido en `.github/workflows/ci.yml` y se ejecuta cuando se hace un `push` a la rama `main`.

### Flujo de trabajo

```mermaid
flowchart TD
    A["Push a main"] --> B["GitHub Actions inicia el workflow"]
    B --> C["Checkout: descarga el repositorio"]
    C --> D["Configura Java 17"]
    D --> E["mvn clean verify"]
    E --> F{"¿Compilación y pruebas correctas?"}
    F -->|No| G["La ejecución termina en failure"]
    F -->|Sí| H["docker build -t myapp:latest ."]
    H --> I["Imagen Docker construida"]
    I --> J["Ejecución exitosa"]
```

### Explicación de los pasos

1. **Disparador — `push` a `main`:** cada cambio publicado en la rama principal inicia el workflow.
2. **Checkout repository:** descarga el contenido del repositorio en el servidor de GitHub Actions.
3. **Set up JDK 17:** configura Java 17 con la distribución Eclipse Temurin y habilita la caché de dependencias Maven.
4. **Build and test with Maven:** ejecuta `mvn clean verify`. Maven limpia los resultados anteriores, compila y ejecuta las pruebas unitarias y de integración.
5. **Build Docker image:** si el paso anterior termina correctamente, ejecuta `docker build -t myapp:latest .` y construye la imagen.

El workflow utiliza `actions/checkout@v7` y `actions/setup-java@v6`. También declara el permiso `contents: read`, necesario para leer el contenido del repositorio durante la ejecución.

**Importante:** si Maven falla, GitHub Actions no ejecuta el paso de Docker. Esto permite evitar la construcción de una imagen cuando el proyecto no supera las pruebas.

## 5. Pruebas automatizadas

El comando utilizado en el pipeline es:

```bash
mvn clean verify
```

En el proyecto se configuraron dos clases de pruebas:

### Pruebas unitarias — `SaludoServiceTest`

Comprueban directamente la lógica de `SaludoService`, sin levantar el contexto de Spring:

- Verifica que el nombre se recorte y se genere el saludo esperado.
- Verifica que, cuando no se proporciona un nombre, se devuelva el saludo predeterminado.

### Prueba de integración — `SaludoControllerIT`

Utiliza `@SpringBootTest` y `MockMvc` para comprobar que el contexto de Spring se carga y que el endpoint `/api/saludo` devuelve el estado HTTP 200 y el contenido esperado.

La clase termina en `IT` y Maven Failsafe está configurado en el `pom.xml` para ejecutarla durante la fase `verify`.

### Resultado de la ejecución exitosa

En la ejecución verde de GitHub Actions se reportó:

| Clase de prueba | Ejecutadas | Correctas | Fallidas |
|---|---:|---:|---:|
| `SaludoServiceTest` | 2 | 2 | 0 |
| `SaludoControllerIT` | 1 | 1 | 0 |
| **Total** | **3** | **3** | **0** |

Estos resultados corresponden a la ejecución CI enlazada en la sección de evidencias, no a una estimación.

## 6. Construcción de la imagen Docker

El proyecto incluye un `Dockerfile` en la raíz. Utiliza `eclipse-temurin:17-jre` como imagen base, crea el directorio de trabajo `/app`, copia el JAR generado por Maven, expone el puerto 8080 y configura el comando para iniciar la aplicación.

El pipeline construye la imagen con:

```bash
docker build -t myapp:latest .
```

La construcción se realiza **después** de `mvn clean verify`. En la ejecución exitosa se completó la construcción y Docker asignó a la imagen la etiqueta `myapp:latest`.

El alcance de este taller llega hasta construir la imagen: el workflow no la publica en Docker Hub ni en otro registro y tampoco realiza un despliegue.

## 7. Prueba controlada: cómo comprobamos que CI detecta un error

Para verificar que el pipeline detectara un problema real, se modificó intencionalmente la expectativa de una prueba unitaria en `SaludoServiceTest`.

La prueba esperaba:

```text
Hola, Ana (fallo intencional)
```

Pero el servicio devolvía:

```text
Hola, Ana
```

Maven detectó que el resultado real no coincidía con el esperado. En el registro de la ejecución se observa:

- La prueba `saluda_con_el_nombre_recortado` falló.
- Maven reportó `BUILD FAILURE`.
- El trabajo de GitHub Actions terminó en `failure`.
- El paso de construcción Docker quedó omitido (`skipped`).

**Ejecución roja:** [ver la ejecución #2 en GitHub Actions](https://github.com/Juliomm8/CI-Taller/actions/runs/48486096740).

## 8. Corrección y resultado final

Después de comprobar la falla, se restauró la expectativa correcta de la prueba y se publicó el cambio en la rama `main`.

En la siguiente ejecución:

- Las dos pruebas unitarias finalizaron correctamente.
- La prueba de integración finalizó correctamente.
- Maven reportó `BUILD SUCCESS`.
- Docker construyó la imagen `myapp:latest`.
- El trabajo `build` terminó con estado `success`.

**Ejecución verde:** [ver la ejecución #3 en GitHub Actions](https://github.com/Juliomm8/CI-Taller/actions/runs/48487338177).

## 9. Evidencias

Las capturas de esta carpeta documentan la configuración del workflow, la detección del error y la ejecución corregida. Cada imagen se ha nombrado según lo que demuestra.

| Captura | Qué demuestra |
|---|---|
| [01-repositorio.png](evidencias/01-repositorio.png) | Vista del repositorio en GitHub durante la configuración inicial, antes de incorporar este README. |
| [02-workflow-yaml.png](evidencias/02-workflow-yaml.png) | Configuración real de `ci.yml`. |
| [03-ci-fallido.png](evidencias/03-ci-fallido.png) | Resumen de la ejecución roja. |
| [04-detalle-error-maven.png](evidencias/04-detalle-error-maven.png) | Aserción que falló y diferencia entre valor esperado y obtenido. |
| [05-pruebas-maven-correctas.png](evidencias/05-pruebas-maven-correctas.png) | Salida local de Maven: integración aprobada y `BUILD SUCCESS`. |
| [06-docker-correcto.png](evidencias/06-docker-correcto.png) | Construcción de la imagen con la etiqueta `myapp:latest`. |
| [07-ci-exitoso.png](evidencias/07-ci-exitoso.png) | Resumen de la ejecución verde. |
| [08-historial-commits.png](evidencias/08-historial-commits.png) | Secuencia de commits del proceso. |

### 9.1 Repositorio

![Repositorio en GitHub](evidencias/01-repositorio.png)

### 9.2 Workflow

![Archivo ci.yml](evidencias/02-workflow-yaml.png)

### 9.3 Ejecución fallida

![Ejecución fallida](evidencias/03-ci-fallido.png)

### 9.4 Detalle del error

![Detalle del error de Maven](evidencias/04-detalle-error-maven.png)

### 9.5 Pruebas aprobadas

![Salida local de Maven con la integración aprobada](evidencias/05-pruebas-maven-correctas.png)

### 9.6 Construcción Docker

![Construcción Docker](evidencias/06-docker-correcto.png)

### 9.7 Ejecución exitosa

![Ejecución exitosa](evidencias/07-ci-exitoso.png)

### 9.8 Historial de commits

![Historial de commits](evidencias/08-historial-commits.png)

## 10. Cómo reproducir el proyecto localmente

Para ejecutar estos pasos en un computador se necesita Java 17, Maven y Docker instalados.

**1. Ejecutar compilación y pruebas:**

```bash
mvn clean verify
```

**2. Construir la imagen Docker:**

```bash
docker build -t myapp:latest .
```

**3. Iniciar un contenedor:**

```bash
docker run --rm -p 8080:8080 myapp:latest
```

**4. Probar el endpoint:**

Abrir en el navegador:

```text
http://localhost:8080/api/saludo?nombre=Ana
```

La respuesta esperada es `Hola, Ana`.

## 11. Historial de cambios

Los commits principales del proceso son:

| Commit | Descripción |
|---|---|
| [`a5ed7be`](https://github.com/Juliomm8/CI-Taller/commit/a5ed7be66e88b073d8c09ecc5e303e1cd8ecf645) | Configuración inicial del proyecto y del pipeline. |
| [`8b4681d`](https://github.com/Juliomm8/CI-Taller/commit/8b4681d08b362d7d76f4e8c1bd5fd91a4c8be8d2) | Prueba controlada para demostrar la detección de errores. |
| [`90fb931`](https://github.com/Juliomm8/CI-Taller/commit/90fb931cb0299b7e86a2c2536876772bf462ed26) | Restauración de la prueba y recuperación del pipeline. |

## 12. Conclusión

Con este taller se comprobó cómo automatizar la compilación, las pruebas y la construcción de una imagen Docker mediante GitHub Actions.

La prueba controlada permitió observar qué sucede cuando una validación falla: Maven informa el error y el pipeline no continúa con la construcción de Docker. Después de corregir la prueba, la ejecución volvió a completarse correctamente.

El resultado es un proceso de Integración Continua que se activa con cada `push` a `main`, verifica dos pruebas unitarias y una prueba de integración y construye la imagen `myapp:latest` cuando todas las validaciones pasan.

---

**Repositorio:** [Juliomm8/CI-Taller](https://github.com/Juliomm8/CI-Taller)<br>
**Archivo del workflow:** [ci.yml](https://github.com/Juliomm8/CI-Taller/blob/main/.github/workflows/ci.yml)<br>
**Ejecución fallida:** [run #2](https://github.com/Juliomm8/CI-Taller/actions/runs/48486096740)<br>
**Ejecución exitosa:** [run #3](https://github.com/Juliomm8/CI-Taller/actions/runs/48487338177)
