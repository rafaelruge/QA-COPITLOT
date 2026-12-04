# Opinión de Johan Sebastian Galeano Castañeda

**Rol en el proyecto:** Jenkins: imagen con Docker-in-Docker, plugins, JCasC, credenciales, Jenkinsfile y disparo por Poll SCM.

## ¿Qué herramienta te pareció más útil y por qué?

Jenkins es el que más control da, pero también el que más trabajo pide: plugins, credenciales, JCasC y el agente con Docker. El polling cada 2 minutos se nota frente a los servicios en la nube. Lo usaría en una empresa con servidores propios o con ambientes de prueba que no salen a internet.

## ¿Qué fue lo que más te costó?

Montar Jenkins con Docker-in-Docker: los contenedores no quedan en localhost sino en el servicio docker, y eso hizo fallar la prueba hasta que cambiamos la URL.

## ¿Qué usarías en un proyecto real?

Jenkins solo si el pipeline tiene que llegar a servidores internos; para lo demás preferiría un servicio en la nube que no hay que mantener.
