# Data Engineering con SQL

Este es el repositorio **template** del curso. No trabajes directamente sobre
él: cada estudiante forkeara su propia copia y construira el proyecto ahí.

## Como empezar

1. Haz **fork** de este repositorio en tu propia cuenta de GitHub.
2. Abre el fork en **Codespaces** o clónalo en tu maquina.
3. Trabaja siempre en la ruta `/workspaces/student-data-engineering-sql`.
4. Sigue las secciones del curso en orden, empezando por el nivel 0.

## Estructura que vas a construir

El repositorio arranca vacio a proposito. A lo largo del curso vas a crear:

```text
student-data-engineering-sql/
├── .venv/
├── .env
├── .gitignore
├── requirements.txt
├── level-1/notebooks/
│   └── ...
├── level-2/notebooks/
│   └── ...
├── level-3/notebooks/
│   └── ...
├── level-4/notebooks/
│   └── ...
├── level-5/notebooks/
│   └── ...
└── level-6/notebooks/
    └── ...
```

## Requisitos

| Requisito | Para que |
|---|---|
| Cuenta gratuita de Snowflake (trial) | El warehouse donde se ejecuta el SQL |
| Python 3.11 o superior | Entorno virtual y JupyterLab |
| Git | Control de versiones de tu proyecto |

## Importante

- **Nunca subas tu archivo `.env`**: contiene tus credenciales de Snowflake.
- Este repositorio no incluye datos: toda la practica usa
  `SNOWFLAKE_SAMPLE_DATA`, disponible en tu cuenta de Snowflake.
