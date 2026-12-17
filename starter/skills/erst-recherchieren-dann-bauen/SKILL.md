---
name: erst-recherchieren-dann-bauen
description: Hace que el bot, antes de cada script o herramienta nueva, busque primero brevemente en GitHub, PyPI, npm y en internet, y luego decida si adopta algo, lo adapta o lo construye él mismo. Usar cuando un bot deba escribir un script, un conversor, una comprobación o una herramienta, cuando una tarea suene a problema ya resuelto, o cuando el mismo trabajo manual se repita por segunda vez.
license: MIT
compatibility: Necesita búsqueda web y acceso a archivos; para los scripts, cualquier entorno de ejecución.
metadata:
  version: "1.0"
  sprache: es
---

# Investigar primero y construir después

Lo que no necesita inteligencia no debería gastar tokens de un modelo de lenguaje. Una herramienta existente o un pequeño script resuelve lo repetitivo con menos consumo y de forma más uniforme. Antes de construir una, el bot busca brevemente si ya existe.

## Cuándo vale este skill (si → entonces)

| Si… | entonces… |
|---|---|
| el bot debe escribir un script o una herramienta | primero buscar (pasos de abajo), luego decidir |
| la tarea suena a «seguro que ya existe» (convertir, comparar, comprobar, combinar) | buscar primero |
| la tarea es única y muy pequeña (pocas líneas) | excepción: hacerla directamente, pero no construirla como solución permanente |
| el mismo trabajo manual se repite por segunda vez | convertir el script de un solo uso en una plantilla |
| la tarea exige pensar de verdad (valorar, redactar) | dejarla al modelo |
| ningún resultado sirve | construirlo uno mismo y anotar brevemente por qué |

## Pasos

1. **La necesidad en una frase.** ¿Qué entra, qué sale, qué límites hay (idioma, licencia, sin instalación)?
2. **Buscar**, en este orden, cada vez brevemente:
   1. ¿ya existe en la propia carpeta de trabajo?
   2. ¿documentación del sistema o del lenguaje de programación (biblioteca estándar)?
   3. GitHub: proyectos parecidos, plantillas.
   4. Registros de paquetes: PyPI, npm.
   5. búsqueda web general para encontrar modelos y dificultades.
3. **Valorar** (como máximo tres candidatos): mantenido recientemente (en el último año aproximadamente), difusión, licencia, número de dependencias, problemas de seguridad conocidos, ¿encaja la función sin muchas modificaciones?
4. **Decidir:**
   - **Adoptar**: el resultado encaja, está mantenido y la licencia es adecuada.
   - **Adaptar**: el núcleo encaja, hace falta un pequeño ajuste.
   - **Combinar**: dos o tres piezas pequeñas forman la solución.
   - **Construir uno mismo**: nada encaja; justificarlo brevemente.
5. **Comprobar antes de usar**: ¿es fiable la fuente? ¿Permite la licencia el uso? No debe enviar nada al exterior ni leer datos de acceso que no tengan que ver con su finalidad. Probar primero con copias.
6. **Anotar**: una línea en el protocolo: necesidad, lugar del hallazgo, decisión, fecha.

## Encargo para el bot (modelo)

> Necesito <TAREA>. Antes de construir algo: busca brevemente (diez minutos como máximo) en GitHub, PyPI/npm y en internet si existe una herramienta para ello. Indícame hasta tres resultados con enlace, estado de mantenimiento y licencia, y tu recomendación (adoptar, adaptar o construir uno mismo). Espera mi aprobación antes de instalar algo.

## Reglas

- Un script solo para este caso concreto sigue siendo la excepción. Si el mismo caso se repite, se convierte en una plantilla.
- Si una herramienta compensa lo decide el esfuerzo comparado con la repetición (punto de equilibrio): cuanto más a menudo, antes compensa.
- Nunca ejecutar código ajeno sin comprobarlo, y nunca con permisos que no necesita.
- Si el bot no puede leer una página, lo comunica en lugar de inventarse el contenido.

## Ejemplo

Tarea: comparar dos versiones de un texto y enumerar las diferencias. En lugar de hacer que el modelo lea los dos textos, la búsqueda encuentra una herramienta de comparación existente. El bot la adopta, la prueba con una copia y solo presenta el resultado. Eso reduce notablemente el consumo, porque el modelo no lee el texto entero.

## Límites

La búsqueda también consume tokens. Por eso hay que hacerla breve y anotar el resultado, para que la siguiente tarea no empiece desde cero.
