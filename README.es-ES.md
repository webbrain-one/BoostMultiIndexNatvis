# Boost Multi Index Container Natvis
Proporciona una visualización optimizada durante la depuración para `boost::multi_index_container` en Visual Studio. Ayuda a convertir esto:

![Raw View](images/raw_view.png)

en esto:

![Refined View](images/natvis.png)

## Uso
Coloque el archivo `BoostMultiIndex.natvis` correspondiente en `%USERPROFILE%\My Documents\Visual Studio [version]\Visualizers`.

## Compatibilidad:
Se ha verificado que los visualizadores funcionan con las siguientes versiones de Boost y Visual Studio:

| Tipo de índice       | Versión de **boost** | Visual Studio |
|:----------------------|:-----------------:|:-------------:|
| `ordered_index`       | 1.59 - 1.65       | &ge; 2013     |
| `ranked_index`        | 1.59 - 1.65       | &ge; 2013     |
| `sequenced_index`     | 1.50 - 1.65       | &ge; 2013     |
| `random_access_index` | 1.50 - 1.65       | &ge; 2015     |
| `hashed_index`        | 1.58 - 1.65       | &ge; 2015     |
