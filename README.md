# RStats · Melilla Ciudad del Deporte

Web de estadística avanzada para el cuerpo técnico del Melilla Ciudad del Deporte (Segunda FEB 2026/27, Grupo A).
Datos actualizados tras la **jornada 10** (provisional: faltan Valladolid–Tres Cantos, Algeciras–Morón y Jaén–Estudiantes de la J10, y Leonesa–Valladolid de la J9).

## Contenido

- `index.html`: la web completa en un solo archivo. Funciona sin conexión: se abre con doble clic en cualquier navegador.
  Pestañas: Resumen, Esta semana, Próximo rival (scouting de Getafe), Grupo A, Grupo B, Actas, Tiro (mapa de calor), Jugadores, Fichas y Fuentes.
- `datos/`: los datos de partida en CSV.
  - `grupoA_jornada9.csv` (y `grupoA_jornada8.csv`): totales de los 14 equipos (contrastados con la tabla de medias por equipo de la FEB).
  - `calendario_grupoA.csv`: calendario completo del Grupo A (jornadas 1–26, fecha, local y visitante), y el PDF oficial `calendario_segunda_feb_2026_27.pdf` (grupos A y B, Copa en enero 2027, playoffs del 17 de abril al 22 de mayo de 2027).
  - `resultados.csv` y `clasificacion.csv`: resultados por jornada y clasificación (J1–J4 y J9 oficiales; J5–J8 calculadas con los resultados).
  - `melilla_partidos.csv`: partidos de Melilla.
  - `jugadores_melilla_liga.csv`: estadísticas acumuladas de liga de los jugadores de Melilla.
  - `tiros_melilla.csv`: tiros de Melilla leídos de los gráficos de tiro de la FEB (J7, J8 y J9; tiros de 2 tapados junto al aro completados con el acta), en metros respecto al aro (x lateral, y hacia el centro del campo).
  - `grupoB_jornada9.csv` (y `grupoB_jornada8.csv`): totales de los 14 equipos del Grupo B (referencia).

## Publicarla como página web (GitHub Pages)

Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
Ojo: una página de GitHub Pages es **pública** aunque el repositorio sea privado (salvo en planes Enterprise).

## Fuentes

Estadísticas, resultados y actas oficiales de la FEB (feb.es / baloncestoenvivo.feb.es). Fotos de jugadores: web del Club Melilla Baloncesto.
Métricas: Dean Oliver (*Basketball on Paper*), John Hollinger y Basketball-Reference.
