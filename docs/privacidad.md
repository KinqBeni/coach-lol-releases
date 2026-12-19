# Política de privacidad de Coach LoL

Última actualización: 19 de diciembre de 2026.

Coach LoL es una app de escritorio para Windows que ayuda a jugar League of Legends: selección de campeones, builds,
consejos durante la partida y revisión de partidas. Este documento explica qué datos usa y adónde van.

## Lo que se queda en tu PC

- **Ajustes, partidas guardadas, builds y registro de errores**: en `%APPDATA%\Coach LoL` (o `CoachBeta`). No se
  envían a ningún servidor de Coach LoL. No hay servidores de Coach LoL.
- **Tus claves** (Riot y Claude, si las pones): cifradas con la protección de datos de Windows (DPAPI), solo
  legibles por tu usuario de Windows. Nunca salen del PC salvo hacia el servicio al que pertenecen.
- **Modo streamer** (Ajustes → Apariencia): oculta los nombres de los jugadores en la app y en la superposición. Es
  solo lo que se ve: los archivos de tu PC no cambian.
- **Copiar diagnóstico**: pone un texto corto en tu portapapeles, sin claves ni nombres. La app no lo envía; lo pegas tú
  donde quieras.
- **Lo que aprende de ti**: sale de tus respuestas «Bien» y «Mal», guardadas solo en este PC.
- **Mostrar en Discord** (si la versión lo trae, apagado por defecto): le pasa a Discord, en tu mismo PC, tu campeón, línea,
  modo y desde cuándo juegas. Nunca nombres.
- **Reportar un error**: abre GitHub en tu navegador con la versión de la app y copia el diagnóstico. Solo se publica lo que
  tú pegues y envíes, y ahí lo puede leer cualquiera.
- **Sin telemetría**: la app no cuenta usos, no manda estadísticas y no tiene publicidad ni rastreadores.

## A qué se conecta y por qué

| Servicio | Para qué | Qué envía |
| --- | --- | --- |
| Cliente de LoL y Live Client API (`127.0.0.1`, en tu PC) | Leer la selección y la partida en curso | Nada sale del PC |
| Riot Games API (`*.api.riotgames.com`), solo con tu clave | Tu historial y estadísticas | Tu Riot ID y tu clave de desarrollador |
| Data Dragon (`ddragon.leagueoflegends.com`) y Community Dragon | Datos e imágenes públicos del juego | Nada personal |
| lolmatchups.gg, solo si pulsas «Ver en lolmatchups.gg» | Abrir en tu navegador la página del campeón | Nada desde la app: la abre tu navegador |
| Anthropic (Claude), solo con tu clave y si lo activas | Análisis y consejos con IA | Datos de la partida o de la selección (campeones, objetos, tiempos) y tu clave. En «Tu coach», además, tu rango, los números de tus últimas partidas y lo que escribas. Nunca tu nombre de invocador ni tus claves de Riot |
| GitHub (`github.com`, `api.github.com`), versión instalada fuera de la Store | Buscar e instalar versiones nuevas | Nada personal (una descarga pública) |

La versión de Microsoft Store no se conecta a GitHub: la actualiza la Store.

## Tus derechos

Todo lo que guarda la app está en tu PC: borrar la carpeta `%APPDATA%\Coach LoL` lo elimina por completo. Desinstalar
la app no borra esa carpeta (para no perder tus ajustes si reinstalas). Para lo que envías a Riot o a Anthropic con tus
propias claves, aplican sus políticas de privacidad.

## Menores

La app no pide edad ni datos personales y no está dirigida a menores de 13 años.

## Contacto

Preguntas sobre esta política: en el repositorio de versiones, https://github.com/KinqBeni/coach-lol-releases (Issues).

Coach LoL no está respaldado por Riot Games y no refleja las opiniones de Riot Games ni de nadie oficialmente involucrado
en la producción o gestión de las propiedades de Riot Games. Riot Games y todas las propiedades asociadas son marcas
comerciales o marcas registradas de Riot Games, Inc.
