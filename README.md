
# Administración de Facturas No Cedidas (FNC)

## Proyecto Final – Taller de Integración Profesional

### 1. Identificación del proyecto

| Antecedente | Descripción |
|---|---|
| Proyecto | Reestructuración del módulo Administración de Facturas No Cedidas (FNC) |
| Estudiante | Noemi Rudy Mamani Ayala |
| Carrera | Ingeniería Informática |
| Institución | Instituto Profesional San Sebastián (IPSS) |
| Asignatura | Taller de Integración Profesional |
| Código | TIP-INF-401 |
| Docente | Juan Manuel Martínez Morales |
| Organización | BICE Factoring |
| Modalidad | Proyecto individual |
| Año | 2026 |

---

## 2. Descripción del proyecto

El proyecto consiste en la reestructuración del módulo Administración de Facturas No Cedidas (FNC), desarrollado en un contexto empresarial real dentro del sector financiero.

La solución aborda la modernización de un sistema heredado desarrollado originalmente en Visual Basic 6, mediante la implementación de una aplicación web basada en ASP.NET Core 8 MVC, incorporando nuevas funcionalidades, validaciones de negocio, servicios de integración y mecanismos de persistencia de datos.

El módulo permite administrar los fondos asociados a Facturas No Cedidas, gestionar giros a diferentes destinatarios y realizar traspasos hacia Administración de Cuentas por Pagar (CxP), preservando la integridad y trazabilidad de las operaciones financieras.

## 3. Problemática identificada

La modernización del sistema heredado requiere mantener la continuidad operativa, preservar las reglas de negocio existentes e incorporar nuevas funcionalidades que permitan gestionar adecuadamente los fondos asociados a Facturas No Cedidas.

Los principales desafíos abordados corresponden a:

- Modernización de la plataforma tecnológica.
- Validación de documentos, montos y saldos disponibles.
- Control de operaciones individuales y múltiples.
- Validación de destinatarios y antecedentes bancarios.
- Integración con Administración de Cuentas por Pagar.
- Integridad transaccional de las operaciones.
- Trazabilidad de los movimientos financieros.
- Mantenibilidad y organización del código fuente.

## 4. Objetivo del proyecto

Reestructurar el módulo Administración de Facturas No Cedidas mediante la modernización de sus componentes tecnológicos, la implementación de funcionalidades y validaciones de negocio, y su integración con Administración de Cuentas por Pagar, preservando la integridad y trazabilidad de las operaciones financieras.

## 5. Alcance funcional

La solución contempla las siguientes funcionalidades:

### 5.1. Administración de Facturas No Cedidas

- Consulta de documentos mediante filtros de búsqueda.
- Visualización de antecedentes del Cliente y Deudor.
- Selección individual y múltiple de documentos.
- Edición de los montos que serán utilizados.
- Validación de saldos disponibles.
- Validación de compatibilidad entre documentos.
- Control de precisión de montos según moneda.
- Prevención de documentos duplicados.
- Selección de destinatarios.
- Validación de antecedentes bancarios.
- Procesamiento de giros.
- Traspaso de fondos hacia Administración de CxP.
- Generación de comprobantes de operación.

### 5.2. Administración de Cuentas por Pagar

- Consulta de fondos provenientes de Administración de FNC.
- Consulta de documentos y cuentas por cobrar del Cliente.
- Aplicación total de fondos a deuda.
- Aplicación parcial de fondos a deuda.
- Aplicación parcial combinada con giro del remanente.
- Giro total al Cliente sin aplicación a deuda.
- Validación de montos y saldos disponibles.
- Generación de comprobantes.
- Trazabilidad entre los módulos involucrados.

## 6. Flujo de negocio

El sistema contempla dos flujos principales:

### Flujo 1: Giro directo desde Administración de FNC

Los destinatarios disponibles son:

- Deudor.
- Empresa Relacionada.
- Otro Factoring.

El usuario consulta los documentos, selecciona los montos, identifica al destinatario, completa los antecedentes bancarios y confirma la operación.

### Flujo 2: Traspaso de fondos al Cliente

