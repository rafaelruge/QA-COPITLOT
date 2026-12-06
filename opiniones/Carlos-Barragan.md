# Opinión de Carlos David Barragán Caballero

**Rol en el proyecto:** Me encargué de la integración continua con CircleCI y de validar la publicación de las imágenes Docker en GitHub Container Registry. Configure el pipeline para que las pruebas se ejecutaran antes de publicar cualquier contenedor.

## ¿Qué herramienta te pareció más útil y por qué?

CircleCI fue la herramienta más útil para esta parte del proyecto porque permitió trabajar con dos servicios en la nube después del cierre de CodeShip en enero de 2026. Su configuración está en `.circleci/config.yml` y se organiza en dos jobs: `construir-y-probar` y `publicar-ghcr`.

El primer job construye las imágenes de la API y SQL Server, levanta los contenedores y ejecuta la prueba de registro e inicio de sesión. El segundo solo se ejecuta si las pruebas pasan y publica las imágenes probadas en GitHub Container Registry. En la pestaña Packages pueden verse las imágenes `nexusqa-api` y `nexusqa-sqlserver`.

## ¿Qué fue lo que más te costó?

Lo más difícil fue coordinar la lógica del pipeline para que la publicación dependiera correctamente del resultado de las pruebas. También costó interpretar el build rojo y corregir la comunicación entre la API y SQL Server dentro de los contenedores, porque pequeños errores en la red o las variables de entorno pueden afectar todo el flujo.

## ¿Qué usarías en un proyecto real?

Usaría GitHub Actions como pipeline principal por su integración directa con el repositorio y su facilidad de configuración. Mantendría CircleCI como una opción complementaria para proyectos que requieran workflows específicos o mayor paralelismo, y Jenkins solo cuando sea necesario mantener el control dentro de una infraestructura propia.
