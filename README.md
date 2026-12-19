# Categorización de retinopatía diabética

Comparación de tres algoritmos de inteligencia artificial que clasifican un caso como positivo o negativo para retinopatía diabética, con una aplicación de escritorio para probarlos.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Categorización de retinopatía diabética utilizando algoritmos de inteligencia artificial |
| Autor | Héctor Fabio Ocampo Arbeláez |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2018 |
| Repositorios del trabajo | [C05-trabajoDeGrado](https://github.com/cardel-trabajos-de-grado/C05-trabajoDeGrado): código, datos, resultados y documento del trabajo |
| Repositorio original | [hector2603/trabajoDeGrado](https://github.com/hector2603/trabajoDeGrado) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C05-retinopatia-web/ |

## De qué trata

La retinopatía diabética daña la retina y puede llevar a la ceguera. Un falso negativo en el diagnóstico deja al paciente sin tratamiento, y ese es el riesgo que el trabajo busca reducir. Su objetivo es categorizar la enfermedad, positiva o negativamente, a partir de características ya extraídas de imágenes de la retina.

El autor implementó una red neuronal entrenada con backpropagation, la misma red entrenada con un algoritmo genético y una máquina de soporte vectorial (SVM). También construyó una interfaz gráfica para probar los tres modelos.

## Cómo funciona

**Datos.** El archivo `datos_retinopatia.arff` tiene 1151 registros con 19 características y una clase. Según el documento, provienen de las imágenes de la base Messidor: calidad de la imagen, microaneurismas, exudados, distancia entre la mácula y el disco óptico, entre otras. `Datos.py` convierte las 19 entradas en 55, porque pasa los conteos de microaneurismas a binario.

**Backpropagation.** El documento prueba entre 9 y 29 neuronas en la capa oculta, tres veces cada configuración, y escoge 19.

**Algoritmo genético.** Cada individuo contiene los pesos de la red. Se combinan población (50 o 100), mutación (8 % o 20 %), reemplazo (inserción o élite) y escalado.

**SVM.** Se comparan un kernel lineal y uno exponencial con scikit-learn.

**Aplicación.** La ventana muestra la matriz de confusión, la precisión, la sensibilidad, la especificidad y la curva ROC de cada modelo. También clasifica un caso con valores escritos por el usuario.

## Tecnologías

Python 3.7, NumPy, PyQt5, Matplotlib, Seaborn, scikit-learn, Pandas y Pickle.

## Estructura del repositorio

| Ruta | Contenido |
|---|---|
| `Datos/`, `datos_retinopatia.arff` | Datos y su normalización |
| `backpropagation/` | Red neuronal y su entrenamiento |
| `Evolucion/` | Algoritmo genético |
| `SVM/` | Modelos SVM guardados y curvas ROC |
| `Vistas/` | Interfaz gráfica |
| `Pruebas backpropagation/` | Resultados de la red con backpropagation |
| `resultadosEvolutivos/`, `Generaciones/` | Resultados del algoritmo genético |
| `Documento Trabajo de Grado.pdf` | Documento del trabajo |

Cada archivo de `Pruebas backpropagation/` guarda un modelo completo: los pesos de la capa oculta, los de la capa de salida y la precisión. La carpeta incluye pruebas con 19 y 38 neuronas.

Los archivos de `resultadosEvolutivos/` guardan además los bias, la fecha de inicio, la fecha y la generación en que apareció el modelo, la evaluación del cromosoma y la precisión. El número del nombre identifica la configuración de la prueba y el que sigue al guion, la repetición: 0 es la primera y 1 la segunda. Las configuraciones están en el documento. La prueba 2, por ejemplo, usa población de 50, mutación del 8 %, reemplazo por inserción y ningún escalado.

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

```bash
pip install numpy pyqt5 matplotlib seaborn scikit-learn pandas
cd Vistas
PYTHONPATH=.. python Main.py
```

Los programas leen los datos y los modelos con rutas relativas como `../SVM/`, de modo que se ejecutan desde una subcarpeta. Los modelos SVM se guardaron con Pickle y pueden exigir una versión de scikit-learn de la época.

## Resultados

La comparación final del documento (capítulo 8) deja estas cifras:

| Técnica | Cifra del documento |
|---|---|
| Backpropagation | 94 % (área bajo la curva ROC) |
| Algoritmo genético | 86 % |
| SVM con kernel lineal | 80 % |

En las pruebas del capítulo 6, la red con 19 neuronas alcanzó una precisión máxima de 91,6 % y un promedio de 85,92 %. El SVM lineal obtuvo allí 72,7 %.

El SVM se entrenó 60 veces más rápido que las redes: 5 minutos frente a 5 horas.

## Limitaciones

- En el código publicado, la precisión de backpropagation se calcula sobre todos los datos. El documento describe una partición de 80 % para entrenar y 20 % para probar.
- `PruebaSVM.py` reserva el 80 % de los datos para la prueba (`test_size=.8`) y entrena con el 20 % restante.
- El sistema no procesa imágenes: recibe las 19 características ya calculadas.
- No hay un archivo de dependencias ni pruebas automáticas.

## Licencia

GNU General Public License, versión 3. El texto está en `LICENSE`.
