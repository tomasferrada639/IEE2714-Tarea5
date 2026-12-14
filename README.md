# Tarea 5 IEE2714 · Transformada de Hough 3D para artefactos de *streaking* en QSM

**Autor:** Tomás Ferrada Contreras
**Curso:** IEE2714 Fundamentos de Procesamiento de Imágenes, 2° semestre 2026, Pontificia Universidad Católica de Chile

Este repositorio contiene la implementación de una transformada de Hough tridimensional que detecta de forma automática los vértices de los cinco artefactos de *streaking* (dobles conos con eje paralelo a $B_0 \parallel z$ y semiángulo de 35.26°) presentes en la imagen QSM `tarea5.mat`.

## Resultado

Vértices detectados automáticamente, ordenados según el valor del acumulador de Hough.

| # | `(x, y, z)` |
|:-:|:-----------:|
| 1 | (112, 117, 78) |
| 2 | (51, 101, 93)  |
| 3 | (62, 69, 87)   |
| 4 | (101, 43, 72)  |
| 5 | (95, 41, 91)   |

**Convención de coordenadas.** El orden de los ejes es `(x, y, z)` = (primera, segunda, tercera dimensión del arreglo `example` guardado en `tarea5.mat`). El eje `z` (tercera dimensión) es la dirección del campo $B_0$. Al cargar el archivo con `scipy.io.loadmat` los índices pasan a base 0 (`chi[x, y, z]` en NumPy), que es la convención de todas las coordenadas del repositorio.

Al ejecutar el notebook, las posiciones se guardan también en `vertices_detectados.csv`.

## Contenido

```
.
├── Tarea5_IEE2714.ipynb     Notebook con todo el desarrollo (ejecutado, con salidas)
├── tarea5.mat               Imagen QSM entregada en el curso (variable "example", 160x160x160)
├── vertices_detectados.csv  Resultado (se regenera al ejecutar el notebook)
├── figuras/                 Figuras generadas por el notebook
└── README.md
```

## Requisitos

- Python 3.9 o superior
- `numpy`, `scipy`, `matplotlib`, `jupyter`

```bash
pip install numpy scipy matplotlib jupyter
```

El notebook se ejecutó con Python 3.13, NumPy 2.5, SciPy 1.18 y Matplotlib 3.11, pero no usa funciones específicas de esas versiones.

## Cómo reproducir las cinco posiciones

1. Clonar el repositorio y entrar a la carpeta.
   ```bash
   git clone https://github.com/tomasferrada639/IEE2714-Tarea5.git
   cd IEE2714-Tarea5
   ```
2. Verificar que `tarea5.mat` esté en la raíz del repositorio (la ruta se define en la variable `RUTA_DATOS` de la primera celda de código).
3. Ejecutar el notebook completo, ya sea abriéndolo en Jupyter y usando *Run All*, o desde la terminal con
   ```bash
   jupyter nbconvert --to notebook --execute --inplace Tarea5_IEE2714.ipynb
   ```
4. Las posiciones aparecen en la sección 6 (tabla de vértices) y en la sección 8 (resultado final), y se escriben en `vertices_detectados.csv`. Todas las figuras se guardan en `figuras/`.

La ejecución completa toma menos de medio minuto en un computador portátil. La mayor parte de ese tiempo corresponde a la votación explícita de la sección 5.2, que se ejecuta solo sobre un subconjunto de votantes para comprobar que coincide con la convolución por FFT. La detección por sí sola (preprocesamiento, votación con FFT y búsqueda de máximos) toma alrededor de un segundo.

## Estructura del notebook

| Sección | Contenido | Figuras |
|---|---|---|
| 1. Carga e inspección | Lectura de `tarea5.mat`, máscara del cerebro y proyecciones de máxima intensidad | `fig01_datos.png` |
| 2. Espectro | FFT de la imagen con el cono mágico superpuesto | `fig02_espectro.png` |
| 3. Preprocesamiento | `filtro_cono_magico` y `preprocesar` | `fig03_filtro.png`, `fig04_preprocesamiento.png` |
| 4. Kernel | `kernel_cono` | `fig05_kernel.png` |
| 5. Votación | Ejemplo 2D, `votar_explicito`, `convolucion_fft` y comparación entre ambas | `fig06_votacion_2d.png` |
| 6. Detección | `detectar_vertices`, `refinar_subvoxel` y tabla de vértices | |
| 7. Visualización | Acumulador, cortes por cada vértice, lóbulos del acumulador y perfil de un artefacto | `fig07_acumulador.png` a `fig10_perfil_artefacto.png` |
| 8. Resultado final | Tabla de los cinco vértices | |

Las figuras que aparecen en el informe son `fig02`, `fig04`, `fig07`, `fig08` y `fig09`.

## Método en breve

1. **Preprocesamiento.** Se erosiona la máscara del cerebro (3 vóxeles) y se filtra la imagen en el espacio $k$ con un filtro centrado en el cono mágico del kernel dipolar, $W(\mathbf{k}) = \exp(-D(\mathbf{k})^2/2\sigma_D^2)\,(1-e^{-|\mathbf{k}|^2/2k_c^2})$ con $D(\mathbf{k}) = 1/3 - k_z^2/|\mathbf{k}|^2$, porque la energía de los artefactos se concentra en torno a $D = 0$. Luego se calcula la envolvente $|f|$ suavizada y se normaliza por su percentil 99 recortando en 1, lo que entrega pesos de voto $w \in [0, 1]$.
2. **Kernel cónico.** Cáscara gaussiana delgada ($\sigma = 0.7$ vóxeles) alrededor del doble cono $\rho\cos\alpha = |z|\sin\alpha$ con $3 \le r \le 30$ vóxeles, a la que se resta una versión ancha para que tenga suma cero.
3. **Votación.** Cada vóxel vota por todos los vértices compatibles, que forman un doble cono centrado en él. La suma de votos es la convolución 3D $A = w * K$, calculada con FFT y relleno con ceros (convolución lineal, no circular). Se verifica numéricamente que coincide con un bucle de votación explícito.
4. **Detección.** Máximos locales del acumulador en vecindades de 3×3×3 y selección voraz de los 5 mayores con una distancia mínima de 10 vóxeles entre ellos (supresión de no máximos).

Para la votación y la detección no se usa ninguna función que implemente la transformada de Hough o la detección de conos. Solo se usan rutinas permitidas por el enunciado, a saber FFT/IFFT (`scipy.fft`), convolución (`scipy.signal.fftconvolve`, únicamente para verificar la implementación propia), filtros (`scipy.ndimage`) y detección de máximos locales (`scipy.ndimage.maximum_filter`).

## Parámetros principales

| Parámetro | Valor | Significado |
|---|---|---|
| `ALFA` | 35.26° | semiángulo del cono, $\arctan(1/\sqrt{2})$ |
| `EROSION_MASCARA` | 3 | vóxeles de erosión de la máscara del cerebro |
| `SIGMA_D` | 0.10 | ancho del filtro angular alrededor de $D(\mathbf{k}) = 0$ |
| `K_PASA_ALTO` | 0.05 ciclos/vóxel | corte del pasa alto radial |
| `SIGMA_ENVOLVENTE` | 1.0 vóxel | suavizado de la envolvente |
| `PERCENTIL_RECORTE` | 99 | percentil para normalizar y recortar los pesos |
| `R_MIN`, `R_MAX` | 3, 30 vóxeles | soporte radial del kernel |
| `SIGMA_CASCARA` | 0.7 vóxel | grosor de la cáscara cónica |
| `DIST_MIN` | 10 vóxeles | distancia mínima entre vértices detectados |
