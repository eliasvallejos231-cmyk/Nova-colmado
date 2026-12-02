# NOVA COLMADO INVENTARIO

Aplicacion Android sencilla para administrar productos de un colmado. Interfaz en espanol, almacenamiento local SQLite y funcionamiento sin conexion.

## Funciones

- Agregar, editar y eliminar productos.
- Guardar nombre, precio en RD$ y cantidad.
- Buscar productos por nombre.
- Ver cantidad de productos y valor total del inventario.
- Calcular el total de una compra por precio y unidades.
- Guardar los datos en el telefono mediante SQLite.

## Requisitos

- Android Studio / Android SDK.
- Java 17.
- Gradle 8.7.
- Android 6.0 (API 23) o superior.

## Generar APK desde GitHub

1. Sube el contenido de esta carpeta a la raiz del repositorio (no subas la carpeta contenedora como una subcarpeta adicional).
2. Abre la pestana **Actions**.
3. Selecciona **Build Nova Colmado APK**.
4. Pulsa **Run workflow**.
5. Cuando termine en verde, abre la ejecucion y descarga el artefacto **NovaColmadoInventario-APK**.

El flujo instala Gradle 8.7 directamente. Por eso este proyecto no necesita el archivo `gradlew` ni el directorio `gradle/wrapper`.

## Identificador

`com.novacolmado.inventario`

La APK generada por GitHub Actions es una APK de depuracion (`app-debug.apk`), instalable para pruebas en Android.
