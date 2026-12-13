# Noche de Champions · Simulador 2026/27

Simulador interactivo de las dos últimas jornadas de la fase liga de la UEFA Champions League 2026/27.

## Abrir

- Site publicado: https://noche-de-champions-2627.boundlessebony32.chatgpt.site
- El proyecto es una página estática autocontenida en `dist/index.html`.

## Qué incluye

- Tabla inicial de los 36 equipos con probabilidades estimadas de Top 2, Top 8 y Top 24.
- Selector de resultados para las jornadas 7 y 8.
- Enlace compartible para guardar un escenario.
- Ficha «¿Qué necesita?» para explorar las nueve combinaciones de los dos partidos de cada equipo.
- Ejemplos de escenarios en los que un equipo entra o queda fuera.
- Diseño responsive para móvil, tablet y ordenador.
- Métricas de visitas mediante GoatCounter.

## Datos y modelo

Los datos deportivos se congelan después de la jornada 6, con fecha 9 de diciembre de 2026. Los cruces y resultados proceden de UEFA. Las probabilidades usan los ratings ClubElo del 12 de diciembre de 2026, ventaja local y un modelo de goles de Poisson. Se ejecutan 100.000 simulaciones conjuntas para la tabla inicial y los escenarios parciales.

Las cifras son estimaciones independientes y no pronósticos oficiales.

La web usa GoatCounter para contar las visitas de forma respetuosa con la privacidad. El panel de estadísticas está en https://stravieso.goatcounter.com.

## Desarrollo local

Desde la raíz del repositorio se puede servir `dist` con cualquier servidor estático, por ejemplo:

```powershell
python -m http.server 8076 -d dist
```