Cuando el destinatario corresponde al Cliente, los fondos son transferidos hacia Administración de Cuentas por Pagar.

Desde este módulo se dispone de tres alternativas:

1. Aplicación total de los fondos a deuda.
2. Aplicación parcial a deuda y giro del remanente.
3. Giro total al Cliente sin aplicación a deuda.

La aplicación a deuda es opcional y depende de las necesidades de la operación.

![Flujo devoución de FNC](imagenes/flujo.jpg)

```mermaid
flowchart TD
    A[Administración de FNC] --> B[Consulta de documentos]
    B --> C[Selección y validación de montos]
    C --> D{Destinatario}

    D -->|Deudor| E[Giro directo]
    D -->|Empresa Relacionada| E
    D -->|Otro Factoring| E
    D -->|Cliente| F[Traspaso a CxP]

    E --> G[Validación bancaria]
    G --> H[Procesamiento del giro]

    F --> I[Administración de CxP]
    I --> J[Aplicación total a deuda]
    I --> K[Aplicación parcial y giro]
    I --> L[Giro total al Cliente]

    H --> M[Comprobante]
    J --> M
    K --> M
    L --> M
```

## 7. Stack tecnológico

| Componente | Tecnología |
|---|---|
| Plataforma de desarrollo | .NET 8 |
| Patrón arquitectónico | MVC |
| Lenguaje Back-End | C# |
| Motor de vistas | Razor |
| Front-End | HTML, CSS y JavaScript |
| Librería JavaScript | jQuery |
| Framework visual | Bootstrap |
| Comunicación asíncrona | AJAX |
| Servicios de integración | REST API |
| Acceso a datos | Entity Framework |
| Motor de base de datos | Microsoft SQL Server |
| Lenguaje de base de datos | Transact-SQL |
| Procesamiento de datos | Procedimientos almacenados y TVP |
| Gestión de servicios | IBM API Connect |
| Control de versiones | Git y GitLab |
| Integración y despliegue | Azure DevOps |
| Pruebas automatizadas | PowerShell y C# |
| Análisis de calidad y seguridad | Kiuwan |
| Modelamiento y diagramación | Draw.io |

## 8. Arquitectura de software

La solución utiliza una arquitectura basada en la separación de responsabilidades entre la presentación, los servicios de aplicación, la lógica de negocio y la persistencia de datos.

### 8.1. Capa de presentación

Implementada mediante ASP.NET Core MVC, Razor, JavaScript, jQuery, Bootstrap y AJAX.

Sus principales responsabilidades corresponden a:

- Presentación de información.
- Captura de datos ingresados por el usuario.
- Gestión de filtros y resultados.
- Selección de documentos.
- Validaciones de interfaz.
- Comunicación con los controladores.

### 8.2. Capa de servicios y lógica de negocio

Implementada mediante componentes desarrollados en C# y servicios REST.

Sus principales responsabilidades corresponden a:

- Procesamiento de solicitudes.
- Validación de reglas de negocio.
- Validación de documentos y montos.
- Gestión de destinatarios.
- Integración entre Administración de FNC y CxP.
- Comunicación con los componentes de persistencia.
- Gestión de respuestas y errores.

### 8.3. Capa de persistencia

Implementada mediante Microsoft SQL Server, Entity Framework y procedimientos almacenados.

Sus principales responsabilidades corresponden a:

- Consulta de información financiera.
- Persistencia de operaciones.
- Procesamiento de documentos seleccionados.
- Actualización de saldos.
- Control de transacciones.
- Integridad y trazabilidad de la información.

### 8.4. Diagramas de arquitectura definitiva

La arquitectura se encuentra documentada mediante el modelo C4, considerando los niveles de contexto y contenedores.

Documentación disponible:

- [Diagrama C4 - Nivel 1: Contexto](arquitectura/C4-Nivel1.png)
- [Diagrama C4 - Nivel 2: Contenedores](arquitectura/C4-Nivel2.png)
- [Diagrama de flujo FNC y CxP](arquitectura/Diagrama-Flujo-FNC-CXP.png)

