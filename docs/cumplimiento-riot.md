# Cumplimiento con las reglas de Riot

Lo escribe `npm run auditar-reglas`. No es una aprobación de Riot: es la comprobación que hace la propia app.

**Resultado: cumple**

## Textos de la app

- 18108 textos revisados en `src/` y `ui/`.
- Órdenes, picos de poder o tiempos del rival en partida: **0**.

## Partidas de prueba

- 318 lecturas del banco de escenarios pasadas por la pantalla de partida (opciones, build y superposición).
- Textos que no cumplen: **0**.

## Dónde no aplica «sin órdenes en partida», y por qué

- 7 textos: instrucciones para Claude, no texto en pantalla; su respuesta en partida pasa por el mismo filtro.
- 4 textos: instrucciones para Claude y análisis fuera de la partida.
- 6 textos: registro, conexión y actualizaciones.
- 5 textos: selección de campeón y datos: antes de la partida.
- 186 textos: motor interno: sus títulos no salen del proceso principal; a la pantalla llega options.ts (lo comprueba la parte dinámica).
- 6 textos: revisión después de la partida.
- 15 textos: los patrones de estas reglas.
- 1 textos: tarjeta «Próximo tier» de Inicio, fuera de la partida.
- 1 textos: uso de la app, no de la partida.
- 1 textos: pantallas fuera de la partida (Hoy, Campeones, Ajustes).

## Qué se comprueba

| Regla de Riot | Cómo la cumple la app |
|---|---|
| No dictar decisiones | La tarjeta «Ahora» da 2 o 3 opciones con su pro y su contra; la primera dice «más fuerte» |
| Sin avisos de pico de poder | Se quitaron el nivel 6 y los ítems completos del rival |
| Sin tiempos de hechizos o definitivas rivales | La app no los calcula ni deja apuntarlos |
| Sin calculadora de MMR | No existe |
| Sin quitar el anonimato en la selección | Solo se usan los datos que da el cliente |
| Sin Riot ID antiguos | La interfaz no usa `summonerName` |
| Sin winrates de aumentos de Arena, Brawl ni League Classic | Esas colas no muestran datos |
| Objetivos neutrales | Solo un reloj, sin aviso |
