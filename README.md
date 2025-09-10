---
attachments: [Clipboard_2025-09-10-13-25-31.png, Clipboard_2025-09-10-13-26-40.png, Clipboard_2025-09-10-13-30-06.png, Clipboard_2025-09-10-13-35-13.png, Clipboard_2025-09-10-13-37-29.png, Clipboard_2025-09-10-13-42-28.png, Clipboard_2025-09-10-13-43-20.png]
title: "\U0001F4D8 Manual de Instalación de Hadoop y Spark"
created: '2025-09-10T18:16:57.889Z'
modified: '2025-09-10T19:07:51.573Z'
---

# 📘 Manual de Instalación de Hadoop y Spark

Este manual explica cómo instalar y configurar **Hadoop** y **Spark** en
Windows de manera sencilla y rápida.\
El repositorio incluye todo lo necesario para no tener que descargar
manualmente dependencias externas.

------------------------------------------------------------------------

## 📂 Contenido del repositorio

Al clonar el repositorio encontrarás:

-   **Hadoop con `winutils` configurado** → Necesario para ejecutar
    Hadoop en Windows.\
-   **Spark configurado** → Incluye la versión compatible con Hadoop.\
-   **Instalador de Java (JDK 11)** → Versión requerida para que Hadoop
    y Spark funcionen.\
-   **Miniconda** → Para gestionar entornos de Python de forma ligera.\
-   **MongoDB** → Base de datos NoSQL para integraciones con Big Data.

Repositorio:

``` bash
https://github.com/DARCKBLACK06/sparkhadoop-docs.git
```

------------------------------------------------------------------------

## ⚙️ Instalación paso a paso

### 🔹 Paso 1. Clonar el repositorio

Clona el repositorio y copia la carpeta en el disco local `C:`.\
Esto asegurará que todas las rutas funcionen sin problemas.

------------------------------------------------------------------------

### 🔹 Paso 2. Configurar variables de entorno

Debemos registrar las rutas en las **Variables de entorno** de Windows
para que Hadoop, Spark y Java funcionen desde cualquier terminal.

1.  Abre el menú de inicio y escribe **Variables de entorno del
    sistema**.\
2.  Haz clic en **Nuevo** para agregar cada variable.

#### Variables necesarias:

-   `HADOOP_HOME`

        C:\BigData\hadoop-3.2.2

-   `SPARK_HOME`

        C:\BigData\spark-3.1.2-bin-hadoop3.2

-   `JAVA_HOME`

        C:\Program Files\Java\jdk-11.0.13

Estas variables indican la **ubicación principal de cada software** para
que Windows pueda reconocerlos.

------------------------------------------------------------------------

### 🔹 Paso 3. Configurar la variable PATH

Ahora editamos la variable **Path** para que Windows pueda ejecutar los
binarios directamente.

Agrega estas rutas:

    C:\BigData\hadoop-3.2.2\bin
    C:\BigData\hadoop-3.2.2\sbin
    C:\BigData\spark-3.1.2-bin-hadoop3.2\bin
    C:\BigData\spark-3.1.2-bin-hadoop3.2\sbin
    C:\Program Files\Java\jdk-11.0.13\bin

👉 Esto permite que al escribir comandos como `hadoop`, `spark-shell` o
`java` se ejecuten sin tener que escribir la ruta completa.

------------------------------------------------------------------------

### 🔹 Paso 4. Configuración de archivos de Hadoop

Dirígete a la carpeta de configuración de Hadoop:

    C:\BigData\hadoop-3.2.2\etc\hadoop

#### Archivos a editar:

-   **`core-site.xml`**\
    Aquí se define el directorio temporal del sistema de archivos
    distribuidos.\
    Ejemplo:

    ``` xml
    <property>
      <name>hadoop.tmp.dir</name>
      <value>/C:/BigData/hadoop-3.2.2/dfs/tempdir</value>
    </property>
    ```

    ⚠️ Si instalaste en otra unidad (por ejemplo `D:`), cambia la ruta
    en consecuencia.

-   **`hdfs-site.xml`**\
    Configura dónde se almacenan los datos del HDFS.\
    Si la ruta no es correcta, edítala de forma similar a
    `core-site.xml`.

------------------------------------------------------------------------



