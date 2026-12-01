# Práctica 4.1 – Redes Neuronales Artificiales Preentrenadas

Repositorio auxiliar de la práctica 4.1 de la asignatura de Inteligencia Artificial del Grado en Ingeniería Informática de la Universidad de La Laguna, correspondiente al curso académico 2026-2027.

## Objetivo

Experimentar con diferentes modelos preentrenados de inteligencia artificial, analizar los resultados obtenidos e identificar sus principales capacidades y limitaciones.

## Actividades

1. Análisis de sentimientos.
2. Detección de objetos en imágenes.
3. Imagen a texto (OCR).
4. Imagen a texto (Leyenda).
5. Generación de imágenes.
6. Texto a texto con LLM.

## Contenido del repositorio

La carpeta `images/` contiene los recursos gráficos utilizados y generados durante la realización de la práctica.

| Archivo | Descripción |
|---|---|
| `deteccion_objetos.png` | Imagen resultante de la detección de objetos, con rectángulos delimitadores, etiquetas y puntuaciones de confianza. |
| `escritorio.webp` | Fotografía utilizada para la detección de objetos y la generación de leyendas. |
| `imagen_generada.png` | Imagen generada mediante inteligencia artificial a partir de un prompt propio. |
| `rafael-alberti-poema-manuscrito.jpg` | Imagen del poema manuscrito «Basílica de San Pedro», utilizada para las pruebas de OCR. |
| `texto_manuscrito_propio.jpg` | Imagen de elaboración propia utilizada para el reconocimiento de texto manuscrito. |

El almacenamiento de estos recursos en GitHub facilita la reproducibilidad de los experimentos en Google Colab mediante enlaces directos a las imágenes, sin necesidad de cargar manualmente los archivos.

## Fuentes de las imágenes

- `deteccion_objetos.png`: resultado del procesamiento de la imagen del escritorio mediante el modelo `facebook/detr-resnet-50`.
- `escritorio.webp`: Blenom.
- `imagen_generada.png`: generación mediante inteligencia artificial.
- `rafael-alberti-poema-manuscrito.jpg`: Durán Subastas.
- `texto_manuscrito_propio.jpg`: elaboración propia.

Los derechos de las imágenes originales pertenecen a sus respectivos titulares.

## Entorno de ejecución

- Python.
- Google Colab.
- Hugging Face Transformers.
- Pillow (PIL).
- Matplotlib.
- NumPy.

## Autoría

**Lucía Hanji Hernández Toste**

Grado en Ingeniería Informática  
Universidad de La Laguna  
Curso académico 2026-2027
