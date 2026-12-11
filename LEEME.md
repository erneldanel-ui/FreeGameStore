# FREE GAME STORE

## Crear el APK con GitHub (sin computadora potente)
1. Crea una cuenta en github.com y un repositorio nuevo.
2. Descomprime este ZIP y sube TODO su contenido, incluida la carpeta .github.
   Si tu teléfono no muestra esa carpeta, en GitHub usa "Add file > Create new file",
   escribe .github/workflows/apk.yml y pega el contenido de ese archivo.
3. Pestaña Actions > Crear APK > Run workflow.
4. Cuando salga la marca verde, descarga "FreeGameStore-APK" y descomprímelo.
5. Abre app-debug.apk y permite instalar desde esa fuente.

## Con Android Studio
Abre la carpeta, espera la sincronización y usa Build > Build APK(s).

## Notas
- APK de prueba (debug). Para publicarlo en Play Store se necesita un AAB firmado.
- Los juegos están en la lista GAMES de MainActivity.java.
