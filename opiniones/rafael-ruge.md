# Opinión de Rafael Eduardo Ruge Espinosa

**Rol en el proyecto:** Líder técnico e integración: repositorio, Dockerfiles de la API y de SQL Server, docker-compose.yml, revisión y merge de los PR, tags y versiones.

## ¿Qué herramienta te pareció más útil y por qué?

Lo más valioso fue tener todo como código: el compose, los Dockerfiles y los pipelines viven en el repositorio, así que mover el flujo de Jenkins a dos servicios en la nube fue cuestión de escribir un YAML. Lo que más me costó fue la red entre contenedores con Docker-in-Docker. En un proyecto real usaría GitHub Actions para el día a día y dejaría Jenkins para lo que necesite la red interna.

## ¿Qué fue lo que más te costó?

Coordinar que el mismo flujo funcionara igual en las tres herramientas. Cada una tiene su forma de manejar secretos y redes, y hubo que ajustar la URL de la API cuando Jenkins corría con Docker-in-Docker.

## ¿Qué usarías en un proyecto real?

GitHub Actions como pipeline principal, con las imágenes publicadas en un registro de contenedores, y Jenkins solo para despliegues dentro de la red de la empresa.
