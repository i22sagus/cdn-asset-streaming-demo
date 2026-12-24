# trabajoGSASD — Caso práctico: GitHub + jsDelivr

Repositorio del caso práctico de la asignatura **Gestión de Sistemas de Archivos y Servicios Distribuidos (GSASD)**, correspondiente al trabajo *"Streaming de activos digitales en aplicaciones distribuidas y su dependencia de almacenamiento de objetos + caching distribuido"*.

---

## ¿Cuál es su función?

La función de este repositorio es demostrar de forma práctica cómo **almacenar y servir distintos tipos de activos digitales** (imágenes, vídeo y modelos 3D) mediante la combinación de un repositorio de **GitHub** y la CDN (*Content Delivery Network*) gratuita y de código abierto **jsDelivr**.

Dentro del flujo de streaming de activos digitales y caching distribuido descrito en la documentación del trabajo:

- **GitHub** actúa como el **almacén de activos / origen (*Origin*)**, donde se guardan las versiones originales de los archivos.
- **jsDelivr** actúa como la capa de **CDN y caché distribuido (*Edge Cache*)**, replicando temporalmente los recursos en servidores repartidos geográficamente para acercarlos al usuario final, reducir la latencia y evitar saturar el servidor de origen.

```mermaid
flowchart LR
    A["Almacén de activos / Origin (GitHub: i22sagus/trabajoGSASD)"] --> B["CDN / Caché distribuido (jsDelivr)"]
    B --> C["Usuario final (Navegador o aplicación)"]
```

> **Limitación técnica:** jsDelivr permite servir archivos desde repositorios públicos de GitHub de forma gratuita siempre que **ningún activo supere los 20 MB** de tamaño.

---

## ¿Cómo se ha hecho?

Siguiendo paso a paso la **Sección 5 (*Caso práctico: GitHub + jsDelivr*)** de la documentación, el repositorio se ha construido de la siguiente manera:

1. **Creación de un repositorio público en GitHub**
   - Se creó el repositorio `trabajoGSASD` bajo la cuenta `i22sagus` con visibilidad **pública** (`Public`), requisito necesario para que jsDelivr pueda acceder a sus archivos.
   - Se estableció como descripción: *"Este repositorio será utilizado para servir diferentes activos mediante jsDelivr."*

2. **Subida de los activos digitales al repositorio**
   - En la rama `main` se subieron varios activos de distintos tipos, comprobando que todos respetasen el límite de **20 MB** impuesto por jsDelivr:

   | Archivo | Tipo de activo | Detalles | Tamaño aprox. |
   | --- | --- | --- | --- |
   | [`Paisaje1.jpg`](./Paisaje1.jpg) | Imagen | JPEG (6000 × 4000 px) | ~3,12 MB |
   | [`Paisaje2.jpg`](./Paisaje2.jpg) | Imagen | JPEG (1920 × 1080 px) | ~358 KB |
   | [`Paisaje3.jpg`](./Paisaje3.jpg) | Imagen | JPEG (3840 × 2160 px) | ~4,82 MB |
   | [`low-poly_truck_car_drifter.glb`](./low-poly_truck_car_drifter.glb) | Modelo 3D | glTF binario v2 (`.glb`) | ~1,35 MB |
   | [`Parkour.mp4`](./Parkour.mp4) | Vídeo | MP4 | ~9,57 MB |

3. **Distribución mediante la CDN jsDelivr**
   - Al alojar los recursos en un repositorio público de GitHub, no es necesario configurar ningún servidor adicional: jsDelivr expone automáticamente cada archivo a través de su red global de distribución y caché utilizando su formato estándar de URL para GitHub.

---

## ¿Cómo utilizarlo?

### 1. Formato general de la URL CDN

Para solicitar cualquiera de los archivos almacenados en el repositorio a través de jsDelivr, se toma su ruta dentro del repositorio y se transforma en una URL CDN con el siguiente formato:

```text
https://cdn.jsdelivr.net/gh/USUARIO/REPOSITORIO@RAMA/RUTA_DEL_ARCHIVO
```

Aplicado a este repositorio (`i22sagus/trabajoGSASD`, rama `main`):

```text
https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/RUTA_DEL_ARCHIVO
```

### 2. Ejemplos de uso paso a paso

A continuación se muestran las pruebas descritas en el caso práctico con cada tipo de activo disponible en el repositorio:

#### Imágenes (`Paisaje2.jpg`, `Paisaje1.jpg` y `Paisaje3.jpg`)

- **Ejemplo principal del caso práctico (`Paisaje2.jpg`):**
  ```text
  https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Paisaje2.jpg
  ```
- **Resultado:** al abrir el enlace en el navegador, jsDelivr entrega y muestra directamente la imagen solicitada.
- **Otras imágenes disponibles:**
  - `Paisaje1.jpg`: `https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Paisaje1.jpg`
  - `Paisaje3.jpg`: `https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Paisaje3.jpg`

#### Modelo 3D (`low-poly_truck_car_drifter.glb`)

- **URL CDN:**
  ```text
  https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/low-poly_truck_car_drifter.glb
  ```
- **Resultado:** dado que el navegador y la CDN no renderizan directamente este formato en pantalla, al entrar en el enlace el archivo `.glb` se **descarga automáticamente**. Una vez descargado, puede abrirse y visualizarse con cualquier aplicación compatible con modelos 3D en formato glTF/GLB (por ejemplo, **Blender**, utilizado en la demostración del documento).

#### Vídeo (`Parkour.mp4`)

- **URL CDN:**
  ```text
  https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Parkour.mp4
  ```
- **Resultado:** al acceder al enlace desde el navegador, el vídeo se **reproduce y visualiza directamente** desde la propia URL servida por la CDN.

### 3. Resumen rápido de enlaces CDN

| Activo | URL en jsDelivr | Comportamiento en navegador |
| --- | --- | --- |
| `Paisaje1.jpg` | https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Paisaje1.jpg | Visualización directa de la imagen |
| `Paisaje2.jpg` | https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Paisaje2.jpg | Visualización directa de la imagen |
| `Paisaje3.jpg` | https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Paisaje3.jpg | Visualización directa de la imagen |
| `low-poly_truck_car_drifter.glb` | https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/low-poly_truck_car_drifter.glb | Descarga automática (abrir en Blender u otro visor 3D) |
| `Parkour.mp4` | https://cdn.jsdelivr.net/gh/i22sagus/trabajoGSASD@main/Parkour.mp4 | Reproducción directa del vídeo |

### 4. Requisitos y recomendaciones de uso

- **Visibilidad del repositorio:** el repositorio debe estar configurado como **público** (`Public`) en GitHub para que las URLs de jsDelivr puedan servir los activos.
- **Tamaño máximo:** cada archivo servido mediante jsDelivr desde GitHub debe pesar **como máximo 20 MB**.
- **Versionado en caché (opcional):** si se utilizan estos enlaces dentro de una aplicación web, se puede sustituir `@main` por una etiqueta (*tag*) o un *commit* concreto para fijar la versión servida por la caché distribuida.

---

## Información del proyecto

- **Asignatura:** Gestión de Sistemas de Archivos y Servicios Distribuidos (GSASD) — Escuela Politécnica Superior de Córdoba (EPSC, Universidad de Córdoba)
- **Trabajo:** *Streaming de activos digitales en aplicaciones distribuidas y su dependencia de almacenamiento de objetos + caching distribuido* (Sección 5: *Caso práctico: GitHub + jsDelivr*)
- **Autor:** Sergio Sampedro Guerrero (`i22sagus@uco.es`)