## 9. Modelo de datos

La solución utiliza un modelo de datos relacional implementado en Microsoft SQL Server.

El diseño considera la identificación de entidades, atributos, claves primarias, relaciones y cardinalidades, junto con criterios de normalización hasta la tercera forma normal (3FN), según el análisis documentado del proyecto.

La integración entre Administración de FNC y Administración de Cuentas por Pagar considera el identificador CXP_ID_FNC como elemento de asociación funcional y trazabilidad de las operaciones.

Para el procesamiento de múltiples documentos se utilizan Table-Valued Parameters (TVP), permitiendo transferir conjuntos estructurados de registros hacia los procedimientos almacenados.

Asimismo, se utilizan mecanismos transaccionales para controlar la persistencia de las operaciones y evitar registros parciales ante errores de procesamiento.

Documentación disponible:

- [Modelo Entidad-Relación definitivo](base-de-datos/MER.png)
- [Esquema físico de base de datos](base-de-datos/Esquema-Fisico.pdf)

## 10. Documentación de API

La solución utiliza servicios REST para la comunicación entre los componentes de presentación, lógica de negocio y acceso a datos.

Las principales responsabilidades de los servicios corresponden a:

- Consulta de Facturas No Cedidas.
- Consulta de antecedentes de Clientes y Deudores.
- Consulta de destinatarios.
- Consulta de bancos y cuentas bancarias.
- Procesamiento de solicitudes de giro.
- Procesamiento de traspasos hacia CxP.
- Consulta de documentos y cuentas por cobrar.
- Aplicación de fondos a deuda.
- Procesamiento de giros al Cliente.

La documentación de servicios considera, según corresponda:

- Identificación del servicio.
- Descripción de la funcionalidad.
- Método HTTP.
- Parámetros de entrada.
- Estructura de la solicitud.
- Estructura de la respuesta.
- Validaciones de negocio.
- Gestión de errores.
- Requisitos de autenticación y autorización.

Por motivos de confidencialidad, no se publican direcciones internas, credenciales, claves de acceso ni configuraciones sensibles de los servicios corporativos.

Documentación disponible:

- [Documentación técnica de API](documentacion/Documentacion-API.pdf)

## 11. Requisitos de instalación

### 11.1. Requisitos de software

Para ejecutar el producto original se requiere:

- Sistema operativo compatible con .NET 8.
- SDK de .NET 8.
- Visual Studio 2022 compatible con .NET 8 o entorno equivalente.
- Microsoft SQL Server.
- SQL Server Management Studio.
- Git.
- Navegador web compatible.
- Dependencias NuGet utilizadas por la solución.
- Acceso autorizado a los servicios corporativos.
- Acceso autorizado a la infraestructura de datos.

### 11.2. Requisitos de acceso

Debido a que el producto forma parte de una solución empresarial, su ejecución requiere:

- Acceso autorizado al repositorio corporativo GitLab.
- Permisos sobre el ambiente de desarrollo o pruebas.
- Acceso a las bases de datos correspondientes.
- Configuración de los servicios REST.
- Configuración de los mecanismos de autenticación.
- Disponibilidad de las dependencias corporativas.

## 12. Instrucciones de instalación y ejecución

Las siguientes instrucciones describen el procedimiento general de preparación y ejecución del producto en un ambiente corporativo autorizado.

### Paso 1. Obtener el código fuente

Obtener una copia autorizada del repositorio corporativo mediante Git.

```bash
git clone <URL_REPOSITORIO_CORPORATIVO_AUTORIZADO>
```

La dirección del repositorio original no se publica por restricciones de confidencialidad.

### Paso 2. Verificar la instalación de .NET

Abrir una terminal y ejecutar:

```bash
dotnet --version
```

Para verificar los SDK disponibles:

```bash
dotnet --list-sdks
```

Se debe disponer de una versión compatible del SDK de .NET 8.

### Paso 3. Abrir la solución

Abrir Visual Studio y seleccionar el archivo de solución correspondiente (.sln).

También es posible utilizar una terminal desde el directorio de la solución.

