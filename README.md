# FretMaster para Android

Proyecto Android (WebView) que empaqueta la aplicación FretMaster incluida en `app/src/main/assets/index.html`.

## Generar el APK desde un teléfono Android (sin Android Studio)

1. Descarga este ZIP y extráelo, o súbelo directamente a un repositorio nuevo de GitHub.
2. En GitHub, crea un repositorio vacío y carga **el contenido** de esta carpeta (no la carpeta ZIP como un único archivo). Puedes hacerlo desde Chrome activando "Sitio para computadora".
3. Asegúrate de que el archivo `.github/workflows/build-apk.yml` también se haya subido. Si no aparece la carpeta `.github`, habilita mostrar archivos ocultos al extraer y vuelve a cargarla.
4. Abre la pestaña **Actions** del repositorio y selecciona **Build FretMaster APK**. Si aparece el botón **Run workflow**, púlsalo.
5. Cuando termine correctamente, abre la ejecución y descarga el artefacto **FretMaster-APK**.
6. Descomprime el artefacto y abre `app-debug.apk` en tu Android para instalarlo. Si Android lo solicita, permite instalar aplicaciones desde ese navegador o gestor de archivos.

El APK generado es de depuración (debug), instalable para uso personal. No es una versión firmada para publicar en Google Play.
