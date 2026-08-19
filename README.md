# FaceTrace

## Configuración de Firebase

El archivo `app/google-services.json` no se guarda en Git porque contiene
configuración específica del proyecto Firebase.

Para compilar la aplicación:

1. Descarga `google-services.json` desde la consola de Firebase para la
   aplicación Android `com.max.FaceTrace`.
2. Guárdalo localmente como `app/google-services.json`.
3. En CI, genera ese archivo desde un secreto protegido antes de ejecutar
   Gradle y elimínalo al terminar el trabajo.

Si alguna configuración anterior se publicó, rota o restringe su clave en
Google Cloud antes de volver a usarla.