### Paso 4. Restaurar las dependencias

Ejecutar:

```bash
dotnet restore
```

Este comando permite restaurar las dependencias NuGet requeridas por los proyectos.

Cuando existan dependencias corporativas privadas, será necesario disponer de los permisos y configuraciones correspondientes.

### Paso 5. Configurar el ambiente

Configurar los parámetros correspondientes al ambiente autorizado:

- Conexiones a bases de datos.
- Direcciones de servicios REST.
- Configuraciones de autenticación.
- Parámetros de integración.
- Variables de entorno.
- Dependencias corporativas.
- Perfiles de ejecución.

Las configuraciones sensibles deben obtenerse mediante los mecanismos autorizados por la organización.

No se incluyen credenciales ni cadenas de conexión reales en este repositorio académico.

### Paso 6. Preparar la base de datos

Verificar la disponibilidad de los objetos de base de datos requeridos por la aplicación:

- Tablas.
- Relaciones.
- Tipos de datos definidos por el usuario.
- Table-Valued Parameters.
- Procedimientos almacenados.
- Permisos de ejecución.
- Datos de prueba autorizados.

La preparación y actualización de estos objetos debe realizarse exclusivamente mediante los procedimientos establecidos por la organización.

### Paso 7. Compilar la solución

Ejecutar:

```bash
dotnet build
```

También es posible realizar la compilación mediante la opción Build Solution de Visual Studio.

Antes de continuar, se debe verificar que los proyectos requeridos se encuentren compilados correctamente.

### Paso 8. Ejecutar los servicios Back-End

Seleccionar los proyectos correspondientes a los servicios requeridos por la aplicación.

Como referencia general:

```bash
dotnet run --project <RUTA_PROYECTO_BACKEND>
```

Verificar que los servicios se encuentren disponibles y que puedan establecer comunicación con las dependencias correspondientes.

### Paso 9. Ejecutar la aplicación Front-End

Seleccionar el proyecto ASP.NET Core MVC correspondiente.

Como referencia general:

```bash
dotnet run --project <RUTA_PROYECTO_FRONTEND>
```

Alternativamente, ejecutar la aplicación mediante Visual Studio utilizando el perfil de inicio autorizado.

### Paso 10. Acceder al sistema

Abrir la dirección indicada por el perfil de ejecución de la aplicación.

Ingresar mediante los mecanismos de autenticación correspondientes y verificar que el usuario dispone de permisos para acceder a:

- Administración de Facturas No Cedidas.
- Administración de Cuentas por Pagar.

### Paso 11. Verificar el funcionamiento

Realizar una validación inicial mediante los siguientes escenarios:

1. Acceder al módulo Administración de FNC.
2. Realizar una consulta mediante filtros.
3. Seleccionar documentos disponibles.
4. Validar los montos de la operación.
5. Seleccionar un destinatario.
6. Procesar un giro o traspaso autorizado.
7. Verificar el comprobante generado.
8. Validar la integración con Administración de CxP.
9. Verificar la consistencia de la información.

### Consideración sobre la ejecución

Los comandos anteriores son referenciales y deben ajustarse a los nombres reales de los proyectos, perfiles de ejecución y configuraciones del ambiente corporativo.

Este repositorio académico no contiene el código fuente propietario ni las dependencias privadas necesarias para ejecutar el producto de manera independiente.

La demostración audiovisual permite acreditar el funcionamiento del producto implementado en su ambiente autorizado.

## 13. Pruebas y validación

Durante el desarrollo se ejecutaron pruebas funcionales, comprobaciones automatizadas y verificaciones de integración y persistencia.

### 13.1. Resultados consolidados

| Indicador | Resultado |
|---|---|
| Requerimientos funcionales implementados | 13 de 13 |
| Pruebas funcionales aprobadas | 27 de 27 |
| Comprobaciones automatizadas ejecutadas | 31 |
| Comprobaciones automatizadas exitosas | 31 |
| Comprobaciones automatizadas fallidas | 0 |
| Observaciones de EA2 resueltas | 3 de 3 |
| Verificación de persistencia | Realizada |
| Verificación de ROLLBACK | Realizada |

