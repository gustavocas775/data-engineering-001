# datos-cursos

Dataset sintético de cursos (`data/cursos.parquet`) y un notebook de Colab que lo consulta con DuckDB.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustavocas775/datos-cursos/blob/main/lectura_cursos_duckdb.ipynb)

## Estructura

```
datos-cursos/
├── README.md
├── lectura_cursos_duckdb.ipynb
└── data/
    └── cursos.parquet
```

## Uso

1. Haz clic en el botón **Open In Colab**.
2. Ejecuta todas las celdas (*Entorno de ejecución → Ejecutar todas*).

El notebook descarga `data/cursos.parquet` desde
`https://raw.githubusercontent.com/gustavocas775/datos-cursos/main/data/cursos.parquet`
y lo consulta con DuckDB. No necesita Google Drive ni permisos.

## Notas

- El repositorio debe ser **público** para que la URL funcione sin token.
- Desde la web de GitHub puedes subir archivos de hasta 25 MB; con `git push`, de hasta 100 MB.
  Para archivos más grandes usa Git LFS (`git lfs track "*.parquet"`); el notebook lo detecta solo.
- Los datos son sintéticos: no publiques datos reales o sensibles en un repo público.
