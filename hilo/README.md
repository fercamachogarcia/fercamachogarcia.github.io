# Catálogo de niveles de Hilo

La app descarga `catalog.json` al abrirse y agrega estos niveles después de los 20 base de cada tipo.

- Cada nivel es una receta: `type`, `v` (versión del generador), `difficulty` (1–30) y `seed`.
- **Nunca cambies** la receta ni el `id` de un nivel ya publicado: cambiaría el laberinto y el progreso de los jugadores. Para corregir algo, agrega un nivel nuevo.
- `premium: true` en un paquete significa que solo lo juega quien tiene Hilo Premium.
- `hiddenTypes` oculta tipos que ya están programados en la app pero aún no se lanzan.
