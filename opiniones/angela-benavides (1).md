# Opinión de Angela Liliam Benavides Suarez

**Rol en el proyecto:** GitHub Actions y pruebas: workflow nexusqa-ci.yml, script de prueba de ida y vuelta y seguimiento de los runs rojo y verde.

## ¿Qué herramienta te pareció más útil y por qué?

GitHub Actions me pareció la herramienta más práctica: no hay nada que instalar, arranca segundos después del push y el resultado aparece en el mismo pull request. Me costó entender por qué el run rojo tardaba más, hasta ver que la prueba espera a que la API responda antes de fallar. La usaría en cualquier proyecto alojado en GitHub.

## ¿Qué fue lo que más te costó?

Entender los tiempos de espera del docker compose up --wait y leer los logs del run fallido para encontrar en qué paso se rompía la comunicación entre la API y SQL Server.

## ¿Qué usarías en un proyecto real?

GitHub Actions, porque prueba cada pull request antes del merge y el equipo ve el resultado sin salir de GitHub.
