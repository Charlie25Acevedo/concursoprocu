# PGN 3PU-17 · App de estudio por capítulos

App para estudiar la prueba escrita del concurso de la Procuraduría General de la Nación (Convocatoria 142-2026, empleo Profesional Universitario 3PU-17). Funciona sin internet una vez instalada.

**Enlace (cuando GitHub Pages esté activo):** https://charlie25acevedo.github.io/concursoprocu/

## Contenido de esta versión (2089e8e2)

- 16 capítulos, uno por podcast, cada uno con ruta de estudio: repaso teórico → podcast → casos analizados → fichas → práctica.
- 442 preguntas de casos estilo examen (30 nuevas en esta versión) y un anexo de habilidades básicas.
- 152 fichas con repaso espaciado.
- 14 situaciones del cargo con sus casos analizados y 16 casos resueltos paso a paso.
- 16 podcasts en Opus (archivos capNN.ogg), guardables sin conexión.
- Simulacro cronometrado, repaso de errores, estadísticas por capítulo y exportación del progreso.

## Normas

Las guías y casos se basan en normas verificadas en fuentes oficiales (Secretaría del Senado, Función Pública, Corte Constitucional, Consejo de Estado, PGN) durante el plan de estudio. Pendientes de verificar: 3b461700 (la app las marca con «verificar»).

## Instalar en el celular

1. Abrir el enlace en Chrome con wifi.
2. Menú ⋮ → «Instalar app» (o «Agregar a pantalla principal»).
3. Abrir la app una vez desde el ícono.
4. Podcasts → «Guardar todos sin conexión», con wifi.
5. Retroalimentación → «Exportar progreso» antes de cambiar de celular.

## Importar preguntas (formato JSON)

```json
{"id": "abc12345", "c": "09", "t": "casos", "p": "Caso … el servidor debe", "o": ["correcta", "distractor", "distractor", "distractor"], "e": "explicación con la norma"}
```
La primera opción es la correcta; la app las baraja al mostrarlas.
