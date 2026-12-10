<div align="center">

# Taller de Integración Continua
### Aplicación Spring Boot · Maven · GitHub Actions · Docker

[![CI](https://github.com/Juliomm8/CI-Taller/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Juliomm8/CI-Taller/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen)
![Maven](https://img.shields.io/badge/Build-Maven-red)
![Docker](https://img.shields.io/badge/Container-Docker-2496ED)

**Asignatura:** ISWZ2202 — Diseño y Arquitectura de Software  
**Actividad:** Taller de Integración Continua  
**Repositorio:** [Juliomm8/CI-Taller](https://github.com/Juliomm8/CI-Taller)

</div>

---

## Acerca del proyecto

Este trabajo muestra cómo automatizar la revisión de una aplicación Java utilizando **Integración Continua (CI)**. Para hacerlo, se desarrolló una aplicación sencilla con Spring Boot y se configuró un flujo de trabajo en GitHub Actions.

La idea es que el proyecto no dependa únicamente de que alguien lo ejecute manualmente para saber si sigue funcionando. Cada vez que se publica un cambio en la rama \`main\`, GitHub Actions prepara el entorno, compila la aplicación, ejecuta las pruebas automatizadas y, si todo sale bien, construye una imagen Docker.

De esta manera, si un cambio introduce un error, el pipeline lo detecta y muestra en qué etapa ocurrió. Si las validaciones pasan, el proceso continúa hasta construir la imagen de la aplicación.

> **Alcance:** esta actividad llega hasta la construcción de la imagen Docker. No se configura su publicación en Docker Hub ni el despliegue de la aplicación en un servidor, porque esos pasos no forman parte de lo solicitado en la rúbrica.

## Contenido

- [1. Objetivo y funcionamiento general](#1-objetivo-y-funcionamiento-general)
- [2. Aplicación desarrollada](#2-aplicación-desarrollada)
- [3. Tecnologías utilizadas](#3-tecnologías-utilizadas)
- [4. Flujo de Integración Continua](#4-flujo-de-integración-continua)
- [5. Pruebas automatizadas](#5-pruebas-automatizadas)
- [6. Construcción de la imagen Docker](#6-construcción-de-la-imagen-docker)
- [7. Prueba de error y corrección](#7-prueba-de-error-y-corrección)
- [8. Evidencias del trabajo](#8-evidencias-del-trabajo)
- [9. Cómo ejecutar el proyecto](#9-cómo-ejecutar-el-proyecto)
- [10. Uso de herramientas de Inteligencia Artificial](#10-uso-de-herramientas-de-inteligencia-artificial)
- [11. Relación con los criterios de la actividad](#11-relación-con-los-criterios-de-la-actividad)

---

## 1. Objetivo y funcionamiento general

El objetivo es configurar un proceso que compruebe automáticamente que la aplicación se puede compilar y que sus funciones principales siguen respondiendo correctamente después de cada cambio.

El flujo se organiza en cuatro momentos:

1. **Se publica un cambio:** se realiza un \`push\` a la rama \`main\`.
2. **GitHub Actions prepara el entorno:** descarga el repositorio y configura Java 17.
3. **Maven valida el proyecto:** compila el código y ejecuta las pruebas unitarias y de integración.
4. **Docker construye la imagen:** este paso solamente se ejecuta si Maven termina correctamente.

La ventaja de este orden es que no se construye una imagen a partir de una versión que ya presenta errores en sus pruebas.

## 2. Aplicación desarrollada

Para comprobar el pipeline se creó una aplicación pequeña con Spring Boot. Su función es recibir una petición HTTP y devolver un saludo. Aunque la funcionalidad es sencilla, permite comprobar tanto la lógica interna como la comunicación a través de un endpoint.

### ¿Cómo funciona?

La aplicación expone el endpoint:

\`GET /api/saludo?nombre=Ana\`

Si se envía el nombre Ana, la respuesta es:

~~~text
Hola, Ana
~~~

Si no se envía un nombre o el parámetro llega vacío, la aplicación utiliza un saludo predeterminado:

~~~text
Hola, estudiante
~~~

### Organización del código

| Archivo | Responsabilidad |
|---|---|
| \`Application.java\` | Es el punto de entrada. Inicia la aplicación Spring Boot. |
| \`SaludoController.java\` | Recibe las peticiones HTTP en \`/api/saludo\` y solicita el saludo al servicio. |
| \`SaludoService.java\` | Contiene la lógica para construir el saludo y manejar el caso en que no se proporciona un nombre. |
| \`SaludoServiceTest.java\` | Comprueba de manera unitaria el comportamiento del servicio. |
| \`SaludoControllerIT.java\` | Comprueba la integración del endpoint con el contexto de Spring. |

Esta separación permite probar la lógica del servicio sin levantar toda la aplicación y, por separado, verificar que el controlador responde correctamente cuando recibe una petición.

## 3. Tecnologías utilizadas

| Tecnología | Para qué se utiliza |
|---|---|
| **Java 17** | Lenguaje y entorno de ejecución de la aplicación. |
| **Spring Boot 3.3.5** | Facilita la creación de la aplicación web y del endpoint REST. |
| **Maven** | Administra las dependencias, compila el código y ejecuta las pruebas. |
| **JUnit 5** | Permite escribir y ejecutar las pruebas automatizadas. |
| **Spring Boot Test y MockMvc** | Permiten probar el endpoint sin necesitar un navegador ni levantar un servidor externo. |
| **Git y GitHub** | Permiten controlar las versiones y almacenar el proyecto. |
| **GitHub Actions** | Ejecuta automáticamente el proceso de integración continua. |
| **Docker** | Empaqueta la aplicación compilada en una imagen que puede ejecutarse en un contenedor. |

## 4. Flujo de Integración Continua

La configuración se encuentra en:

[\`.github/workflows/ci.yml\`](.github/workflows/ci.yml)

El workflow tiene el nombre **CI Spring Boot - Mera** y está configurado para ejecutarse únicamente cuando se realiza un \`push\` a la rama \`main\`.

### Diagrama del proceso

~~~mermaid
flowchart TD
    A["Push a la rama main"] --> B["GitHub Actions inicia el workflow"]
    B --> C["Checkout: descarga el repositorio"]
    C --> D["Configura Java 17 Temurin"]
    D --> E["Maven: mvn clean verify"]
    E --> F{"¿Compilación y pruebas correctas?"}
    F -->|No| G["La ejecución termina en failure"]
    F -->|Sí| H["Docker: docker build -t myapp:latest ."]
    H --> I["Imagen myapp:latest construida"]
    I --> J["Workflow finalizado correctamente"]
~~~

### ¿Qué hace cada paso del archivo YAML?

**1. Disparador del workflow — \`push\` a \`main\`**

Esta configuración indica cuándo debe comenzar la automatización. En nuestro caso, no se ejecuta por cualquier actividad del repositorio: se inicia cuando se publica un cambio en la rama principal. Esto permite revisar las modificaciones que se incorporan al proyecto.

**2. Permisos — \`contents: read\`**

Se establece que el workflow necesita permiso de lectura sobre el contenido del repositorio. Es suficiente para descargar los archivos y ejecutar las comprobaciones, sin conceder permisos de escritura que no se necesitan en esta actividad.

**3. Sistema de ejecución — \`ubuntu-latest\`**

GitHub Actions utiliza una máquina virtual con Ubuntu para realizar el trabajo. No es necesario que el computador del estudiante permanezca encendido mientras se ejecuta el pipeline.

**4. Checkout — \`actions/checkout@v7\`**

Este paso descarga el contenido del repositorio en la máquina virtual. Sin él, los siguientes pasos no tendrían acceso al código fuente, al archivo \`pom.xml\` ni al Dockerfile.

**5. Configuración de Java — \`actions/setup-java@v6\`**

Se instala y configura Java 17 utilizando la distribución Eclipse Temurin. También se habilita la caché de dependencias de Maven para reutilizar archivos descargados en ejecuciones posteriores y evitar descargas innecesarias.

**6. Compilación y pruebas — \`mvn clean verify\`**

Este comando realiza la validación principal del proyecto. Primero limpia los archivos generados anteriormente, después compila el código y ejecuta las pruebas unitarias. Durante la fase de verificación también se ejecutan las pruebas de integración configuradas con Maven Failsafe.

Si una prueba falla, Maven devuelve un resultado de error y GitHub Actions detiene el trabajo. Por eso el paso de Docker no se ejecuta cuando el proyecto no supera las validaciones.

**7. Construcción de Docker — \`docker build -t myapp:latest .\`**

Cuando Maven termina correctamente, Docker utiliza el Dockerfile de la raíz para construir la imagen. La etiqueta asignada es \`myapp:latest\`, tal como solicita la rúbrica.

Es importante aclarar que este paso construye la imagen en el entorno de GitHub Actions. No la publica en Docker Hub ni realiza un despliegue.

### Archivo YAML utilizado

El workflow completo se puede consultar directamente en GitHub:

[**Abrir ci.yml**](https://github.com/Juliomm8/CI-Taller/blob/main/.github/workflows/ci.yml)

## 5. Pruebas automatizadas

Las pruebas permiten comprobar que la aplicación no solamente compila, sino que también mantiene el comportamiento esperado.

En este proyecto se implementaron dos tipos de pruebas para cubrir diferentes partes de la aplicación.

### Pruebas unitarias — \`SaludoServiceTest\`

Estas pruebas se concentran en el servicio, sin necesidad de iniciar el contexto completo de Spring.

Se comprueban dos situaciones:

- **Nombre con espacios:** se envía el texto \`"  Ana "\` y se verifica que el resultado sea \`"Hola, Ana"\`. Así se comprueba que el servicio elimina los espacios sobrantes.
- **Nombre vacío:** se envía una cadena vacía y se verifica que el servicio responda \`"Hola, estudiante"\`.

Estas pruebas ayudan a detectar errores en la lógica del servicio de forma rápida.

### Prueba de integración — \`SaludoControllerIT\`

Esta prueba verifica que las partes principales de la aplicación trabajen juntas. Para ello utiliza \`@SpringBootTest\` y \`MockMvc\`.

La prueba realiza una petición al endpoint \`/api/saludo\`, enviando el nombre Luis. Después comprueba dos resultados: que la respuesta tenga el estado HTTP 200 y que el contenido sea \`"Hola, Luis"\`.

A diferencia de la prueba unitaria, aquí también se comprueba que Spring cargue la aplicación y conecte correctamente el controlador con el servicio.

### Resultado comprobado en GitHub Actions

En la ejecución exitosa más reciente, la salida de Maven reportó los siguientes resultados:

| Clase de prueba | Pruebas ejecutadas | Fallidas | Resultado |
|---|---:|---:|---|
| \`SaludoServiceTest\` | 2 | 0 | Correcto |
| \`SaludoControllerIT\` | 1 | 0 | Correcto |
| **Total** | **3** | **0** | **BUILD SUCCESS** |

La ejecución se puede revisar en el registro real de GitHub Actions:

[**Ver ejecución exitosa #4**](https://github.com/Juliomm8/CI-Taller/actions/runs/48495302453)

## 6. Construcción de la imagen Docker

Docker se utiliza para empaquetar la aplicación compilada en una imagen. De esta forma, la aplicación puede ejecutarse en un contenedor con el entorno de Java que necesita.

El proyecto contiene un Dockerfile propio en la raíz del repositorio:

~~~dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
~~~

### ¿Qué significa cada instrucción?

- **FROM eclipse-temurin:17-jre:** utiliza una imagen base que contiene el entorno de ejecución de Java 17. Se utiliza la versión JRE porque para ejecutar el JAR no se necesita todo el kit de desarrollo.
- **WORKDIR /app:** establece el directorio de trabajo dentro del contenedor.
- **COPY target/*.jar app.jar:** copia el archivo JAR que Maven generó durante la compilación y lo deja con el nombre \`app.jar\`.
- **EXPOSE 8080:** documenta el puerto que utiliza la aplicación.
- **ENTRYPOINT:** indica que, al iniciar el contenedor, se debe ejecutar la aplicación con Java.

### Comando de construcción

El workflow ejecuta:

~~~bash
docker build -t myapp:latest .
~~~

El comando utiliza el Dockerfile del directorio actual y asigna a la imagen el nombre \`myapp\` con la etiqueta \`latest\`.

**¿Por qué Docker se ejecuta al final?**

Porque la imagen debe construirse después de que Maven haya compilado la aplicación y comprobado que las pruebas pasan. Si Maven falla, GitHub Actions no continúa con el paso de Docker.

En la ejecución #4 se puede observar que Docker leyó el Dockerfile, copió el JAR generado por Maven y terminó asignando a la imagen el nombre \`myapp:latest\`.

[**Ver el registro de construcción Docker**](https://github.com/Juliomm8/CI-Taller/actions/runs/48495302453)

> Para esta actividad no es necesario publicar la imagen en Docker Hub. La rúbrica solicita un Dockerfile propio y que el comando de construcción genere correctamente la imagen con la etiqueta indicada. Eso es lo que realiza el pipeline.

## 7. Prueba de error y corrección

Además de comprobar que el proceso funciona cuando todo está correcto, se realizó una prueba controlada para demostrar qué ocurre cuando una validación falla.

### Primera ejecución: provocar un error

Se modificó intencionalmente el resultado esperado de una prueba unitaria para que no coincidiera con la respuesta real del servicio.

Cuando GitHub Actions ejecutó el pipeline, Maven detectó que la prueba no se cumplía. La ejecución terminó con el estado \`failure\` y el paso de Docker quedó omitido.

Esto demuestra que el pipeline no continúa construyendo una imagen cuando la validación del código falla.

[**Ver ejecución fallida #2**](https://github.com/Juliomm8/CI-Taller/actions/runs/48486096740)

### Segunda ejecución: corregir el problema

Después de comprobar el error, se restauró el resultado esperado de la prueba. Se publicó la corrección y se volvió a ejecutar el workflow.

En esta ocasión, las pruebas unitarias y la prueba de integración finalizaron correctamente. Maven reportó \`BUILD SUCCESS\` y Docker pudo construir la imagen.

[**Ver ejecución corregida #3**](https://github.com/Juliomm8/CI-Taller/actions/runs/48487338177)

### Comprobación posterior

También se ejecutó nuevamente el pipeline al publicar la documentación del proyecto. Esa ejecución corresponde al run #4 y volvió a finalizar correctamente, incluyendo la construcción de Docker.

[**Ver última ejecución exitosa #4**](https://github.com/Juliomm8/CI-Taller/actions/runs/48495302453)

Con esta prueba se comprueba el comportamiento esperado del flujo: cuando una validación falla, el proceso se detiene; cuando se corrige, el pipeline puede completar todas sus etapas.

## 8. Evidencias del trabajo

La carpeta [\`evidencias/\`](evidencias/) contiene las capturas que documentan la configuración y las pruebas realizadas.

| Archivo | Qué permite comprobar |
|---|---|
| [01-repositorio.png](evidencias/01-repositorio.png) | Vista del repositorio en GitHub. |
| [02-workflow-yaml.png](evidencias/02-workflow-yaml.png) | Configuración del workflow \`ci.yml\`. |
| [03-ci-fallido.png](evidencias/03-ci-fallido.png) | Resultado de la ejecución fallida. |
| [04-detalle-error-maven.png](evidencias/04-detalle-error-maven.png) | Detalle del error detectado por Maven. |
| [05-pruebas-maven-correctas.png](evidencias/05-pruebas-maven-correctas.png) | Resultado de las pruebas ejecutadas correctamente. |
| [06-docker-correcto.png](evidencias/06-docker-correcto.png) | Construcción de la imagen Docker. |
| [07-ci-exitoso.png](evidencias/07-ci-exitoso.png) | Resultado de una ejecución exitosa del pipeline. |
| [08-historial-commits.png](evidencias/08-historial-commits.png) | Historial de cambios del proyecto. |

### Galería de capturas

<table>
  <tr>
    <td align="center" width="50%">
      <a href="evidencias/01-repositorio.png"><img src="evidencias/01-repositorio.png" alt="Repositorio en GitHub" width="420"></a><br>
      <strong>01. Repositorio</strong>
    </td>
    <td align="center" width="50%">
      <a href="evidencias/02-workflow-yaml.png"><img src="evidencias/02-workflow-yaml.png" alt="Configuración del workflow" width="420"></a><br>
      <strong>02. Workflow YAML</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="evidencias/03-ci-fallido.png"><img src="evidencias/03-ci-fallido.png" alt="Ejecución fallida de CI" width="420"></a><br>
      <strong>03. CI fallido</strong>
    </td>
    <td align="center" width="50%">
      <a href="evidencias/04-detalle-error-maven.png"><img src="evidencias/04-detalle-error-maven.png" alt="Detalle del error de Maven" width="420"></a><br>
      <strong>04. Detalle del error</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="evidencias/05-pruebas-maven-correctas.png"><img src="evidencias/05-pruebas-maven-correctas.png" alt="Pruebas Maven correctas" width="420"></a><br>
      <strong>05. Pruebas aprobadas</strong>
    </td>
    <td align="center" width="50%">
      <a href="evidencias/06-docker-correcto.png"><img src="evidencias/06-docker-correcto.png" alt="Construcción de Docker" width="420"></a><br>
      <strong>06. Imagen Docker</strong>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="evidencias/07-ci-exitoso.png"><img src="evidencias/07-ci-exitoso.png" alt="Ejecución exitosa de CI" width="420"></a><br>
      <strong>07. CI exitoso</strong>
    </td>
    <td align="center" width="50%">
      <a href="evidencias/08-historial-commits.png"><img src="evidencias/08-historial-commits.png" alt="Historial de commits" width="420"></a><br>
      <strong>08. Historial de commits</strong>
    </td>
  </tr>
</table>

## 9. Cómo ejecutar el proyecto

Si se desea probar el proyecto en otro computador, se necesita tener instalados Java 17, Maven y Docker.

### 1. Descargar el repositorio

~~~bash
git clone https://github.com/Juliomm8/CI-Taller.git
cd CI-Taller
~~~

### 2. Compilar y ejecutar las pruebas

~~~bash
mvn clean verify
~~~

Este comando debe finalizar con \`BUILD SUCCESS\`. También debe mostrar las dos pruebas unitarias y la prueba de integración sin fallos.

### 3. Construir la imagen Docker

~~~bash
docker build -t myapp:latest .
~~~

### 4. Iniciar un contenedor

~~~bash
docker run --rm -p 8080:8080 myapp:latest
~~~

### 5. Probar la aplicación

Con el contenedor en ejecución, se puede abrir esta dirección en el navegador:

[http://localhost:8080/api/saludo?nombre=Ana](http://localhost:8080/api/saludo?nombre=Ana)

La respuesta esperada es:

~~~text
Hola, Ana
~~~

## 10. Uso de herramientas de Inteligencia Artificial

Durante la elaboración de esta actividad se utilizó **ChatGPT como herramienta de apoyo** para comprender algunos conceptos y organizar el trabajo.

Su uso estuvo enfocado en:

- **Comprender la Integración Continua:** aclarar cómo funciona un pipeline, qué representa cada etapa y por qué es importante ejecutar las pruebas antes de construir la imagen.
- **Resolver dudas técnicas:** consultar el funcionamiento de Maven, las pruebas unitarias y de integración, GitHub Actions y Docker.
- **Revisar la configuración:** recibir orientación para interpretar el archivo YAML, el Dockerfile y los resultados que aparecen en las ejecuciones.
- **Organizar la documentación:** mejorar la estructura del README y explicar de forma más clara las decisiones y los resultados del proyecto.

Las respuestas y sugerencias de la herramienta se utilizaron como orientación y fueron contrastadas con los archivos del repositorio, la configuración del workflow, la rúbrica y los registros reales de GitHub Actions.

La herramienta de IA no sustituye la revisión ni la validación del trabajo. La configuración final, la ejecución de las pruebas, la comprobación de los resultados y la selección de las evidencias deben ser revisadas y comprendidas por el estudiante, quien debe poder explicar el funcionamiento del proceso.

## 11. Relación con los criterios de la actividad

La siguiente tabla resume dónde se puede comprobar cada uno de los aspectos solicitados en la rúbrica.

| Criterio | Cómo se cumple | Dónde comprobarlo |
|---|---|---|
| **Disparador y estructura del workflow** | YAML ubicado en la carpeta correcta, nombre con apellido y ejecución únicamente con \`push\` a \`main\`. | [ci.yml](.github/workflows/ci.yml) |
| **Compilación y pruebas con Maven** | Checkout, Java 17 y \`mvn clean verify\`; se ejecutan pruebas unitarias y de integración. | [Run exitoso #4](https://github.com/Juliomm8/CI-Taller/actions/runs/48495302453) |
| **Imagen Docker** | Dockerfile propio y construcción con la etiqueta \`myapp:latest\` después de las pruebas. | [Dockerfile](Dockerfile) y [Run exitoso #4](https://github.com/Juliomm8/CI-Taller/actions/runs/48495302453) |
| **Evidencia y explicación** | README con explicación de los pasos, capturas y enlaces a las ejecuciones verde y roja corregida. | [Run rojo #2](https://github.com/Juliomm8/CI-Taller/actions/runs/48486096740) · [Run verde #3](https://github.com/Juliomm8/CI-Taller/actions/runs/48487338177) |

## Conclusión

Con este taller se implementó un proceso de Integración Continua que permite comprobar automáticamente el estado de una aplicación Spring Boot cada vez que se publica un cambio en la rama principal.

La prueba controlada fue importante porque permitió observar qué ocurre cuando una validación no se cumple: Maven informa el error y el pipeline no continúa con Docker. Después de corregir la prueba, el flujo volvió a ejecutarse correctamente.

Finalmente, se comprobó que las pruebas unitarias, la prueba de integración y la construcción de la imagen Docker se completan en el orden esperado. Así, el proyecto demuestra un flujo de CI funcional y deja registradas sus evidencias en GitHub Actions.

---

<div align="center">

**Repositorio:** [Juliomm8/CI-Taller](https://github.com/Juliomm8/CI-Taller)  
**Workflow:** [ci.yml](https://github.com/Juliomm8/CI-Taller/blob/main/.github/workflows/ci.yml)  
**Ejecución fallida:** [Run #2](https://github.com/Juliomm8/CI-Taller/actions/runs/48486096740)  
**Ejecución corregida:** [Run #3](https://github.com/Juliomm8/CI-Taller/actions/runs/48487338177)  
**Última ejecución exitosa:** [Run #4](https://github.com/Juliomm8/CI-Taller/actions/runs/48495302453)

</div>