### 13.2. Pruebas funcionales

Las pruebas funcionales consideran los principales escenarios de Administración de FNC y Administración de Cuentas por Pagar.

Durante EA2 se ejecutaron 20 pruebas funcionales, obteniendo 17 aprobadas sin observaciones y 3 aprobadas con observaciones.

Durante EA3 se resolvieron las observaciones y se incorporaron escenarios adicionales, alcanzando un resultado final de 27 pruebas funcionales aprobadas.

### 13.3. Comprobaciones automatizadas

Se implementó un mecanismo de comprobaciones automatizadas mediante PowerShell y C#, orientado a verificar reglas de negocio, validaciones y estructuras de procesamiento.

El resultado final corresponde a 31 comprobaciones exitosas y ningún fallo.

Este resultado no constituye una medición formal del porcentaje de cobertura de código.

### 13.4. Integridad transaccional

Se realizaron verificaciones de persistencia mediante SQL Server y una prueba de error controlado para comprobar el comportamiento del mecanismo de ROLLBACK.

La prueba permitió verificar que, ante un error durante el procesamiento, no se mantuvieran registros parciales correspondientes a la operación fallida.

### 13.5. Evidencias

- [Matriz de pruebas funcionales](pruebas/Matriz-Pruebas-Funcionales.pdf)
- [Resultados de comprobaciones automatizadas](pruebas/Pruebas-Automatizadas.pdf)
- [Evidencia de integridad transaccional](pruebas/Evidencia-Rollback.pdf)

La medición formal de cobertura de código, las mediciones complementarias de rendimiento y la certificación independiente de QA permanecen como actividades pendientes del aseguramiento de calidad.

## 14. Calidad y seguridad del software

Durante el desarrollo se aplicaron prácticas orientadas a la mantenibilidad, modularidad, separación de responsabilidades y control de versiones.

Se consideraron los siguientes mecanismos:

- Patrón arquitectónico MVC.
- Separación de responsabilidades.
- Organización modular del código.
- Validaciones en Front-End y Back-End.
- Gestión de errores.
- Control de transacciones.
- Prevención de operaciones inconsistentes.
- Control de versiones mediante GitLab.
- Análisis estático de código mediante Kiuwan (SAST).
- Análisis de componentes mediante Kiuwan (SCA).

Los resultados de Kiuwan corresponden al alcance de la aplicación corporativa analizada y no exclusivamente al módulo Administración de FNC.

Documentación disponible:

- [Resultados de calidad y seguridad](pruebas/Resultados-Kiuwan.pdf)

## 15. Gestión del proyecto y control de versiones

El proyecto se organizó mediante una planificación basada en Scrum, considerando un período de diez semanas de trabajo.

La planificación contempló:

- Levantamiento de requerimientos.
- Product Backlog priorizado.
- Sprint Planning.
- Diseño de arquitectura.
- Desarrollo incremental.
- Integración de componentes.
- Ejecución de pruebas.
- Corrección de observaciones.
- Documentación técnica.
- Preparación de entregables finales.

El control de versiones original se mantiene en el repositorio corporativo GitLab.

La gestión del repositorio permitió registrar las modificaciones realizadas durante el desarrollo, manteniendo la trazabilidad de las implementaciones, integraciones y correcciones.

El historial de commits del presente repositorio GitHub corresponde a la preparación y actualización de la documentación académica, y no sustituye el historial original de desarrollo.

Documentación disponible:

- [Product Backlog](gestion/Product-Backlog.pdf)
- [Sprint Planning](gestion/Sprint-Planning.pdf)
- [Evidencias de control de versiones](gestion/Evidencia-Commits-GitLab.pdf)

## 16. Estructura del repositorio académico

```text
taller-integracion-fnc/
|
|-- README.md
|
|-- codigo-fuente/
|   |-- README.md
|
|-- arquitectura/
|   |-- C4-Nivel1.png
|   |-- C4-Nivel2.png
|   |-- Diagrama-Flujo-FNC-CXP.png
|
|-- base-de-datos/
|   |-- MER.png
|   |-- Esquema-Fisico.pdf
|
|-- documentacion/
|   |-- Documentacion-API.pdf
|   |-- Manual-Usuario.pdf
|   |-- Informe-Ejecutivo.pdf
|
|-- pruebas/
|   |-- Matriz-Pruebas-Funcionales.pdf
|   |-- Pruebas-Automatizadas.pdf
|   |-- Evidencia-Rollback.pdf
|   |-- Resultados-Kiuwan.pdf
|
|-- gestion/
|   |-- Product-Backlog.pdf
|   |-- Sprint-Planning.pdf
|   |-- Evidencia-Commits-GitLab.pdf
|
|-- video/
|   |-- README.md
```

## 17. Documentación y entregables

### 17.1. Manual de usuario

Documento orientado a los usuarios operativos del sistema, que describe las funcionalidades principales y los procedimientos necesarios para gestionar los fondos asociados a Facturas No Cedidas.

- [Manual de usuario](documentacion/Manual-Usuario.pdf)

### 17.2. Informe ejecutivo

Documento de dos páginas que presenta la problemática identificada, la solución desarrollada y los aportes del proyecto desde una perspectiva ejecutiva y organizacional.

- [Informe ejecutivo](documentacion/Informe-Ejecutivo.pdf)

### 17.3. Demostración audiovisual

La demostración audiovisual presenta el funcionamiento del producto, considerando los requerimientos prioritarios, las validaciones de negocio y los principales flujos de Administración de FNC y Administración de Cuentas por Pagar.

- [Acceso al video demostrativo](video/README.md)

## 18. Código fuente y confidencialidad

El código fuente original del producto fue desarrollado en un contexto empresarial y se encuentra alojado en el repositorio corporativo GitLab.

Su distribución y divulgación se encuentran sujetas a las políticas de seguridad, confidencialidad y propiedad intelectual aplicables.

La restricción específica se fundamenta en:

- Documento contractual: [INDICAR DOCUMENTO].
- Número de cláusula: [INDICAR NÚMERO].
- Denominación: [INDICAR TÍTULO].
- Disposición aplicable: [INCORPORAR EXTRACTO AUTORIZADO].

En cumplimiento de las restricciones aplicables, el código fuente propietario no se incorpora al repositorio académico.

Como evidencia alternativa se proporciona documentación técnica autorizada, diagramas de arquitectura, modelo de datos, resultados de pruebas, evidencias de control de versiones y una demostración audiovisual del producto.

- [Detalle de las restricciones del código fuente](codigo-fuente/README.md)

El repositorio académico no constituye una distribución ejecutable independiente del producto corporativo.

## 19. Resultados y aportes del proyecto

La solución desarrollada permitió abordar la modernización tecnológica del módulo Administración de Facturas No Cedidas, incorporando funcionalidades y controles orientados a la gestión de operaciones financieras.

Los principales aportes corresponden a:

- Modernización de la plataforma tecnológica.
- Incorporación de nuevas funcionalidades.
- Fortalecimiento de las validaciones de negocio.
- Integración entre Administración de FNC y CxP.
- Flexibilidad en la distribución de fondos.
- Preservación de la integridad transaccional.
- Trazabilidad de las operaciones.
- Organización y mantenibilidad de los componentes.
- Documentación técnica y funcional del producto.

Los resultados obtenidos respaldan el cumplimiento del alcance funcional definido para el proyecto, considerando las actividades de aseguramiento de calidad que permanecen pendientes.

## 20. Autora

**Noemi Rudy Mamani Ayala**

Estudiante de Ingeniería Informática.

Instituto Profesional San Sebastián.

Taller de Integración Profesional – TIP-INF-401.

Proyecto Final EA3 – 2026.

---

Repositorio destinado exclusivamente a fines académicos.

La publicación de sus contenidos se encuentra limitada a información autorizada, sin incorporar código fuente propietario, credenciales, datos financieros reales ni configuraciones corporativas confidenciales.
